[Home](Home) > Troubleshooting

# Troubleshooting

Turn typed errors and symptoms into a fix. Capture the exact error, the local
role, the call path, and which buffers are caller-owned before changing code.

## First response

1. Record the exact Zig error name, not just the log line.
2. Record the role (`client` or `server`) and the operation (`init`, `read`,
   `write`, `flush`, handshake, upgrade, compress, or inflate).
3. List the storage regions and the reader and writer buffers, including which
   ones overlap.
4. Note whether the connection previously observed a close or a failed write.
5. Reproduce with the smallest payload and the smallest buffer that still fails.

## Error taxonomy

| Group | Errors | Typical meaning |
| --- | --- | --- |
| Wire protocol | `ProtocolError`, `InvalidOpcode`, `InvalidFragment`, `InvalidContinuationFrame`, `InvalidCloseCode`, `InvalidUTF8` | Peer data violates RFC 6455 or RFC 7692 position rules. |
| Compatibility names | `ReservedBitsNotZero`, `ControlFrameFragmented`, `PingFrameTooLarge`, `InvalidCloseFrame` | Retained in the shared error set; the current zslay boundary collapses these failures into `ProtocolError`. |
| Size and layout | `FrameTooLarge`, `BufferTooShort`, `InvalidLength`, `QueueFull` | A caller bound, storage layout, or queue capacity is wrong. |
| Handshake | `InvalidHttpRequest`, `MissingSecWebSocketKey`, `InvalidSecWebsocketVersion`, `InvalidSecWebSocketAccept`, `InvalidStatusCode`, `InvalidUpgradeHeader`, `InvalidConnectionHeader` | The HTTP upgrade or response is malformed or rejected. |
| Compatibility name | `HTTPError` | Retained in the shared set; current handshake and upgrade code return specific HTTP errors instead. |
| Transport | `UnexpectedEOF`, `IoError`, `ConnectionClosed`, `SendError` | The stream ended, failed, or a close obligation could not be sent. |
| Flow and masking | `WouldBlock`, `PayloadMasked`, `PayloadNotMasked`, `MaskingKeyRequired` | Admission is paused or the role/mask policy is inconsistent. |

`WebSocketError` is the shared set. The deflate codec has its own
`DeflateError`, and the pub/sub hub has `PubSubInitError`, `PubSubError`,
`PubSubSubscribeError`, and `PubSubPublishError`. Do not flatten those into
`WebSocketError` in diagnostics.

## Diagnostic helpers

| Helper | Use |
| --- | --- |
| `description(err)` | Static display text for a `WebSocketError`. IO, HTTP, and status detail stays at the boundary. |
| `is_protocol_error(err)` | True for RFC 6455 violations that close with 1002 or 1007. |
| `is_fatal(err)` | False only for `WouldBlock`, `BufferTooShort`, and `QueueFull`. |
| `is_utf8_error(err)` | Accepts both `InvalidUTF8` and zslay's `InvalidUtf8`. |
| `is_eof_error(err)` | Accepts `UnexpectedEOF` and `EndOfStream`. |
| `to_close_code(err)` | Close code for a peer-caused wire failure, or null when no close is appropriate. |
| `invalid_status_code(status, status_out)` | Returns `InvalidStatusCode` and records the rejected HTTP status. |
| `is_at_wire_boundary()` | Reset-safety predicate after a read error. |
| `reset()` | Clears the read latch and receive state; keeps `closed`, TX, and the write latch. |
| `reset_tx()` | Clears TX, the write latch, `closed`, and policy state. |
| `stream_read_error()` | Detailed reader failure behind a mapped `IoError`. |
| `stream_write_error()` | Detailed writer failure behind a mapped `IoError`. |

## Configuration and storage

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `error.InvalidLength` at connection init | `write_buffer` is 14 bytes or shorter, `close_buffer` is shorter than 2 bytes, `tx_nodes` is empty while automatic replies are enabled, or storage regions overlap. | Use at least 15 bytes (longer than `MaxFrameHeaderLen`), at least 2 close bytes, one or more transmit nodes for auto replies, and disjoint regions. |
| `error.InvalidLength` at split construction | Read storage overlaps write storage. | Give each half its own regions. |
| `error.InvalidLength` at native transport init | A transport buffer is empty or overlaps the other transport buffer. | Size both buffers and keep them disjoint; the wrapper checks protocol storage. |
| `error.InvalidLength` from `FragmentCollector.init` | `max_message_size` exceeds `zslay.MaxPayloadLen`. | Lower the limit; the collector does not clamp. |
| `error.BufferTooShort` from `Frame.close` | The close storage cannot hold the two-byte code plus the reason. | Enlarge the close buffer, or shorten the reason. |
| An invalid close copy | The reason slice aliases the close storage. | Use a separate reason slice; `Frame.close` copies with `@memcpy`, which requires disjoint ranges. |
| `error.BufferTooShort` on read | `frame_buffer` is smaller than the accepted payload. | Size it to the largest accepted payload, including a 125-byte control payload. |
| `error.BufferTooShort` from a collector | `message_buffer` is smaller than the assembled message. | Size it to at least `max_message_size - 1`. |
| `error.BufferTooShort` from handshake | Head storage is under four bytes, the head did not fit, or the storage overlaps the reader buffer. | Enlarge the head buffer and make it disjoint from the reader buffer. |
| `error.MaskingKeyRequired` | A client config has no `mask_keys`. | Supply a `MaskKeySource`, even if auto-mask is disabled. |
| `error.InvalidWaterMarks` | A high-water mark is zero or a low mark exceeds its high mark. | Set both high marks and order the low marks below them. |
| `error.InvalidLength` with backpressure | Fewer than two `tx_nodes`, or `high_water_frames` exceeds `tx_nodes.len - 1`. | Add nodes or lower the frame mark. |

`error.InvalidLength` frequently means overlapping buffers, not a bad protocol
message. Check pointer ranges first.

## Handshake and upgrade

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `error.InvalidHttpRequest` | Malformed request or response head, bad target, duplicate required fields, body framing header, or a response subprotocol header. | Validate with `validate_request`; do not offer subprotocols. |
| `error.MissingSecWebSocketKey` | The request has no key. | Send exactly one canonical base64 `Sec-WebSocket-Key`. |
| `error.InvalidSecWebsocketVersion` | Version is missing, duplicated, or not `13`. | Send exactly one `Sec-WebSocket-Version: 13`. |
| `error.InvalidSecWebSocketAccept` | The response accept token is missing, duplicated, or wrong. | Let `handshake.client` or `verify` check it; do not hand-compute. |
| `error.InvalidStatusCode` | The response status is not 101. | Read `status_out`; it records the rejected status. |
| `error.InvalidUpgradeHeader` | `Upgrade` does not contain `websocket`. | Fix the request or response header. |
| `error.InvalidConnectionHeader` | `Connection` lacks `Upgrade` or contains `close`. | Send `Connection: Upgrade`. |
| `error.HTTPError` | Compatibility name in the shared set; current handshake and upgrade code return specific HTTP errors instead. | Use the specific error and `status_out`; do not wait for `HTTPError`. |

Server request validation leaves the writer untouched. Do not send a 101 after a
validation failure. A client handshake may already have written its request
before response verification fails; decide whether to discard or reuse that
transport.

Head storage must be at least four bytes and disjoint from the reader buffer. A
server that coalesces the 101 and the first frame leaves the frame bytes
buffered in the reader; do not consume them outside the frame path.

## Read path

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `error.UnexpectedEOF` | The head, header, or payload ended early. | Treat as a closed or truncated peer; do not retry the same read. |
| `error.IoError` | The reader or writer failed. | Inspect `NativeTransport.stream_read_error()` or `stream_write_error()` for detail. |
| `error.InvalidUTF8` | A clear FIN text frame, assembled text message, chunked text message, or close reason is invalid UTF-8. | Reject the message; compressed text must be inflated before validation. |
| `error.FrameTooLarge` | The exclusive message limit was exceeded, or the configured maximum is zero. | Raise `max_message_size` or reject the peer; zero is a configuration choice. |
| `error.ConnectionClosed` | `closed` was set by a locally queued close or by a validated inbound close under `auto_close`. | Stop non-close reads and writes; a peer close with `auto_close` off does not itself set `closed`, and a later peer close may still be delivered. |
| `error.PayloadMasked` | A masked frame reached a layer that requires clear bytes. | The fix depends on the role and path; see the cases below. |
| `error.ProtocolError` | zslay rejected reserved bits, fragment order, a control-frame rule, or another wire invariant. | Treat it as a peer protocol failure and close with 1002 when appropriate. |

The raw connection validates clear FIN text frames only. A fragmented text
message whose invalid bytes span frames is not validated as a whole unless you
use `FragmentCollector` or `MessageReader`. Coordinate the limit change with the
in-flight message: a lowered cumulative limit is clamped while a fragmented
message is active.

### PayloadMasked by role and path

| Path | Meaning and fix |
| --- | --- |
| Client connection | Any masked inbound frame is a peer protocol violation. The server must send unmasked frames. Enabling auto-mask on the client does not fix a non-conforming server. |
| Server raw `WebSocket.read_frame` with `auto_apply_mask = false` | A masked control frame is delivered with its masking key, not returned as an error. Do not treat the ciphertext as a validated close code or reason. |
| `MessageReader` or `FragmentCollectorRead` (the split `FragmentCollector`) with `auto_apply_mask = false` | The stream latches `PayloadMasked`. Enable auto-mask on the server and reset the stream latch to recover. |

The standalone `FragmentCollector` always unmasks its own reads and has no
`auto_apply_mask` option. Direct `Fragments.accumulate` callers must pass clear
frames; a masked input returns `error.PayloadMasked`.

## Write and flow control

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `error.WouldBlock` | The backpressure policy paused data admission, or a non-empty queue cannot fit the frame. | Flush and retry; this is not fatal. |
| `error.QueueFull` | zslay's bounded transmit ring is full and no policy admitted the frame. | Flush, reduce the burst, or add `tx_nodes` with a valid policy. |
| `error.PayloadMasked` | The outbound frame already has a masking key. | Pass a clear payload; the connection masks client frames. |
| `error.PayloadNotMasked` | A client cannot produce a conforming masked frame, usually because `auto_apply_mask` is off. | Enable auto-mask or do not write from that client. |
| `error.SendError` | A split read obligation returned `WouldBlock` after the frame was consumed. | The reply cannot be retried. Discard the transport, or call `Split.reset()` to clear the read-half latch. Use `reset_tx` only when the sink itself latched a write failure. |
| A later write returns the same failure | `write_failure` is latched after a send or flush failure. | `reset_tx` only if the transport is being discarded. |

`SendError` is stored in the read half's `read_failure` by
`WebSocketRead.read_frame` (`src/split.zig`). `Split.reset_tx()` resets only the
write half, so it does not clear a read-half `SendError`.

A partial write failure is terminal. The bytes already accepted by the transport
cannot be un-sent, and a retry would duplicate or corrupt the stream.

`is_backpressured()` reports only the latched paused phase. A write can still
return `WouldBlock` when the phase is writable but the next frame does not fit.
Use the error as the admission result.

## Reset matrix

| Situation | Safe action |
| --- | --- |
| Mid-frame read failure | Do not call `reset` and continue on the same transport. The reader is already advanced. Discard the transport. |
| Clean wire boundary and a recoverable read latch | `reset()` clears the read latch and receive state. It keeps `closed`, the TX queue, and the write latch. |
| Transport failure or discard | `reset_tx()` clears the TX queue, write latch, `closed`, and policy state. |
| Terminal close in `MessageReader` | `reset()` does not clear the terminal close. Use a new connection. |
| Abandoned partial `MessageWriter` message | `reset_tx()` and discard the transport; there is no writer reset. |
| Split read latch | `Split.reset()` resets the read half only. |
| Split write latch | `Split.reset_tx()` resets the write half only. |

## Native adapter

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `error.InvalidLength` at `NativeWebSocket.init` or `NativeSplit.init` | The transport is already bound, or transport buffers overlap protocol storage. | Use one wrapper and disjoint buffers. |
| Garbage reads after moving a wrapper | The bound `Transport` was moved. | Keep the transport at a stable address. Rebind with a fresh transport. |
| `error.IoError` with no detail in the connection | The stream error is behind the mapped boundary. | Read `stream_read_error()` or `stream_write_error()`. |
| The socket stays open after the wrapper is dropped | The adapter never closes it. | Close the original `std.Io.net.Stream` yourself. |
| A second wrapper fails | `bound` is one-way. | Do not reuse a transport after a wrapper binds it. |

Ordinary end-of-stream does not set `stream_read_error` or `stream_write_error`.
Those fields expose transport failures behind a mapped `IoError`.

## Escalation

For a bug report, include:

- the exact error name and whether it is latched;
- the role and the smallest call sequence;
- the storage sizes and any overlapping regions;
- whether the connection is unsplit, split, or native;
- whether compression, backpressure, or pub/sub is composed;
- Zig version `0.17.1`.

Use the [issue tracker](https://github.com/farbenbuilds/tachyon/issues) for
non-security bugs. Report vulnerabilities through
[SECURITY.md](https://github.com/farbenbuilds/tachyon/blob/main/SECURITY.md),
not a public issue. Do not include payload bytes, tokens, or secrets in a report.

This excerpt is the example server's read error handling from
`examples/echo_server.zig` lines 70-73:

```zig
const frame = ws.read_frame() catch |err| {
    if (err == error.ConnectionClosed or tachyon.is_eof_error(err)) return;
    return err;
};
```

The outer handler logs only non-close, non-EOF, non-I/O failures through
`tachyon.description`. It does not log payload bytes.

## Next

Return to [Home](Home) for the learning path and page map.

Related: [Core API](Core-API), [Buffers and Lifetimes](Buffers-and-Lifetimes),
[Handshake and Upgrade](Handshake-and-Upgrade),
[Testing and Autobahn](Testing-and-Autobahn).

## Repository references

- [src/error.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/error.zig)
- [src/connection.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/connection.zig)
- [src/split.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/split.zig)
- [src/native_stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/native_stream.zig)
- [tests/error-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/error-test)
- [tests/connection-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/connection-test)
- [tests/handshake-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/handshake-test)
- [tests/native-stream-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/native-stream-test)
- [examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig)
- [SECURITY.md](https://github.com/farbenbuilds/tachyon/blob/main/SECURITY.md)
