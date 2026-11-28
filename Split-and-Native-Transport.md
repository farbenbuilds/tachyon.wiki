[Home](Home) > Split and Native Transport

# Split and Native Transport

Split the read and write directions into independent halves, then bind either the
unsplit or split surface to a `std.Io.net.Stream`. The native adapter adds no
protocol state; it only supplies the reader, writer, and buffer checks.

## Split model

`zslay.Conn` couples receive and transmit state, so a split pair owns one
`connection.WebSocket` per half:

| Half | Type | Drives |
| --- | --- | --- |
| Read | `WebSocketRead` | `read_event` only, with automatic replies forwarded to a sink. |
| Write | `WebSocketWrite` | `write_frame`, `enqueue_frame`, `send_obligation`, and `flush`. |

Both halves may borrow the same `std.Io.Reader` and `std.Io.Writer` because each
uses one direction. Reads and writes never interleave protocol state, and the
pair is still zero-allocation.

The read half has no transmit ring. `config.options.backpressure` is ignored
there. Backpressure belongs to the write half.

## Split storage

`SplitStorage` is the combined read and write layout:

Split storage layout from `src/split.zig`; not a standalone program:

```zig
pub const ReadStorage = struct {
    frame_buffer: []u8,
    close_buffer: []u8,
    compose_buffer: []u8,
};

pub const WriteStorage = struct {
    tx_nodes: []zslay.FrameNode,
    write_buffer: []u8,
    close_buffer: []u8,
    mask_scratch: []u8 = &.{},
};

pub const Storage = struct {
    read: ReadStorage,
    write: WriteStorage,
};
```

This excerpt is the storage view from `examples/echo_server_split.zig` lines
40-54; the `Buffers` fields and imports are shown on
[Buffers and Lifetimes](Buffers-and-Lifetimes):

```zig
fn splitStorage(buffers: *Buffers) tachyon.SplitStorage {
    return .{
        .read = .{
            .frame_buffer = &buffers.read_frame_buffer,
            .close_buffer = &buffers.read_close_buffer,
            .compose_buffer = &buffers.read_compose_buffer,
        },
        .write = .{
            .tx_nodes = &buffers.tx_nodes,
            .write_buffer = &buffers.write_buffer,
            .close_buffer = &buffers.write_close_buffer,
            .mask_scratch = &.{},
        },
    };
}
```

Read and write regions must not overlap each other. A read reply can borrow read
storage while the write half queues and drains it, so `after_handshake_split`
rejects cross-half aliasing with `error.InvalidLength`. Each half also validates
its own region layout through the connection constructor.

## Construction

Signature summary from `src/split.zig`; not a standalone program:

```zig
pub fn after_handshake_split(
    reader: *std.Io.Reader,
    writer: *std.Io.Writer,
    storage: Storage,
    config: Config,
) Error!Split;
```

`after_handshake_split` checks the cross-half layout, constructs the write half
first, then the read half, and returns the pair. `split.init` is an alias.

The write half is built first so a missing transmit queue or invalid write
storage fails before the read half exists. Both halves borrow the same reader and
writer pointers and independent copies of `config`, including the client mask
source. The read half never advances that source; only the write half consumes
mask keys.

## Reads and obligations

Signature summary from `src/split.zig`; not a standalone program:

```zig
pub fn WebSocketRead.read_frame(self: *WebSocketRead, sink: anytype) Error!Frame;
pub fn WebSocketRead.read_frame_with(self: *WebSocketRead, write: *WebSocketWrite) Error!Frame;
pub fn Split.read_frame(self: *Split) Error!Frame;
pub fn Split.read_frame_with(self: *Split, sink: anytype) Error!Frame;
```

A sink must provide:

| Method | Contract |
| --- | --- |
| `send_obligation(outgoing: Frame) Error!void` | Write and flush one automatic pong or close reply. |
| `is_closed() bool` | Report terminal close state. |
| `failure() ?Error` | Report a latched write failure. |

`Split.read_frame()` passes the write half as the sink. `read_frame_with` lets a
caller supply another sink; `WebSocketWrite` already satisfies the contract.

Automatic replies are written and flushed before the read returns. A reply is
still attempted when the read reports a close or a protocol error, so a 1002
reply is not lost. A send failure wins over the originating read error.

`error.WouldBlock` from a sink after the frame has already been consumed is
converted to `error.SendError` and latched, because the obligation cannot be
recovered by retrying. A send failure that emitted no bytes and left the sink's
latch unset becomes a read failure.

A validated clear close returned under `auto_close` marks the read half closed,
even when the echo went to an external sink. Later non-close reads and writes are
refused. A masked close delivered unvalidated when a client cannot mask does not
set `closed`.

## Writes and pressure

Signature summary from `src/split.zig`; not a standalone program:

```zig
pub fn Split.write_frame(self: *Split, outgoing: Frame) Error!void;
pub fn Split.enqueue_frame(self: *Split, outgoing: Frame) Error!void;
pub fn Split.flush(self: *Split) Error!void;
```

`Split.write_frame` refuses non-close frames once either half observed a close.
A repeated close frame is still allowed. `enqueue_frame` queues without draining;
the payload stays borrowed until `flush`, or until `reset_tx` after a transport
failure.

`error.WouldBlock` reports the write half's backpressure phase or a non-empty
queue that cannot fit the frame without crossing a high mark. See
[Backpressure](Backpressure) for the admission loop and the reserved control
node.

## Native transport

Signature summary from `src/native_stream.zig`; not a standalone program:

```zig
pub fn Transport.init(
    io: std.Io,
    stream: std.Io.net.Stream,
    storage: TransportStorage,
) Error!Transport;
pub fn Transport.reader(self: *Transport) *std.Io.Reader;
pub fn Transport.writer(self: *Transport) *std.Io.Writer;
```

`TransportStorage` holds a non-empty read buffer and a non-empty write buffer.
They must be disjoint from each other and from all connection or split storage.
`Transport.init` rejects an empty or overlapping pair with `error.InvalidLength`.

This excerpt is from `examples/echo_client.zig` lines 56-59:

```zig
var transport = try tachyon.NativeTransport.init(io, stream, .{
    .read_buffer = &buffers.transport_read,
    .write_buffer = &buffers.transport_write,
});
```

Run the HTTP handshake or server upgrade over `transport.reader()` and
`transport.writer()` before binding a wrapper. The native wrappers start at the
post-handshake frame boundary.

The caller owns the original `std.Io.net.Stream`. The adapter never closes it.
Readiness and suspension come from the caller's `std.Io` through the stream
reader and writer; the adapter never polls, spins, or spawns a task.

## Native wrappers

| Type | Construction | Delegates to |
| --- | --- | --- |
| `NativeWebSocket` | `NativeWebSocket.init(transport, storage, config)` | `connection.WebSocket` |
| `NativeSplit` | `NativeSplit.init(transport, storage, config)` | `split.Split` |

Both wrappers add no protocol state, masking policy, close policy, or queueing.
They expose the connection methods and the latched `read_failure` and
`write_failure` accessors.

`Transport` accepts one wrapper. The `bound` flag is one-way: after a
`NativeWebSocket` or `NativeSplit` binds the reader and writer interfaces, a
second wrapper returns `error.InvalidLength`. Dropping a wrapper does not rewind
or release the stream.

The root module aliases the split surface as `Split`, `WebSocketRead`,
`WebSocketWrite`, `FragmentCollectorRead`, `SplitStorage`, and `SplitConfig`.

The transport must keep a stable address after binding; wrappers store pointers
to its embedded interfaces. Moving a bound transport invalidates those pointers.

`Transport.stream_read_error()` and `Transport.stream_write_error()` expose the
underlying stream error behind a mapped `error.IoError`. Ordinary end-of-stream
does not set those fields.

## Lifetimes

- Split storage and transport storage must outlive the split pair.
- The original stream must outlive the transport and every wrapper.
- The transport must not move after binding.
- A returned frame payload borrows read-half storage until the next read.
- The caller closes the stream. Neither the adapter nor the split pair does.
- One transport accepts one wrapper; do not bind both an unsplit and a split
  wrapper to the same transport.

## Full examples

- [examples/echo_server_split.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server_split.zig):
  one-shot upgrade, split storage, and raw echo through the pair.
- [examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig):
  unsplit native wrapper and raw echo.
- [examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig):
  native client transport and unsplit wrapper.

## Next

Continue to [Handshake and Upgrade](Handshake-and-Upgrade) for request
validation, the 101 response, and extension negotiation.

Related: [Backpressure](Backpressure), [Handshake and Upgrade](Handshake-and-Upgrade),
[Buffers and Lifetimes](Buffers-and-Lifetimes).

## Repository references

- [src/split.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/split.zig)
- [src/native_stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/native_stream.zig)
- [examples/echo_server_split.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server_split.zig)
- [examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig)
- [tests/split-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/split-test)
- [tests/native-stream-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/native-stream-test)
