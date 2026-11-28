[Home](Home) > Compression

# Compression

Use the RFC 7692 permessage-deflate payload codec, then compose it with
negotiated RSV1 at the edge. The connection and stream layers expose RSV1 and
compressed-message state; they never compress or inflate on their own.

## Scope and non-goals

`tachyon.Deflater` and `tachyon.Inflater` transform complete message payloads
with the raw DEFLATE container. They know nothing about opcodes, frames, RSV1,
fragmentation, control frames, or handshake negotiation. The caller supplies
whole payloads and decides when compression applies.

The root module exposes `DeflateConfig` as the alias for `Config`, along with
`DeflaterStorage` and `InflaterStorage`.

Negotiation lives in [Handshake and Upgrade](Handshake-and-Upgrade). The stream
layer lives in [Messages and Streaming](Messages-and-Streaming). This page covers
the codec and the composition rules between them.

## Negotiation

`PerMessageDeflate` carries the four standard parameters:

| Field | Meaning |
| --- | --- |
| `server_no_context_takeover` | Drop the server compressor history between messages. |
| `client_no_context_takeover` | Drop the client compressor history between messages. |
| `server_max_window_bits` | Server-to-client compressor window, 8 through 15; zero means absent. |
| `client_max_window_bits` | Client-to-server compressor window, 8 through 15; zero means absent. |

`effective_server_window_bits()` and `effective_client_window_bits()` return 15
when the field is absent.

The negotiation sequence is:

1. Parse the client offer with `parse_extensions` or
   `parse_extension_offers`.
2. Select a response with `select_permessage_deflate` or
   `select_permessage_deflate_offers`.
3. On the server, pass the selected response to
   `upgrade.upgrade_with_extensions` or
   `IncomingUpgrade.upgrade_with_extensions`.
4. On the client, put the offer in `ClientOptions.extensions` before
   `handshake.client`, or call `read_response_with_extensions` directly.

The upgrade path sets `Options.allow_rsv1` from the selected extension. If you
negotiate manually, set it only after the negotiation succeeds. An empty
extension response keeps the strict no-extension path.

## Deflater

Signature summary from `src/deflate.zig`; not a standalone program:

```zig
pub const Config = struct {
    no_context_takeover: bool = false,
    window_bits: u4 = 15,
};

pub fn Deflater.init(storage: *DeflaterStorage, config: Config) Error!Deflater;
pub fn Deflater.compress(self: *Deflater, input: []const u8, output: []u8) Error![]const u8;
pub fn Deflater.reset(self: *Deflater) Error!void;
```

- `window_bits` accepts 8 through 15. Values 8 through 14 use non-final stored
  blocks, which carry no LZ77 distances and are valid for every negotiated
  window. Value 15 uses the std raw compressor.
- Context takeover is the default. `no_context_takeover` reinitializes the
  compressor before each non-empty message.
- `compress` writes one complete wire payload, including the trailing `0x00`
  octet that completes the sync flush. An empty message is the canonical
  one-byte `0x00` payload.
- Allocate at least `max_compressed_len(input.len)` bytes for `output`. A shorter
  buffer returns `error.OutputTooShort` before the compressor is touched.
- `DeflaterStorage` is roughly 295 KiB. Initialize it at its final address, do
  not copy it after init, and keep it alive for the handle.

`Deflater.reset` discards compressor history and clears the failure latch. It is
not session recovery under context takeover: the peer still holds the discarded
history.

## Inflater

Signature summary from `src/deflate.zig`; not a standalone program:

```zig
pub fn Inflater.init(storage: *InflaterStorage, config: Config) Error!Inflater;
pub fn Inflater.decompress(self: *Inflater, input: []const u8, output: []u8) Error![]const u8;
pub fn Inflater.reset(self: *Inflater) Error!void;
```

- The inflater accepts window bits 8 through 15. It does not enforce a
  negotiated LZ77 distance limit smaller than 15; treat the negotiated window as
  a sender constraint.
- The receiver appends `sync_tail` (`00 00 ff ff`) internally to complete the
  empty non-final stored block. The message must end at a clean block boundary
  with no unconsumed input.
- A zero-length payload is accepted as an empty message. The canonical sender
  form is the one-byte `0x00` payload.
- Exactly-full output succeeds only when the message ends at that byte.
  Otherwise the failure is `error.MessageTooLarge`, or
  `error.InvalidCompressedData` when the overflowing block is BFINAL.
- A BFINAL block, a malformed stream, or a boundary with unconsumed input is
  `error.InvalidCompressedData`.
- `InflaterStorage` is roughly 69 KiB and must keep a stable address.

DEFLATE has no integrity check. Some truncated or corrupted streams can still
decode to a shorter or wrong message, and appending the RFC 7692 tail can
complete a truncated compressed stream into a structurally valid one. Treat
decompressed output as untrusted.

## Edge composition

Receiving a compressed message:

1. Read with `allow_rsv1` enabled, using `MessageReader`, the connection, or a
   split collector.
2. Accumulate the complete compressed payload into a caller buffer. The codec
   expects one complete message, not one fragment at a time.
3. Bound the output before delivery. Use a buffer sized to the configured
   message limit; a smaller buffer produces `MessageTooLarge`.
4. Call `Inflater.decompress`.
5. If the message is text, call `tachyon.validate_utf8` on the decompressed
   bytes before delivering them.
6. For binary, deliver only after the output bound and any application checks.

Sending a compressed message:

1. Build the complete plaintext message.
2. Allocate `max_compressed_len(message.len)` bytes.
3. Call `Deflater.compress`.
4. Write the compressed payload with RSV1 on the first frame only, for example
   `MessageWriter.write_with_options(payload, true, .{ .rsv1 = true })`.
5. If the compressed payload is fragmented, set RSV1 on the first chunk and
   leave it clear on every continuation.
6. Never compress a control frame.

This is a composition sketch, not a complete program:

```zig
// Sketch: not a complete program.
var compressed_buffer: [2048]u8 = undefined;
const compressed = try deflater.compress(message, &compressed_buffer);

var writer = tachyon.MessageWriter.init(&ws, .text);
try writer.write_with_options(compressed_buffer[0..compressed.len], true, .{ .rsv1 = true });
try writer.flush();
```

For the receive side, the corresponding sketch is:

```zig
// Sketch: not a complete program.
var plain: [max_message_size]u8 = undefined;
const decompressed = try inflater.decompress(compressed_payload, &plain);
if (kind == .text) try tachyon.validate_utf8(decompressed);
```

`allow_rsv1` enables the bit on the connection. zslay still enforces the RFC 7692
position rules: RSV1 belongs on the first data frame of a message, not on a
continuation and never on a control frame.

## Failure policy

| Error | Retryable? | Meaning |
| --- | --- | --- |
| `error.OutputTooShort` | Yes | Output buffer is smaller than `max_compressed_len`; the compressor was not touched. |
| `error.AliasedBuffer` | Yes, after fixing overlap | Input, output, handle, or storage regions overlap. |
| `error.UnsupportedWindowBits` | No | `window_bits` is outside 8 through 15. |
| `error.MessageTooLarge` | No | Decompressed output exceeded the caller buffer after input was consumed. |
| `error.InvalidCompressedData` | No | Malformed stream, BFINAL block, or non-clean boundary after input was consumed. |
| `error.CompressionFailed` | No | Compressor or decompressor failure after state was consumed. |
| `error.SizeOverflow` | No | Size arithmetic overflowed `usize`. |

After `MessageTooLarge`, `InvalidCompressedData`, or `CompressionFailed` with
consumed input, the caller must close the connection or renegotiate
`no_context_takeover`. `reset` discards history but cannot restore a
context-dependent peer session. If you map codec failures to close codes, map
`MessageTooLarge` to 1009 and malformed data to 1002, following the same policy
as the Autobahn fixture.

## Storage and aliasing

- `DeflaterStorage` and `InflaterStorage` must be initialized at their final
  address and must outlive the handle. Do not copy them after init.
- Input and output passed to `compress` or `decompress` must not overlap each
  other, the codec handle, or any byte of the codec storage.
- An aliasing call returns `error.AliasedBuffer` before any state changes,
  unless a fatal failure is already latched.
- A latched failure takes precedence over the alias check.
- Compression buffers are caller-owned; the codec never allocates.

## Tests and vectors

`tests/deflate-test/` covers roundtrips, context takeover, sender windows 8
through 15 with the stored fallback, output bounds, malformed input, aliasing,
adapter boundaries, and RFC 7692 vectors. The Autobahn fixture enables
compression cases 12-13 through negotiated permessage-deflate composition.

The roundtrip test is a useful reference. This is an excerpt from
`tests/deflate-test/compression_test.zig` lines 19-65; the test assertions and
support imports are part of the file:

```zig
test "Compression: compressed fragmented text roundtrips and validates after inflate" {
    const text = "The quick brown fox jumps over the lazy dog.";

    var deflater_storage: DeflaterStorage = undefined;
    var deflater = try Deflater.init(&deflater_storage, .{});
    var compressed: [2048]u8 = undefined;
    const compressed_slice = try deflater.compress(text, &compressed);

    var mutable: [2048]u8 = undefined;
    @memcpy(mutable[0..compressed_slice.len], compressed_slice);
    const split_at = compressed_slice.len / 2;

    var state = ReaderState.init();
    const first = try state.accept(Frame.init_rsv1(
        false,
        .text,
        true,
        null,
        mutable[0..split_at],
    ));
    try std.testing.expect(first.rsv1);
    try std.testing.expect(!first.fin);
    try std.testing.expect(state.is_compressed());

    const second = try state.accept(Frame.init_rsv1(
        true,
        .continuation,
        false,
        null,
        mutable[split_at..compressed_slice.len],
    ));
    try std.testing.expect(!second.rsv1);
    try std.testing.expect(second.fin);
    try std.testing.expect(!state.is_compressed());

    var wire: [2048]u8 = undefined;
    @memcpy(wire[0..first.payload.len], first.payload);
    @memcpy(wire[first.payload.len..][0..second.payload.len], second.payload);
    const wire_len = first.payload.len + second.payload.len;

    var inflater_storage: InflaterStorage = undefined;
    var inflater = try Inflater.init(&inflater_storage, .{});
    var plain: [256]u8 = undefined;
    const decompressed = try inflater.decompress(wire[0..wire_len], &plain);
    try tachyon.validate_utf8(decompressed);
    try std.testing.expectEqualStrings(text, decompressed);
}
```

## Next

Continue to [Backpressure](Backpressure) for bounded write flow control.

Related: [Messages and Streaming](Messages-and-Streaming),
[Handshake and Upgrade](Handshake-and-Upgrade),
[Testing and Autobahn](Testing-and-Autobahn), [Backpressure](Backpressure).

## Repository references

- [src/deflate.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/deflate.zig)
- [src/stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/stream.zig)
- [src/handshake.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/handshake.zig)
- [src/upgrade.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/upgrade.zig)
- [tests/deflate-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/deflate-test)
- [tests/autobahn-test/server.zig](https://github.com/farbenbuilds/tachyon/blob/main/tests/autobahn-test/server.zig)
