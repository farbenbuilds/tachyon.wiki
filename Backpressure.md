[Home](Home) > Backpressure

# Backpressure

Backpressure is an opt-in watermark policy over zslay's bounded transmit ring.
It adds no second queue, no allocation, no dropped frames, and no spin loop. A
slow consumer pauses data admission; `flush` is the wait point supplied by the
caller's `std.Io`.

## What it is

zslay owns the transmit ring and its hard `QueueFull` capacity. `tachyon.backpressure`
tracks queued payload bytes and frames above that ring:

- data admission returns `error.WouldBlock` while the policy is paused;
- control frames bypass the paused phase so pong and close obligations remain
  deliverable;
- the policy resumes only after both counters fall to their low-water marks;
- the transport still comes from the caller's `std.Io.Writer`.

The policy never stores a frame, masks a payload, or drains a transport.

## Limits

Signature summary from `src/backpressure.zig`; not a standalone program:

```zig
pub const Limits = struct {
    high_water_bytes: usize,
    low_water_bytes: usize = 0,
    high_water_frames: usize,
    low_water_frames: usize = 0,

    pub fn validate(self: Limits) InitError!Limits;
};
```

Validation rejects a zero high-water mark and a low mark above its high mark
with `error.InvalidWaterMarks`. Both high marks must be non-zero. The low marks
default to zero, so the queue resumes only after it is fully drained unless you
ask for earlier resumption.

## Connection configuration

Set `Options.backpressure` to enable the policy. The connection also requires:

- at least two `tx_nodes` when a policy is configured;
- `high_water_frames` no greater than the data capacity, which is
  `tx_nodes.len - 1`;
- the usual non-overlapping storage and I/O buffers.

An invalid configuration returns `error.InvalidLength` at construction. One
transmit node is always reserved for automatic control replies, regardless of
the current auto flags, so a later setter cannot invalidate the reserve.

A complete server configuration value:

```zig
const config: tachyon.ConnectionConfig = .{
    .role = .server,
    .options = .{
        .backpressure = .{
            .high_water_bytes = 32 * 1024,
            .low_water_bytes = 8 * 1024,
            .high_water_frames = 4,
            .low_water_frames = 1,
        },
    },
};
```

Pair this with at least five `tx_nodes`: four data slots plus the reserved
control slot. A smaller ring with `high_water_frames = 4` fails construction.

## Admission loop

Use `enqueue_frame` to batch and `flush` to drain. Retry only after a flush.
This is an excerpt: `ws` and `frame` are caller values, and `frame`'s payload
must remain valid until the final flush.

```zig
while (true) {
    ws.enqueue_frame(frame) catch |err| switch (err) {
        error.WouldBlock => {
            try ws.flush();
            continue;
        },
        else => return err,
    };
    break;
}
try ws.flush();
```

`write_frame` is the synchronous alternative: it queues and drains immediately,
but still applies the same admission rule.

`error.WouldBlock` can happen before mask-key consumption or frame preparation.
A rejected frame has no side effects, so retrying the same frame after a drain
is safe.

## Watermark rules

- High-water marks are thresholds, not hard caps.
- An empty queue always admits one data frame, even when that frame alone
  exceeds a high mark. This ensures a retryable `WouldBlock` always has bytes
  that `flush` can drain.
- A non-empty queue refuses a data frame whose projected totals would exceed a
  high mark.
- A frame that reaches a mark is admitted and then moves the policy to the
  backpressured phase.
- The policy returns to writable only when both queued bytes and queued frames
  are at or below their low marks.
- Control frames do not take the non-empty data rejection path.

## Control reserve

One transmit node is reserved for automatic pong and close replies. Application
control frames other than close stop at the data capacity. A close may use the
reserved node because it suppresses later automatic replies. Automatic pong and
close replies use the reserve through `send_control`.

Without a backpressure policy, the ring is still bounded by zslay. Exhausting it
returns `error.QueueFull`.

## Inspection

| Method | Meaning |
| --- | --- |
| `is_backpressured()` | True only while the policy is in its latched paused phase. |
| `queued_bytes()` | Payload bytes currently charged; zero without a policy. |
| `queued_frames()` | Frames currently charged; falls back to zslay `tx_pending` without a policy. |
| `tx_pending()` | Frames currently queued in zslay. |

`is_backpressured()` is not the admission result. A write can still return
`error.WouldBlock` when the policy is writable but a non-empty queue cannot fit
the frame without crossing a high mark. Treat the error as authoritative and
`flush` before retrying.

## Split and native transport

The write half carries the policy. The read half has no transmit ring and sets
`options.backpressure = null` during construction. Reads stay paced by the
caller, so outbound pressure never blocks a peer close from arriving.

`NativeWebSocket` and `NativeSplit` delegate the policy to the connection or
split write half. Their `is_backpressured`, `queued_bytes`, and `queued_frames`
methods return the same values as the underlying layer.

## Failure behavior

- `error.WouldBlock` is admission, not a transport failure. It is not latched.
- A send or flush failure latches `write_failure` until `reset_tx`.
- A partial transport write is terminal; do not retry it on the same transport.
- `reset_tx` clears the transmit queue, write latch, closed flag, and policy
  state.
- `reset` clears only the read side and does not touch the policy.
- `flush` is the only wait point. The library never spins, sleeps, or polls.

The pure `Flow` type is available for tests and custom policy drivers:

Signature summary from `src/backpressure.zig`; not a standalone program:

```zig
pub fn Flow.init(limits: Limits) InitError!Flow;
pub fn Flow.enqueue_data(self: *Flow, charge: Charge) TransitionError!Action;
pub fn Flow.enqueue_control(self: *Flow, charge: Charge) TransitionError!Action;
pub fn Flow.flushed(self: *Flow, charge: Charge) TransitionError!Action;
pub fn Flow.close(self: *Flow) TransitionError!Action;
pub fn Flow.abort(self: *Flow) TransitionError!Action;
```

This excerpt is from `tests/backpressure-test/backpressure_test.zig` lines 48-69;
it drives `Flow` directly rather than through a connection. The root module
aliases the policy types as `BackpressureLimits` and `BackpressureFlow`.

```zig
var flow = try Flow.init(.{
    .high_water_bytes = 8,
    .low_water_bytes = 2,
    .high_water_frames = 4,
    .low_water_frames = 1,
});

try std.testing.expectEqual(Action.write, try flow.enqueue_data(Charge.frame(3)));
try std.testing.expectEqual(Phase.writable, flow.state.phase);

try std.testing.expectEqual(Action.pause_producer, try flow.enqueue_data(Charge.frame(5)));
try std.testing.expectEqual(Phase.backpressured, flow.state.phase);
try std.testing.expect(!flow.can_write_data());

try std.testing.expectError(error.WouldBlock, flow.enqueue_data(Charge.frame(1)));
try std.testing.expectEqual(@as(usize, 8), flow.state.queued_bytes);
try std.testing.expectEqual(@as(usize, 2), flow.state.queued_frames);

try std.testing.expectEqual(Action.none, try flow.enqueue_control(Charge.frame(1)));
try std.testing.expectEqual(@as(usize, 9), flow.state.queued_bytes);
try std.testing.expectEqual(@as(usize, 3), flow.state.queued_frames);
try std.testing.expect(flow.is_backpressured());
```

## Next

Continue to [PubSub](PubSub) for bounded application-layer fanout.

Related: [PubSub](PubSub), [Split and Native Transport](Split-and-Native-Transport),
[Troubleshooting](Troubleshooting).

## Repository references

- [src/backpressure.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/backpressure.zig)
- [src/connection.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/connection.zig)
- [src/split.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/split.zig)
- [src/native_stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/native_stream.zig)
- [tests/backpressure-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/backpressure-test)
- [tests/connection-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/connection-test)
