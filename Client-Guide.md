[Home](Home) > Client Guide

# Client Guide

A complete client path from TCP connect to a close frame. The client owns the
socket and every buffer; tachyon owns masking, framing, and handshake
verification.

## Client flow

1. Resolve and connect to the server.
2. Build a `NativeTransport` over caller-owned read and write buffers.
3. Perform the HTTP client handshake over the transport's reader and writer.
4. Seed a client mask-key source from a secure random source.
5. Bind a client-role `NativeWebSocket`.
6. Send and receive frames.
7. Send a close frame and flush, then close the stream.

Build the examples with `zig build examples`. With a server running, execute
`./zig-out/bin/tachyon-echo-client`.

## Connect and transport

This excerpt is from `examples/echo_client.zig` lines 52-59; the address and
buffer setup are above it:

```zig
const address = try std.Io.net.IpAddress.parse(bind_host, bind_port);
var stream = try address.connect(io, .{ .mode = .stream });
defer stream.close(io);

var transport = try tachyon.NativeTransport.init(io, stream, .{
    .read_buffer = &buffers.transport_read,
    .write_buffer = &buffers.transport_write,
});
```

Both transport buffers must be non-empty and disjoint from each other and from
connection storage. Keep the transport at a stable address after binding. The
caller owns and closes the `std.Io.net.Stream`; the adapter never closes it.

## Handshake

`handshake.client` writes the upgrade request, flushes the writer, reads the
response, and verifies `Sec-WebSocket-Accept`. This is an excerpt from
`examples/echo_client.zig` lines 61-69; `io`, `transport`, and `buffers` are set
up above:

```zig
var status: u16 = 0;
_ = try tachyon.handshake.client(
    io,
    transport.reader(),
    transport.writer(),
    .{ .host = "127.0.0.1:8080" },
    &buffers.head,
    &status,
);
```

The `ClientOptions` fields are:

| Field | Meaning |
| --- | --- |
| `host` | `Host` header value, including an optional port. |
| `target` | Origin-form request target; defaults to `/` and must start with `/`. |
| `key` | Optional canonical base64 client key. Null lets `client` generate one. |
| `origin` | Optional `Origin` header value. |
| `extensions` | Extension offer; empty sends no `Sec-WebSocket-Extensions` header. |

`handshake.client` uses the caller's `std.Io` secure random source for a fresh
key unless `key` is set. The response head storage must be at least four bytes,
disjoint from the reader's internal buffer, and large enough for the response.
Bytes after the response head stay buffered for the frame path.

## Mask keys

A client must supply a mask-key source even if `auto_apply_mask` is disabled.
This is an excerpt; `io` and the seed buffer are caller values. The full example
draws the seed with `std.Io.randomSecure` at lines 49-50:

```zig
var seed: [tachyon.connection.mask_seed_len]u8 = undefined;
try std.Io.randomSecure(io, &seed);
const mask_keys = tachyon.MaskKeySource.from_seed(seed);
```

`MaskKeySource.from_seed` initializes a ChaCha8 generator, and `next()` returns
the next four-byte key. The seed must be uniform and secret in production. A
fixed seed is a deterministic test seam only.

This seed is separate from the handshake key. `handshake.client` generates or
accepts the HTTP `Sec-WebSocket-Key`; the mask source produces per-frame
client-to-server masking keys after the upgrade.

## Bind the connection

This excerpt is from `examples/echo_client.zig` lines 71-75:

```zig
var ws = try tachyon.NativeWebSocket.init(&transport, connectionStorage(&buffers), .{
    .role = .client,
    .options = .{ .max_message_size = max_message_size },
    .mask_keys = tachyon.MaskKeySource.from_seed(seed),
});
```

`NativeWebSocket.init` checks the transport buffers against the connection
storage, validates the storage layout, and binds the transport. The client role
requires `mask_keys` at construction.

## Send and receive

Inside a connection loop, the send sequence is:

```zig
try ws.write_frame(tachyon.Frame.text(&payload));
try ws.flush();
```

This is an excerpt from `examples/echo_client.zig` lines 77-78; `ws` and
`payload` are caller values.

`write_frame` queues and drains the frame but does not flush the writer. Call
`flush()` for buffered transports. The connection applies the client mask key
automatically; do not pre-mask the payload.

For reads, `read_frame()` returns one raw frame. The payload borrows the
connection's `frame_buffer` until the next read. Automatic pong and close replies
are written and flushed before the read returns. A peer close is validated
and echoed when policy allows, then returned to the caller.

## Close

`Frame.close` writes the code and reason into caller storage. The storage must
outlive the write call. The connection validates the close payload when it
queues the frame. This is an excerpt from `examples/echo_client.zig` lines 93-96:

```zig
var close_buffer: [125]u8 = undefined;
const close = try tachyon.Frame.close(1000, "done", &close_buffer);
try ws.write_frame(close);
try ws.flush();
```

`Frame.close` does not validate the code or reason itself; the connection's
queue path does. A close frame sets the connection's closed flag after it is
queued, so later non-close writes are refused.

## Deterministic and low-level variants

| Function | Use |
| --- | --- |
| `handshake.client_with_key(reader, writer, options, head_storage, status_out)` | Same as `client`, but requires `options.key` and never reads ambient randomness. |
| `handshake.write_request(writer, options)` | Writes the request only. It does not flush. |
| `handshake.read_response(reader, storage, expected_accept, status_out)` | Reads one response head and verifies it. |
| `handshake.verify(head, expected_accept, status_out)` | Verifies an already-read response head. |
| `handshake.read_response_with_extensions(...)` | Verifies against the client's extension offer. |
| `handshake.verify_with_extensions(...)` | Verifies a head against expected extensions. |

The low-level sequence is useful when the caller controls the transport boundary
or needs a deterministic key. A typical sequence is `write_request`, flush,
`read_response`, then bind the connection.

`status_out` receives the parsed HTTP status even for a non-101 rejection. A
malformed status line returns `error.InvalidHttpRequest` without writing the
status. A non-101 status returns `error.InvalidStatusCode` through
`invalid_status_code`, which records the rejected value.

## Full example

The complete client is
[examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig).
It connects, handshakes, binds, sends one text frame, verifies the echoed bytes,
and closes with status 1000.

## Pitfalls

- A client must supply `mask_keys` even when `auto_apply_mask` is false.
- `auto_apply_mask = false` prevents a client from writing conforming frames and
  suppresses automatic replies. Inbound pings and closes are delivered.
- Seed masking from `std.Io.randomSecure`; a fixed seed is only a test seam.
- `status_out` receives the parsed status for a non-101 rejection.
- The client verifies `Sec-WebSocket-Accept`. A server that omits or mismatches
  it fails with `error.InvalidSecWebSocketAccept`.
- Subprotocol offers are not supported. A response `Sec-WebSocket-Protocol` is
  rejected.
- Response head storage must be disjoint from the reader buffer.
- The client may already have written its request before response verification
  fails. Decide whether to reuse or discard the transport accordingly.
- One transport accepts one wrapper. Do not bind a second wrapper after
  `NativeWebSocket.init` succeeds.

## Next

Continue to [Messages and Streaming](Messages-and-Streaming) to choose between
raw frames, assembled messages, and chunked messages.

Related: [Server Guide](Server-Guide), [Handshake and Upgrade](Handshake-and-Upgrade),
[Compression](Compression), [Buffers and Lifetimes](Buffers-and-Lifetimes).

## Repository references

- [examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig)
- [src/handshake.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/handshake.zig)
- [src/connection.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/connection.zig)
- [src/native_stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/native_stream.zig)
- [tests/handshake-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/handshake-test)
