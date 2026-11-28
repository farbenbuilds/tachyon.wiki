[Home](Home) > Messages and Streaming

# Messages and Streaming

Choose among raw frames, assembled messages, and chunked messages. All three
models use the same connection and the same caller-owned buffers; none of them
allocates a whole message for you.

## Choose a model

| Model | API | Best for | Validation |
| --- | --- | --- | --- |
| Raw frames | `WebSocket.read_frame` | Proxies, frame-preserving echo, custom assembly | Clear FIN text only. |
| Assembled message | `FragmentCollector` | One complete message in a caller buffer | Incremental UTF-8 across fragments. |
| Chunked read | `MessageReader` | Streaming a message without assembling it | Incremental UTF-8 across chunks. |
| Chunked write | `MessageWriter` | Producing a message in fragments | None outbound. |

The raw and chunked paths do not allocate a whole message. The assembled path
copies into a caller-provided `message_buffer`; that buffer bounds one complete
message.

## Raw frame reads

`WebSocket.read_frame()` returns exactly one wire frame per call. It preserves
fragmentation, applies automatic pong and close policy, and validates only clear
FIN text frames. Non-FIN text fragments and continuations are delivered raw, so
a code point split across frames is not validated as a whole. Binary frames
bypass UTF-8 validation.

The echo servers use this path. See
[examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig)
for a frame-preserving echo loop.

`Frame.is_utf8()` validates one unmasked payload. It returns false for masked
frames and must not be used on an RSV1 payload, because compressed bytes are not
text. It is also unsuitable for a non-FIN fragment in isolation; use the
incremental validator or an assembled/chunked reader instead.

## Assembled messages

`FragmentCollector` drives a receive connection and accumulates fragments until
FIN. It returns control frames immediately without disturbing the in-progress
message.

Signature summary from `src/fragment.zig`; not a standalone program:

```zig
pub fn FragmentCollector.init(
    reader: *std.Io.Reader,
    frame_buffer: []u8,
    message_buffer: []u8,
    role: Role,
    max_message_size: usize,
) Error!FragmentCollector;

pub fn FragmentCollector.read_frame(self: *FragmentCollector) Error!Frame;
```

Storage rules:

- `frame_buffer` bounds one inbound frame payload.
- `message_buffer` bounds one complete assembled message.
- Neither buffer may overlap the reader buffer or each other.
- `max_message_size` is exclusive. Zero rejects every frame, and a value above
  `zslay.MaxPayloadLen` returns `error.InvalidLength` instead of clamping.
- Size `message_buffer` to at least `max_message_size - 1` for full limit
  parity. A smaller buffer fails closed with `error.BufferTooShort`.

This excerpt is from `tests/fragment-test/collector_read_test.zig` lines 17-22;
the encoded stream and buffers are set up above it:

```zig
var reader = stream.reader();
var frame_buffer: [64]u8 = undefined;
var message_buffer: [64]u8 = undefined;
var collector = try fragment.FragmentCollector.init(&reader, &frame_buffer, &message_buffer, .client, 64);

const completed = try collector.read_frame();
```

Completed messages borrow `message_buffer` until the next read or reset.
Unfragmented messages and control frames borrow `frame_buffer`.

The standalone collector initializes zslay in strict mode and rejects RSV1. For
negotiated compressed messages, use the connection, stream, or split collector
path with `allow_rsv1` enabled, then inflate at the edge.

The collector does not validate close codes or close reasons. It returns a close
after header-level checks only; the connection layer or the caller must call the
close validator before acting on the payload or echoing it.

`Fragments` is the pure accumulator underneath the collector. Its `accumulate`
method returns null until a fragmented message is complete, returns control
frames immediately, validates text incrementally, and never substitutes U+FFFD.
It has no built-in size cap; direct users must bound input themselves.

## Chunked reads

`MessageReader` yields borrowed payload chunks and exposes message boundaries
with `Chunk.fin`:

Signature summary from `src/stream.zig`; not a standalone program:

```zig
pub fn MessageReader.init(ws: *connection.WebSocket) MessageReader;
pub fn MessageReader.next(self: *MessageReader) Error!Event;

pub const Event = union(enum) {
    chunk: Chunk,
    control: Frame,
    close: Frame,
};

pub const Chunk = struct {
    kind: MessageKind,
    fin: bool,
    rsv1: bool,
    payload: []const u8,
};
```

`MessageKind` is `text` or `binary`. `Chunk.rsv1` is true only on the frame that
carried RSV1; continuation chunks report false. `Chunk.payload` borrows the
connection's `frame_buffer` until the next `next` call.

The root module aliases these types as `MessageChunk`, `MessageEvent`, and
`MessageWriteOptions`.

Control frames may interleave. They arrive as `Event.control` and leave the
message state unchanged. A close aborts the in-progress message and is terminal
at this layer even when `auto_close` is off, because a message stream cannot
continue past a close.

This excerpt is an event loop over a test `ConnectionRig`; it follows the event
shape in `tests/stream-test/reader_chunks_test.zig` and is not a standalone
program:

```zig
var chunks = tachyon.MessageReader.init(&rig.ws);
var fin = false;
while (!fin) {
    switch (try chunks.next()) {
        .chunk => |chunk| {
            // Use chunk.payload before the next call.
            fin = chunk.fin;
        },
        .control => |frame| {
            _ = frame;
        },
        .close => |frame| {
            _ = frame;
            break;
        },
    }
}
```

`MessageReader` validates text incrementally, including code points split across
frames. A first text or binary frame with RSV1 marks the whole message
compressed, so UTF-8 validation is deferred for every continuation until the
extension layer inflates and validates it.

Read errors latch until `reset`, except `ConnectionClosed` and the zero-limit
configuration rejection. A terminal close is not cleared by `reset`. The reset
is safe only at a wire boundary or when the transport is discarded.

## Chunked writes

`MessageWriter` queues one frame per chunk through `enqueue_frame`:

Signature summary from `src/stream.zig`; not a standalone program:

```zig
pub fn MessageWriter.init(ws: *connection.WebSocket, kind: MessageKind) MessageWriter;
pub fn MessageWriter.write(self: *MessageWriter, payload: []u8, fin: bool) Error!void;
pub fn MessageWriter.write_with_options(
    self: *MessageWriter,
    payload: []u8,
    fin: bool,
    options: WriteOptions,
) Error!void;
pub fn MessageWriter.finish(self: *MessageWriter) Error!void;
pub fn MessageWriter.flush(self: *MessageWriter) Error!void;
```

`finish` queues an empty FIN continuation, or an empty FIN first frame when no
chunk was written. `flush` is the only drain point. A finished message needs a
new writer; there is no writer reset.

Writer state advances only after a queue succeeds. A `WouldBlock` or `QueueFull`
chunk can be retried after `flush`; the state still describes the same next
frame. A payload passed to `write` must stay unmodified until `flush` and must
be disjoint from connection read and write storage.

Outbound text is not UTF-8 validated. Validate at the application boundary if
your protocol requires it.

This excerpt is from `tests/stream-test/writer_test.zig` lines 22-26; `rig` is
the test support `ConnectionRig`, not an application type:

```zig
var writer = message.MessageWriter.init(&rig.ws, .text);

var payload = [_]u8{ 'h', 'e', 'l', 'l', 'o' };
try writer.write(&payload, true);
try writer.flush();
```

## UTF-8 rules

- Text is validated incrementally across frames and chunks.
- A code point may span fragments; the pending bytes are carried in `utf8.State`.
- U+FFFD is never substituted for invalid input.
- Binary messages bypass UTF-8 validation.
- Compressed text is not validated until after inflate.
- The raw connection validates clear FIN text frames only, not cross-fragment
  text.
- `validate_utf8`, `is_valid_utf8`, `Utf8State`, and `validate_utf8_reader` are
  available for application-level checks.

## RSV1 and compression

`Frame.rsv1` carries the negotiated bit. `Frame.init_rsv1` sets it explicitly.
The connection rejects RSV1 until `Options.allow_rsv1` is enabled, and zslay
rejects RSV1 on a continuation.

`MessageReader` exposes the compressed-message state through `Chunk.rsv1` and
`is_compressed()`. `MessageWriter.write_with_options` sets RSV1 for one frame;
set it only on the first frame of a compressed message. Control frames are never
compressed.

The stream layer exposes state but does not compress or inflate on its own. The
application composes `tachyon.Deflater` and `tachyon.Inflater` at the edge. See
[Compression](Compression).

## Failure and recovery

- A read or accumulation error latches until `reset`, except
  `ConnectionClosed` and the zero-limit rejection.
- A close is terminal for `MessageReader`; after a delivered close, later
  `next` calls return `ConnectionClosed`.
- `MessageReader.reset` clears its latch, message state, and the connection read
  latch, but deliberately keeps a terminal close.
- `MessageWriter` has no reset. Abandoning a committed partial message requires
  `reset_tx` and discarding the transport.
- A `WouldBlock` or `QueueFull` is not fatal; flush and retry.
- A partial transport write is terminal; do not resume it on the same transport.

## Next

Continue to [Split and Native Transport](Split-and-Native-Transport) for split
halves and the native stream adapter.

Related: [Compression](Compression), [Backpressure](Backpressure),
[Testing and Autobahn](Testing-and-Autobahn).

## Repository references

- [src/stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/stream.zig)
- [src/fragment.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/fragment.zig)
- [src/utf8.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/utf8.zig)
- [tests/stream-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/stream-test)
- [tests/fragment-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/fragment-test)
- [tests/utf8-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/utf8-test)
- [examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig)
