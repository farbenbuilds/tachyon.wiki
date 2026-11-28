[Home](Home) > Buffers and Lifetimes

# Buffers and Lifetimes

Every protocol buffer is caller-owned. There is no allocator in the frame,
connection, split, stream, handshake, deflate, backpressure, or pub/sub core.
This page lists the storage fields, minimum sizes, alias rules, and borrow
windows that keep those layers zero-allocation.

## Ownership model

The connection, split, native transport, message stream, handshake, and codec
types borrow caller slices. Those slices must outlive the handle that uses them.
The library never allocates, opens a socket, or spawns a task in the protocol
core. Application code owns the allocator, the socket, and the lifetime of every
storage region.

Two consequences follow:

- A returned payload is usually a view into caller storage, not a copy.
- A queued outbound frame may keep borrowing its payload after the call that
  queued it returns.

## Connection storage

`tachyon.ConnectionStorage` is the unsplit connection layout:

Storage layout from `src/connection.zig` (signature summary, not a standalone program):

```zig
pub const Storage = struct {
    frame_buffer: []u8,
    tx_nodes: []zslay.FrameNode,
    write_buffer: []u8,
    close_buffer: []u8,
    mask_scratch: []u8 = &.{},

    pub fn overlaps(self: Storage, bytes: []const u8) bool;
};
```

| Field | Role |
| --- | --- |
| `frame_buffer` | Receives one inbound frame payload. Returned read payloads borrow it until the next read. |
| `tx_nodes` | Bounded zslay transmit queue. One node per queued frame, with one node held in reserve when backpressure is configured. |
| `write_buffer` | Composes copied writes and headers. At least 15 bytes (longer than `zslay.MaxFrameHeaderLen`, which is 14). |
| `close_buffer` | Dedicated storage for a synthesized 1002 close payload. Must be at least two bytes. |
| `mask_scratch` | Optional scratch for vectored masked writes. Empty selects the copied path. |

The echo server example builds the connection view from one per-connection
struct. This is an excerpt from `examples/echo_server.zig` lines 29-48;
surrounding imports and `main` are omitted:

```zig
const Buffers = struct {
    frame_buffer: [max_message_size]u8 = undefined,
    transport_read: [transport_buffer_len]u8 = undefined,
    transport_write: [transport_buffer_len]u8 = undefined,
    connection_write: [connection_write_len]u8 = undefined,
    close_buffer: [125]u8 = undefined,
    head: [head_len]u8 = undefined,
    tx_nodes: [tx_node_count]tachyon.zslay.FrameNode = undefined,
};

fn connectionStorage(buffers: *Buffers) tachyon.ConnectionStorage {
    return .{
        .frame_buffer = &buffers.frame_buffer,
        .tx_nodes = &buffers.tx_nodes,
        .write_buffer = &buffers.connection_write,
        .close_buffer = &buffers.close_buffer,
        .mask_scratch = &.{},
    };
}
```

## Split storage

Split storage separates read regions from write regions:

Split storage layout from `src/split.zig` (signature summary, not a standalone program):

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

| Region | Role |
| --- | --- |
| `read.frame_buffer` | Bounds one inbound payload for the read half. |
| `read.close_buffer` | Holds a synthesized 1002 close payload for the read half. |
| `read.compose_buffer` | Required by the connection constructor, which checks it as a write buffer. The raw read path never writes it. |
| `write.tx_nodes` | Bounded transmit queue for the write half. |
| `write.write_buffer` | Composes copied writes for the write half. |
| `write.close_buffer` | Dedicated close payload storage for the write half. |
| `write.mask_scratch` | Optional vectored-mask scratch for the write half. |

The split example keeps every region in one struct but passes only the
corresponding half. This is an excerpt from `examples/echo_server_split.zig`
lines 28-54:

```zig
const Buffers = struct {
    read_frame_buffer: [max_message_size]u8 = undefined,
    read_close_buffer: [125]u8 = undefined,
    read_compose_buffer: [compose_buffer_len]u8 = undefined,
    tx_nodes: [tx_node_count]tachyon.zslay.FrameNode = undefined,
    write_buffer: [write_buffer_len]u8 = undefined,
    write_close_buffer: [125]u8 = undefined,
    head: [head_len]u8 = undefined,
    transport_read: [transport_buffer_len]u8 = undefined,
    transport_write: [transport_buffer_len]u8 = undefined,
};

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

`after_handshake_split` checks the cross product of read and write regions. A
read reply can borrow `read.frame_buffer` or `read.close_buffer` while the write
half queues and drains it, so cross-half overlap returns `error.InvalidLength`.

## Native transport storage

`tachyon.NativeTransportStorage` holds the two `std.Io` buffers:

| Field | Requirement |
| --- | --- |
| `read_buffer` | Non-empty; feeds the stream reader used for headers and payloads. |
| `write_buffer` | Non-empty; drains frames and automatic replies. |

Both must be disjoint from each other and from every connection or split storage
region. `NativeTransport.init` rejects an empty or overlapping pair with
`error.InvalidLength`. The native wrappers repeat the storage-versus-transport
checks before binding.

The `Transport` value must keep a stable address after a wrapper binds it,
because the wrapper stores pointers to the embedded reader and writer
interfaces. Moving a bound transport invalidates those pointers.

## Alias matrix

These regions must not overlap:

| Region | Must not overlap |
| --- | --- |
| `frame_buffer` | Other connection storage, reader buffer, writer buffer. |
| `tx_nodes` | Every connection storage region and both `std.Io` buffers. |
| `write_buffer` | Every connection storage region and both `std.Io` buffers. |
| `close_buffer` | Every connection storage region and both `std.Io` buffers. |
| `mask_scratch` | Every connection storage region and both `std.Io` buffers. |
| Reader buffer | Writer buffer, all connection or split storage. |
| Writer buffer | Reader buffer, all connection or split storage. |
| Split read regions | Every split write region. |
| Transport read buffer | Transport write buffer, all connection or split storage. |
| Transport write buffer | Transport read buffer, all connection or split storage. |
| Deflate input and output | Each other, the codec handle, and all codec storage bytes. |
| Pub/sub payload and topic name | Hub storage and the hub object itself. |

There is one deliberate exception: `write_frame` may reuse the inbound
`frame_buffer` for a synchronous echo because it drains before returning.
`enqueue_frame` rejects that alias because the payload stays borrowed until
`flush`.

Empty optional regions are ignored by overlap checks. An empty `frame_buffer`
still cannot receive any non-empty payload; a zero-length data frame needs no
payload storage and still succeeds.

## Minimum sizes

| Region | Minimum | Failure when too small |
| --- | --- | --- |
| `frame_buffer` | Largest accepted inbound payload, including a 125-byte control payload. | `error.BufferTooShort` after the header is consumed. |
| `tx_nodes` | One node when automatic close or pong is enabled; two when backpressure is configured. | `error.InvalidLength` at construction. |
| `write_buffer` | At least 15 bytes (strictly more than `zslay.MaxFrameHeaderLen`, which is 14). | `error.InvalidLength` at construction. |
| `close_buffer` | At least 2 bytes; 125 bytes preserves any valid close reason. | `error.InvalidLength` at construction. |
| `mask_scratch` | Optional; any non-zero size enables the scratch path. | Empty falls back to copied writes. |
| `read.frame_buffer` | Largest accepted inbound payload for the split read half. | `error.BufferTooShort`. |
| `read.close_buffer` | At least 2 bytes. | `error.InvalidLength`. |
| `read.compose_buffer` | At least 15 bytes. | `error.InvalidLength`. |
| `write.tx_nodes` | One node for automatic replies; two with backpressure. | `error.InvalidLength`. |
| `write.write_buffer` | At least 15 bytes. | `error.InvalidLength`. |
| `write.close_buffer` | At least 2 bytes. | `error.InvalidLength`. |
| `message_buffer` | At least `max_message_size - 1` for full limit parity. | `error.BufferTooShort` when a collected message exceeds it. |
| Transport read and write buffers | Non-empty and disjoint. | `error.InvalidLength`. |

`FragmentCollector.init` rejects a `max_message_size` above
`zslay.MaxPayloadLen` with `error.InvalidLength`; it does not silently clamp.
The connection constructor does clamp its limit. Both treat the bound as
exclusive: zero rejects every frame.

An empty `tx_nodes` is accepted only when `auto_close` and `auto_pong` are both
disabled and no backpressure policy is configured. A configured policy always
requires at least two nodes.

## Borrow windows

| Borrow | Valid until |
| --- | --- |
| `read_frame` payload | The next read on that connection. |
| `read_event` reply frame | The next read. |
| `FragmentCollector` completed message | The next `read_frame` or `reset`. |
| `MessageReader` chunk, control, or close | The next `MessageReader.next` call. |
| `write_frame` payload | The call returns; after a partial drain failure, until `reset_tx` or transport discard. |
| `enqueue_frame` or `MessageWriter` chunk | `flush` advances it; after a failure, until `reset_tx` or transport discard. |
| `Frame.close` storage | As long as the returned close frame is used. |
| Handshake request or response view | The next read that reuses the head storage. |
| Pub/sub payload | Every matched subscriber flushes or the connection is discarded. |
| Pub/sub topic name from `topic_info` | The topic is removed. |
| Deflate storage | The codec handle and all calls that use it. |

Do not assume a returned `[]const u8` is stable across calls. Copy only when the
value must outlive its borrow window.

## Reset and reuse

| Operation | Effect | Safe when |
| --- | --- | --- |
| `WebSocket.reset()` | Clears read latch and zslay receive state. Keeps `closed`, TX queue, write latch. | Next wire byte starts a frame, or the transport is discarded. |
| `WebSocket.reset_tx()` | Clears TX queue, write latch, `closed`, and flow policy. | The transport is discarded, or a test never shipped the partial bytes. |
| `MessageReader.reset()` | Clears the stream latch, message state, and calls `ws.reset()`. Keeps a terminal close. | Wire boundary or transport discard. |
| `FragmentCollector.reset()` | Clears receive state, accumulator, and failure latch. | Wire boundary or transport discard. |
| `Split.reset()` | Resets the read half. | Wire boundary or transport discard. |
| `Split.reset_tx()` | Resets the write half. | Transport discard. |
| `MessageWriter` | No reset. A finished message needs a new writer. | Not applicable. |

A failed mid-frame read has already advanced the reader. Resetting protocol state
does not rewind those bytes. If the transport is not discarded, the next read
starts from an unknown offset.

## Next

Continue to [Server Guide](Server-Guide) for a complete accept, upgrade, and
echo loop.

Related: [Core API](Core-API), [Split and Native Transport](Split-and-Native-Transport),
[Server Guide](Server-Guide), [Client Guide](Client-Guide).

## Repository references

- [src/connection.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/connection.zig)
- [src/split.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/split.zig)
- [src/native_stream.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/native_stream.zig)
- [examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig)
- [examples/echo_server_split.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server_split.zig)
- [examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig)
- [tests/native-stream-test/](https://github.com/farbenbuilds/tachyon/tree/main/tests/native-stream-test)
