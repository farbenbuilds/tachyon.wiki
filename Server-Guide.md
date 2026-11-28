[Home](Home) > Server Guide

# Server Guide

A complete server path from an accepted `std.Io.net.Stream` to an echo loop,
including the strict HTTP upgrade and the rule that storage construction happens
before the 101 response.

## Server flow

1. Accept a `std.Io.net.Stream` from a listener.
2. Build a `NativeTransport` over caller-owned read and write buffers.
3. Read and validate the upgrade request with `upgrade.incoming`.
4. Construct the unsplit `NativeWebSocket` or the split pair before writing the
   101 response.
5. Write the 101 with `handshake.write_response`, then flush the writer.
6. Read and write frames. Automatic pong and close replies stay in the
   connection.
7. Close the stream yourself. The adapter never closes it.

Build the examples with `zig build examples`, then run
`./zig-out/bin/tachyon-echo-server`. The split variant is
`./zig-out/bin/tachyon-echo-server-split`; both default to port 8080.

## Accept loop

The example accepts sequentially and dispatches each connection into a bounded
`std.Io.Group`. This is an excerpt from `examples/echo_server.zig` lines 135-146;
the listener, `io`, and group setup are above it:

```zig
var group: std.Io.Group = .init;
defer group.cancel(io);

while (true) {
    const stream = listener.accept(io) catch |err| switch (err) {
        error.ConnectionAborted => continue,
        else => return err,
    };
    group.async(io, serveConnection, .{ io, init.gpa, stream });
}
```

The group limit is configured on the `std.Io.Threaded` instance. At the limit,
work can run inline instead of on a separate task. The library does not create
threads or tasks for you.

Each connection needs its own storage. The example allocates one `Buffers` struct
per connection and closes the stream in a `defer`. Sharing protocol buffers
between concurrent connections would alias live payloads.

## Transport and head storage

`NativeTransport.init(io, stream, storage)` binds the two stream directions to
the `std.Io.Reader` and `std.Io.Writer` interfaces used by the connection. This
is an excerpt from `examples/echo_server.zig` lines 53-56; `io`, `stream`, and
`buffers` are caller values:

```zig
var transport = try tachyon.NativeTransport.init(io, stream, .{
    .read_buffer = &buffers.transport_read,
    .write_buffer = &buffers.transport_write,
});
```

Both buffers must be non-empty and disjoint. The transport itself must keep a
stable address after a wrapper binds it. The caller keeps ownership of the
original `std.Io.net.Stream`.

One connection also needs a head buffer for the HTTP request. It must be at least
four bytes, must not overlap the reader's internal buffer, and must remain valid
while the request view is used. Keep it disjoint from transport and connection
storage as well. A 16 KiB buffer is a common choice. Bytes after the request head
stay buffered in the reader for the frame path; do not read them yourself.

## Strict upgrade

`upgrade.incoming(reader, head_storage)` reads one HTTP head and runs
`handshake.validate_request`. It writes nothing. Validation requires:

- `GET` over HTTP/1.1;
- exactly one valid `Host`;
- no body framing header;
- `Connection` containing the `Upgrade` token and not `close`;
- `Upgrade` containing the `websocket` token;
- exactly one canonical base64 `Sec-WebSocket-Key`;
- exactly one `Sec-WebSocket-Version: 13`;
- an origin-form request target.

Any failure returns a typed error and leaves the writer untouched. Do not write a
101 after a failure.

`upgrade.incoming` returns an `IncomingUpgrade`, which exposes only the validated
`request` view. The key is `incoming.request.key`; the request view borrows
`head_storage`.

## Bind before 101

A storage or configuration failure must happen before the client sees a
successful upgrade.

For the unsplit path, construct `NativeWebSocket` first. This is an excerpt
from `examples/echo_server.zig` lines 61-64; `transport` and `buffers` are set
up above:

```zig
var ws = try tachyon.NativeWebSocket.init(&transport, connectionStorage(buffers), .{
    .role = .server,
    .options = .{ .max_message_size = max_message_size },
});
```

`NativeWebSocket.init` checks the transport buffers against the connection
storage, validates the storage layout, and binds the transport. Only then write
the response.

For the split path, `IncomingUpgrade.upgrade` performs the same ordering
internally: it constructs the split pair with `split.after_handshake_split`, then
writes and flushes the 101. The one-shot `upgrade.upgrade` does the same after
reading the request.

## Write the 101

`handshake.write_response` writes the status line and headers for a validated
client key. It does not flush. This is an excerpt from
`examples/echo_server.zig` lines 66-67:

```zig
try tachyon.handshake.write_response(transport.writer(), incoming.request.key);
transport.writer().flush() catch |err| return tachyon.from_writer(err);
```

For a negotiated extension, use `handshake.write_response_with_extensions` with
the selected response, or let `IncomingUpgrade.upgrade_with_extensions` write it
after constructing the split. In the upgrade path, the server role and
`allow_rsv1` are set on a config copy; a caller cannot accidentally build a
client-role pair for a server response. If you write the 101 manually over an
unsplit connection, set `allow_rsv1` in the config yourself.

## Echo loop

This is an excerpt from `examples/echo_server.zig` lines 52-87. It shows the full
transport, validation, bind-before-101, response, and raw frame loop:

```zig
fn handle(io: std.Io, stream: std.Io.net.Stream, buffers: *Buffers) tachyon.WebSocketError!void {
    var transport = try tachyon.NativeTransport.init(io, stream, .{
        .read_buffer = &buffers.transport_read,
        .write_buffer = &buffers.transport_write,
    });

    const incoming = try tachyon.upgrade.incoming(transport.reader(), &buffers.head);

    // Validate and construct the connection before committing the 101 response.
    var ws = try tachyon.NativeWebSocket.init(&transport, connectionStorage(buffers), .{
        .role = .server,
        .options = .{ .max_message_size = max_message_size },
    });

    try tachyon.handshake.write_response(transport.writer(), incoming.request.key);
    transport.writer().flush() catch |err| return tachyon.from_writer(err);

    while (true) {
        const frame = ws.read_frame() catch |err| {
            if (err == error.ConnectionClosed or tachyon.is_eof_error(err)) return;
            return err;
        };

        switch (frame.opcode) {
            // The connection already validates and echoes a peer close before
            // returning the frame.
            .close => return,
            // Echoing each data frame preserves fragmentation as received.
            .text, .binary, .continuation => {
                try ws.write_frame(frame);
                try ws.flush();
            },
            else => {},
        }
    }
}
```

The application does not echo ping frames. The connection answers pings
automatically when the role can produce a conforming frame. It also validates
and echoes a peer close before returning it.

The raw loop preserves fragmentation and validates only clear FIN text frames.
Use `FragmentCollector` or `MessageReader` when a fragmented text message must be
validated as a whole. See [Messages and Streaming](Messages-and-Streaming).

## Split variant

The split example uses the one-shot upgrade. This is an excerpt from
`examples/echo_server_split.zig` lines 63-74:

```zig
var upgraded = try tachyon.upgrade.upgrade(
    transport.reader(),
    transport.writer(),
    &buffers.head,
    splitStorage(buffers),
    .{
        .role = .server,
        .options = .{ .max_message_size = max_message_size },
    },
);

var ws = &upgraded.websocket;
```

`upgrade.upgrade` reads and validates the request, constructs both halves, writes
the 101, and flushes it. On return, the split pair is ready for frames.
Automatic pong and close replies are routed through the write half. See
[Split and Native Transport](Split-and-Native-Transport) for the sink contract
and storage rules.

## Shutdown

The caller owns the stream. The native adapter never closes it, so keep a
`defer stream.close(io)` around the connection lifetime.

To initiate a graceful close, build a close frame over caller-owned storage,
write it through the connection, and flush. The connection validates the close
payload at send time. A peer close that arrives through `read_frame` is already
echoed when policy allows.

## Pitfalls

- Do not write the 101 before request validation and connection or split storage
  construction succeed.
- Bytes after the request head remain buffered in the reader. Do not consume them
  outside the frame path.
- The upgrade path forces the server role. Do not construct a client-role pair
  for a server response.
- The one-shot upgrade does not inspect `Origin`. Apply origin policy in your
  application before calling it if you need one.
- The raw echo examples preserve fragmentation and do not validate
  cross-fragment UTF-8.
- The example accept loop is sequential; concurrency is bounded by the caller's
  `std.Io` group.
- One transport accepts one wrapper. Do not bind both an unsplit and a split
  wrapper to the same transport.
- Do not move a bound transport; wrappers hold pointers into it.

## Next

Continue to [Client Guide](Client-Guide) for the corresponding connect and
handshake path.

Related: [Client Guide](Client-Guide), [Handshake and Upgrade](Handshake-and-Upgrade),
[Split and Native Transport](Split-and-Native-Transport),
[Buffers and Lifetimes](Buffers-and-Lifetimes).

## Repository references

- [src/upgrade.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/upgrade.zig)
- [src/native_stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/native_stream.zig)
- [src/handshake.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/handshake.zig)
- [examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig)
- [examples/echo_server_split.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server_split.zig)
- [tests/upgrade-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/upgrade-test)
