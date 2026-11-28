[Home](Home) > Core API

# Core API

Reference for the frame facade and the unsplit connection. Signatures on this
page match the public exports; see the linked source for the complete
documentation comments.

## Frame facade

`tachyon.Frame` is a pure record over caller-owned payload bytes:

| Name | Meaning |
| --- | --- |
| `Frame.fin` | Final-fragment bit. |
| `Frame.opcode` | `text`, `binary`, `continuation`, `close`, `ping`, or `pong`. |
| `Frame.masking_key` | Present exactly when the payload bytes are masked on the wire. |
| `Frame.payload` | `tachyon.Payload`, which is `[]u8`. |
| `Frame.rsv1` | Negotiated RSV1 bit; false unless an extension is active. |
| `tachyon.Payload` | `[]u8`; mutable so masking can happen in place. |
| `tachyon.OpCode` | `zslay.Opcode`. |
| `tachyon.CloseCode` | `zslay.StatusCode`. |
| `tachyon.MaskingKey` | Four-byte key from zslay. |
| `tachyon.MaxHeadSize` | `zslay.MaxFrameHeaderLen`, the largest serialized header. |

Opcode conversion helpers are `opcode_from_u8`, `opcode_to_u8`,
`close_code_from_u16`, `close_code_to_u16`, `is_valid_close_code`, `is_allowed`,
`is_control`, and `validate_close_payload`. The validators stay authoritative in
zslay.

## Frame construction

| Constructor | Behavior |
| --- | --- |
| `Frame.init(fin, opcode, masking_key, payload)` | Builds a frame with RSV1 clear. A non-null key means the payload must already be masked. |
| `Frame.init_rsv1(fin, opcode, rsv1, masking_key, payload)` | Builds a frame with an explicit negotiated RSV1 bit. |
| `Frame.text(payload)` | FIN text frame, unmasked, RSV1 clear. |
| `Frame.binary(payload)` | FIN binary frame, unmasked, RSV1 clear. |
| `Frame.ping(payload)` | FIN ping frame. |
| `Frame.pong(payload)` | FIN pong frame. |
| `Frame.close_raw(payload)` | FIN close frame over an already encoded payload. |
| `Frame.close(code, reason, storage)` | Encodes the 16-bit code and reason into `storage` and returns a close frame. |

`Frame.close` returns `error.BufferTooShort` when `storage` cannot hold two code
bytes plus the reason. It does not validate the code or the UTF-8 reason; zslay
does that when the frame is queued through a connection. `reason` must not alias
`storage`, because it is copied with `@memcpy`.

## Frame writes

| Function | Behavior |
| --- | --- |
| `Frame.write(frame, buf)` | Encodes header and payload into `buf` and returns the written slice. `buf` must not alias the payload. |
| `Frame.writev(frame, writer)` | Writes the header and payload through a `std.Io.Writer` using one vectored drain where supported. |
| `Frame.fmt_head(frame, head)` | Serializes only the header and returns its length. |
| `Frame.header_len(frame)` | Returns the wire header size for this payload and masking state. |
| `Frame.write` and `Frame.writev` | Encode any close payload without close-code or UTF-8 validation. |

Send close frames through `WebSocket.write_frame` when you need protocol
validation. The frame facade is a serializer, not a close-policy layer.

## Masking helpers

| Function | Behavior |
| --- | --- |
| `Frame.mask(frame, key)` | Stores `key` and XORs the payload in place at offset zero. Asserts the frame is currently unmasked. |
| `Frame.unmask(frame)` | XORs with the stored key and clears `masking_key`. A second call is a no-op. |
| `unmask(payload, key)` | Unmasks a whole payload at offset zero. |
| `unmask_at(payload, key, pos)` | Unmasks a chunk whose first byte sits at `pos` in the full payload. |

Do not pre-mask a frame and pass it to `write_frame` or `enqueue_frame`: the
connection owns outbound masking and rejects `masking_key != null` with
`error.PayloadMasked`.

## Connection types

| Name | Meaning |
| --- | --- |
| `tachyon.WebSocket` | Role-aware policy over one zslay connection. |
| `tachyon.ConnectionOptions` | Policy options; see below. |
| `tachyon.ConnectionConfig` | Required `role`, optional `options`, optional `mask_keys`. |
| `tachyon.ConnectionStorage` | Caller-owned frame, transmit-node, write, close, and mask storage. |
| `tachyon.MaskKeySource` | Seeded ChaCha8 source for client-to-server mask keys. |
| `tachyon.Role` | `zslay.EndpointRole`: `client` or `server`. |

`ConnectionOptions` fields and defaults:

| Field | Default | Notes |
| --- | --- | --- |
| `auto_apply_mask` | `true` | Server inbound unmasking and client outbound masking. |
| `auto_close` | `true` | Validate inbound close payloads and echo or reply with 1002. |
| `auto_pong` | `true` | Reply to inbound pings when the role can produce a conforming frame. |
| `writev` | `true` | Prefer vectored writes for larger payloads. |
| `writev_threshold` | `1024` | Payloads larger than this threshold use the vectored path. |
| `max_message_size` | `64 << 20` | Exclusive inbound bound; zero rejects every frame. Clamped to `zslay.MaxPayloadLen`. |
| `backpressure` | `null` | Optional `BackpressureLimits`; see [Backpressure](Backpressure). |
| `allow_rsv1` | `false` | Set only after negotiating an RSV1 extension. |

A complete options value you can embed in a server config:

```zig
const options: tachyon.ConnectionOptions = .{
    .auto_apply_mask = true,
    .auto_close = true,
    .auto_pong = true,
    .writev = true,
    .writev_threshold = 1024,
    .max_message_size = 64 * 1024,
    .backpressure = null,
    .allow_rsv1 = false,
};
```

For a client, `ConnectionConfig.mask_keys` is required even when
`auto_apply_mask` is false. The setter `set_auto_apply_mask(true)` must remain
infallible, so the source is validated at construction.

## Connection construction

`WebSocket.init(reader, writer, storage, config)` requires:

- a caller-owned `*std.Io.Reader` and `*std.Io.Writer`;
- a `ConnectionStorage` whose slices outlive the connection;
- a role;
- a mask-key source for clients.

Construction validates that `write_buffer` is longer than
`zslay.MaxFrameHeaderLen` (14 bytes, so at least 15 bytes is required), that
`close_buffer` is at least two bytes, and that storage regions, the reader
buffer, and the writer buffer are pairwise disjoint. A configured backpressure
policy requires at least two `tx_nodes`. Invalid layouts return
`error.InvalidLength`.

This excerpt is the client storage from `examples/echo_client.zig` lines 21-40;
surrounding imports and `main` are omitted. The binding is shown below.

```zig
const Buffers = struct {
    frame_buffer: [max_message_size]u8 = undefined,
    transport_read: [transport_buffer_len]u8 = undefined,
    transport_write: [transport_buffer_len]u8 = undefined,
    connection_write: [connection_write_len]u8 = undefined,
    close_buffer: [125]u8 = undefined,
    mask_scratch: [1024]u8 = undefined,
    head: [head_len]u8 = undefined,
    tx_nodes: [tx_node_count]tachyon.zslay.FrameNode = undefined,
};

fn connectionStorage(buffers: *Buffers) tachyon.ConnectionStorage {
    return .{
        .frame_buffer = &buffers.frame_buffer,
        .tx_nodes = &buffers.tx_nodes,
        .write_buffer = &buffers.connection_write,
        .close_buffer = &buffers.close_buffer,
        .mask_scratch = &buffers.mask_scratch,
    };
}
```

This excerpt is the native client binding from the same file, lines 71-75:

```zig
var ws = try tachyon.NativeWebSocket.init(&transport, connectionStorage(&buffers), .{
    .role = .client,
    .options = .{ .max_message_size = max_message_size },
    .mask_keys = tachyon.MaskKeySource.from_seed(seed),
});
```

## Reads

`WebSocket.read_frame()` reads one raw wire frame and applies automatic control
policy. `WebSocket.read_event(was_closed, reply_out)` is the lower-level form:
it returns one frame or reports an automatic reply obligation without writing.

- Returned payloads borrow `frame_buffer` until the next read.
- Automatic pong and close replies are written and flushed before `read_frame`
  returns.
- Clear FIN text frames are UTF-8 validated. Non-FIN fragments and
  continuations are delivered raw; use [Messages and Streaming](Messages-and-Streaming)
  for cross-fragment validation.
- Inbound frames are unmasked when `auto_apply_mask` is true. It also gates
  automatic replies: a client with it disabled receives inbound frames without
  automatic pong or close echoes it cannot mask.
- Read failures latch until `reset`, except `ConnectionClosed` and the
  zero-limit configuration rejection.
- Once `closed` is set (by a locally queued close or by a validated inbound
  close under `auto_close`), later non-close reads and writes return
  `ConnectionClosed`. A peer close with `auto_close` off does not itself set
  `closed`; it is delivered as-is, so later data frames can still be read. A
  later valid peer close frame is delivered even after `closed`;
  `ConnectionClosed` is not latched.

`read_event` never writes. A split caller forwards `reply_out` to the write
half; see [Split and Native Transport](Split-and-Native-Transport).

## Writes and flush

| Function | Behavior |
| --- | --- |
| `write_frame(outgoing)` | Validates, queues, and drains one frame. Does not call `writer.flush()`. |
| `enqueue_frame(outgoing)` | Validates and queues without draining. The payload stays borrowed until `flush`. |
| `send_control(outgoing)` | Automatic-reply path. Bypasses the application control cap and flushes the writer. |
| `flush()` | Drains queued nodes and calls `writer.flush()`. This is the wait point for buffered transports. |

`write_frame` can reuse the inbound `frame_buffer` for a synchronous echo because
it drains before returning. `enqueue_frame` rejects that alias because a later
read can overwrite the borrowed payload. Both public write paths reject reader
and writer buffer aliases and connection scratch storage.

Outbound text is not UTF-8 validated. Validate at the application boundary if
your protocol requires it.

A partial drain failure is terminal for that transport. Do not retry the same
write; `reset_tx` discards the transmit state, but the bytes already accepted by
the transport cannot be un-sent.

## Close behavior

- A successfully queued close frame sets `closed`.
- With `auto_close` on, a clear inbound close is validated. When `closed` was
  not already set (`was_closed` false), a valid close is echoed with the exact
  payload; an invalid close code produces a 1002 reply carrying the validated
  reason when it fits `close_buffer`, or an empty reason otherwise. A peer close
  received after a local close is not echoed and does not produce a 1002; a
  valid close is still delivered.
- The close reason is checked as UTF-8 before the code, matching the documented
  error order.
- Once `closed` is set, non-close reads and writes return
  `error.ConnectionClosed`. Repeated close writes are allowed.
- `ConnectionClosed` is not latched. A later peer close can still arrive.
- With `auto_close` on, a client with `auto_apply_mask` off validates clear
  inbound closes but suppresses echoes and 1002 replies. A validated close still
  sets `closed`.
- Calling `reset` does not clear `closed`; `reset_tx` does.

## Options and setters

| Setter | Effect |
| --- | --- |
| `set_writev(enabled)` | Selects the vectored write path. |
| `set_writev_threshold(threshold)` | Sets the threshold above which payloads use vectored writes. |
| `set_auto_close(enabled)` | Enables or disables close validation and echo. Does not add queue capacity. |
| `set_auto_pong(enabled)` | Enables or disables pong replies. Does not add queue capacity. |
| `set_auto_apply_mask(enabled)` | Controls inbound unmasking and client outbound masking. |
| `set_max_message_size(max_size)` | Sets the exclusive inbound limit, clamped to `zslay.MaxPayloadLen`. |
| `set_mask_keys(source)` | Replaces the client mask source; the source is copied. |
| `reset()` | Clears the read latch and zslay receive state. Keeps `closed`, the transmit queue, and the write latch. |
| `reset_tx()` | Clears the transmit queue, the write latch, `closed`, and the backpressure policy state. |

`reset` is safe only at a wire boundary (`is_at_wire_boundary()`) or when the
transport is discarded. A failed mid-frame read leaves the reader advanced;
resetting protocol state does not rewind the transport.

## Errors

Connection operations return `tachyon.WebSocketError`. The set combines the
fastwebsockets-compatible names, zslay boundary names, and tachyon extensions.
Use the helpers rather than matching strings:

| Helper | Use |
| --- | --- |
| `description(err)` | Static display text. IO and HTTP detail stays at the boundary. |
| `to_close_code(err)` | Close code for a peer-caused wire failure, or null when no close is appropriate. |
| `is_protocol_error(err)` | True for RFC 6455 violations that close with 1002 or 1007. |
| `is_fatal(err)` | False only for `WouldBlock`, `BufferTooShort`, and `QueueFull`. |
| `is_utf8_error(err)` | Accepts both `InvalidUTF8` and zslay's `InvalidUtf8`. |
| `is_eof_error(err)` | Accepts `UnexpectedEOF` and `EndOfStream`. |

See [Troubleshooting](Troubleshooting) for symptom-to-fix mappings.

## Next

Continue to [Buffers and Lifetimes](Buffers-and-Lifetimes) before sizing
storage or reusing payload buffers.

## Repository references

- [src/frame.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/frame.zig)
- [src/connection.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/connection.zig)
- [src/root.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/root.zig)
- [src/error.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/error.zig)
- [tests/frame-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/frame-test)
- [tests/connection-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/connection-test)
- [examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig)
