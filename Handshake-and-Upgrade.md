[Home](Home) > Handshake and Upgrade

# Handshake and Upgrade

The handshake layer owns HTTP request construction, strict server validation,
accept-token verification, and the `101 Switching Protocols` response. The
upgrade layer owns the server call order: validate, construct storage, then
write and flush the response.

## Shared primitives

| Name | Meaning |
| --- | --- |
| `tachyon.handshake.accept_guid` | RFC 6455 accept GUID, owned by `src/upgrade.zig`. |
| `tachyon.handshake.key_len` | Decoded client key length, 16 bytes. |
| `tachyon.handshake.encoded_key_len` | Canonical base64 key length, 24 bytes. |
| `tachyon.handshake.accept_token_len` | Base64 accept-token length, 28 bytes. |
| `tachyon.handshake.max_header_count` | Maximum header fields in one head, 128. |
| `tachyon.handshake.compute_accept_token` | SHA-1 plus base64 acceptor over the trimmed key and GUID. |
| `tachyon.handshake.has_token` | Case-insensitive comma-list token match. |

`read_head(reader, storage)` reads one HTTP head, including the final empty line.
It requires storage of at least four bytes, a non-empty reader buffer, and no
overlap with that buffer. Reading stops after the head, so bytes that follow
stay buffered in the reader for the WebSocket frame path.

Request and response values borrow the caller's head storage. They stay valid
until that storage is reused or the next read on it.

## Client handshake

Signature summary from `src/handshake.zig`; not a standalone program:

```zig
pub fn client(
    io: std.Io,
    reader: *std.Io.Reader,
    writer: *std.Io.Writer,
    options: ClientOptions,
    head_storage: []u8,
    status_out: *u16,
) Error!Response;

pub fn client_with_key(
    reader: *std.Io.Reader,
    writer: *std.Io.Writer,
    options: ClientOptions,
    head_storage: []u8,
    status_out: *u16,
) Error!Response;
```

`client` generates a fresh key through the caller's secure `std.Io` random
source unless `options.key` is already set. It writes the request, flushes the
writer, reads the response, and verifies the accept token. `client_with_key`
requires `options.key` and performs the same sequence without ambient
randomness.

This excerpt is from `examples/echo_client.zig` lines 61-69:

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

The response view exposes `status`, `accept`, `head`, and parsed `extensions`.
`status_out` receives the parsed status even for a non-101 rejection. A
malformed status line returns `error.InvalidHttpRequest` without writing a
status.

The root module aliases the handshake types as `HandshakeClientOptions`,
`HandshakeRequest`, and `HandshakeResponse`.

`ClientOptions` fields are `host`, `target`, `key`, `origin`, and `extensions`.
`target` defaults to `/` and must be origin-form. `origin` is optional.
Subprotocol offers are not part of the options.

## Deterministic keys

| Function | Behavior |
| --- | --- |
| `generate_key(io, out_buffer)` | Draws 16 secure random bytes and returns canonical base64. |
| `encode_key(key, out_buffer)` | Encodes caller key bytes into caller storage. |
| `valid_client_key(client_key)` | Checks canonical base64 for exactly 16 decoded bytes, ignoring optional whitespace. |

A fixed key is a test seam. Use `client_with_key` or `write_request` with an
explicit canonical key only when determinism is the goal. Production callers
should let `client` use `std.Io.randomSecure`.

## Server request validation

Signature summary from `src/handshake.zig`; not a standalone program:

```zig
pub fn is_request(head: []const u8) bool;
pub fn validate_request(head: []const u8) Error!Request;
pub fn read_request(reader: *std.Io.Reader, storage: []u8) Error!Request;
```

`is_request` is a probe, not an upgrade gate. It checks only the `Connection`
and `Upgrade` token lists and rejects `Connection: close`. It does not validate
the key, version, method, or target.

`validate_request` is the strict server gate:

- `GET` over HTTP/1.1.
- Exactly one valid `Host`.
- No body framing header.
- `Connection` contains `Upgrade` and not `close`.
- `Upgrade` contains `websocket`.
- Exactly one canonical base64 `Sec-WebSocket-Key`.
- Exactly one `Sec-WebSocket-Version` equal to `13`.
- An origin-form request target.

A missing key returns `error.MissingSecWebSocketKey`. A missing, duplicate, or
non-13 version returns `error.InvalidSecWebsocketVersion`. A bad token list
returns `error.InvalidConnectionHeader` or `error.InvalidUpgradeHeader`. Other
malformed input returns `error.InvalidHttpRequest`.

`read_request` is `read_head` plus `validate_request`. It returns a `Request`
whose `key` and `head` borrow the head storage, along with parsed
permessage-deflate offers.

The strict upgrade does not inspect `Origin`. Apply origin policy separately if
your application needs it.

## Writing the 101

Signature summary from `src/handshake.zig`; not a standalone program:

```zig
pub fn write_response(writer: *std.Io.Writer, client_key: []const u8) Error!void;
pub fn write_response_with_extensions(
    writer: *std.Io.Writer,
    client_key: []const u8,
    extensions: Extensions,
) Error!void;
```

Both functions write the status line and headers and return without flushing.
The caller sends the response before reading the upgraded transport. Both
re-validate the client key before computing the accept token, so a non-canonical
key cannot be paired with a response token.

`write_response_with_extensions` writes one canonical
`Sec-WebSocket-Extensions` line when `extensions` is non-empty. Pass a selected
response, not a client offer.

## Upgrade orchestration

Signature summary from `src/upgrade.zig`; not a standalone program:

```zig
pub fn incoming(reader: *std.Io.Reader, head_storage: []u8) Error!IncomingUpgrade;

pub fn upgrade(
    reader: *std.Io.Reader,
    writer: *std.Io.Writer,
    head_storage: []u8,
    storage: split.Storage,
    config: split.Config,
) Error!Upgrade;
```

`incoming` reads and validates the request without writing anything. It returns
an `IncomingUpgrade` with the borrowed request view.

`IncomingUpgrade.upgrade(reader, writer, storage, config)` then:

1. copies `config` and forces `role = .server`;
2. constructs the split pair with `split.after_handshake_split`, which validates
   caller storage without I/O;
3. writes the 101 with `handshake.write_response`;
4. flushes the writer;
5. returns the `Upgrade` with the request view and split pair.

Because construction precedes the response, an invalid write buffer, close
buffer, transmit queue, or overlapping region fails before any response byte is
written. Bytes after the request head stay buffered for the frame path.

The one-shot `upgrade.upgrade(reader, writer, head_storage, storage, config)`
performs `incoming` followed by the same sequence.

The `upgrade_with_extensions` variants take the selected server response,
enable `allow_rsv1` when permessage-deflate was selected, and write the extension
line in the 101. See [Compression](Compression).

## Async upgrade

Signature summary from `src/upgrade.zig`; not a standalone program:

```zig
pub fn upgrade_async(
    io: std.Io,
    reader: *std.Io.Reader,
    writer: *std.Io.Writer,
    head_storage: []u8,
    storage: split.Storage,
    config: split.Config,
) UpgradeFut;
```

`UpgradeFut` is `std.Io.Future(Error!Upgrade)`. The future and the resolved
`Upgrade` borrow every pointer and buffer passed in: the reader, writer, head
storage, split storage, and request view. Await or cancel the future before
releasing any of them.

On success, awaiting resolves only after the 101 has been flushed. Validation
and storage failures happen before any response byte is written. The future is
not started on a separate thread by tachyon; concurrency belongs to the
caller-provided `std.Io`.

The async function wraps the strict upgrade. Use the synchronous
`upgrade_with_extensions` when you need an extension response.

## Extension negotiation

| Function | Behavior |
| --- | --- |
| `parse_extensions(value)` | Parses the first permessage-deflate offer; unknown extensions are ignored. |
| `parse_extension_offers(value)` | Retains up to four permessage-deflate offers in request order. |
| `parse_response_extensions(value)` | Parses one server response; unknown or duplicate extensions fail. |
| `select_permessage_deflate(offer, limits)` | Selects supported parameters from one offer, or returns an empty `Extensions`. |
| `select_permessage_deflate_offers(offers, limits)` | Selects the first supported offer in a multi-offer request. |
| `write_extensions(writer, extensions)` | Writes the canonical extension line; does not flush. |
| `verify_with_extensions(head, expected_accept, expected_extensions, status_out)` | Verifies a response against the client offer. |
| `read_response_with_extensions(reader, storage, expected_accept, expected_extensions, status_out)` | Reads and verifies a response with extensions. |

`PerMessageDeflate` carries `server_no_context_takeover`,
`client_no_context_takeover`, `server_max_window_bits`, and
`client_max_window_bits`. A zero window field means the parameter is absent;
non-zero values are 8 through 15. `effective_server_window_bits()` and
`effective_client_window_bits()` return 15 when the field is absent.
`ExtensionOffers` stores up to four parsed offers; `first()` returns the first
and `slice()` returns the populated prefix.

`Extensions` contains an optional `permessage_deflate`. `ExtensionLimits` is the
server-side upper bound used during selection. See
[Compression](Compression) for the codec and composition rules.

Empty expected extensions reject every response extension, preserving the
strict no-extension default. A non-empty offer accepts no response extension
(the server declined) or a permessage-deflate response that is a permitted
subset of the offer.

A response `Sec-WebSocket-Protocol` is rejected. Subprotocol negotiation is not
implemented.

This complete helper selects and writes a server response. It assumes the key
was already validated by `incoming` and that the caller flushes the writer:

```zig
const std = @import("std");
const tachyon = @import("tachyon");

fn writeNegotiated(
    writer: *std.Io.Writer,
    key: []const u8,
    offer_value: []const u8,
) !void {
    const offer = try tachyon.parse_extensions(offer_value);
    const selected = try tachyon.select_permessage_deflate(offer, .{});
    try tachyon.write_response_with_extensions(writer, key, selected);
}
```

## Limits and errors

- Head storage must be at least four bytes and disjoint from the reader buffer.
- One head accepts at most 128 header fields.
- A missing final blank line, a bare LF, or a truncated head fails closed.
- The server writes nothing on request validation failure.
- The client may already have written its request before response verification
  fails.
- `error.InvalidHttpRequest` covers malformed head syntax, response protocol
  headers, duplicate fields where one is required, and subprotocol responses.
- `error.InvalidStatusCode` records the rejected status through `status_out`.
- `error.InvalidSecWebSocketAccept` covers a missing, duplicate, or mismatched
  accept token.
- `error.HTTPError` is a compatibility name retained in the shared error set;
  current handshake and upgrade code return specific HTTP errors instead, and
  the status stays in `status_out`.

## Next

Continue to [Compression](Compression) for the payload codec and negotiated RSV1
composition.

Related: [Client Guide](Client-Guide), [Server Guide](Server-Guide),
[Compression](Compression), [Testing and Autobahn](Testing-and-Autobahn).

## Repository references

- [src/handshake.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/handshake.zig)
- [src/upgrade.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/upgrade.zig)
- [tests/handshake-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/handshake-test)
- [tests/upgrade-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/upgrade-test)
- [examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig)
- [examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig)
- [examples/echo_server_split.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server_split.zig)
