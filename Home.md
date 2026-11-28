# tachyon

## What tachyon is

tachyon is an RFC 6455 WebSocket library for Zig 0.17.1. It provides a
zero-allocation, I/O-agnostic frame and connection core over the
[zslay](https://github.com/farbenbuilds/zslay) framing engine, with caller-owned
buffers and typed protocol errors. The connection layer handles role policy,
masking, automatic pong and close replies, message limits, split read and write
halves, and the native `std.Io.net.Stream` adapter. Optional layers compose at
the edge: chunked messages, permessage-deflate, bounded backpressure, and
pub/sub fanout. Compression is never applied by the connection or stream layers
on their own. The default no-extension path is strict: RSV1 is rejected until
negotiated, and `Options.allow_rsv1` is opt-in.

The public exports in
[src/root.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/root.zig)
and the linked source files are authoritative. This wiki is a developer guide,
not generated API reference.

## Requirements

- Zig 0.17.1.
- A full repository checkout for examples and tests. The published package is
  runtime-only and excludes `tests/`, `examples/`, and `benches/`.
- The Nix development shell is optional: `nix develop` provides the pinned Zig
  toolchain; `direnv allow` can enter it automatically.

## Start here

Follow this order for a first integration:

1. [Getting Started](Getting-Started): fetch the package, wire the module, and
   write a first frame.
2. [Core API](Core-API): frame construction, connection options, reads, writes,
   flush, and close behavior.
3. [Buffers and Lifetimes](Buffers-and-Lifetimes): caller-owned storage,
   minimum sizes, alias rules, and borrow windows.
4. [Server Guide](Server-Guide) or [Client Guide](Client-Guide): a complete
   endpoint path from socket to close frame.
5. [Messages and Streaming](Messages-and-Streaming): raw frames,
   `FragmentCollector`, and chunked `MessageReader`/`MessageWriter`.
6. [Split and Native Transport](Split-and-Native-Transport): split halves,
   automatic-reply sinks, and `std.Io.net.Stream`.
7. [Handshake and Upgrade](Handshake-and-Upgrade): request validation, the 101
   response, and extension negotiation.
8. [Compression](Compression): RFC 7692 payload codec and RSV1 composition.
9. [Backpressure](Backpressure): opt-in watermarks over the transmit ring.
10. [PubSub](PubSub): bounded topic fanout for application messages.
11. [Testing and Autobahn](Testing-and-Autobahn): local checks and the configured
    integration case set.
12. [Troubleshooting](Troubleshooting): map typed errors and symptoms to fixes.

## Features at a glance

- Pure `Frame` facade with caller-buffer writes and `std.Io.Writer` vectored
  writes.
- Role-aware connection over zslay: automatic pong and close replies, masking,
  exclusive message limits, closed gating, and failure latches.
- Optional bounded backpressure with explicit byte and frame watermarks.
- Assembled fragment collection, chunked messages, split halves, and a native
  stream adapter.
- Incremental zero-allocation UTF-8 validation across frames and split code
  points.
- RFC 7692 permessage-deflate payload codec plus handshake offer, selection, and
  verification with negotiated RSV1.
- RFC 6455 client handshake and server upgrade call order with accept-token
  verification.
- Bounded zero-allocation pub/sub topic hub.

## All pages

| Page | What it covers |
| --- | --- |
| [Home](Home) | Scope, requirements, learning path, and page map. |
| [Getting Started](Getting-Started) | Fetch and pin, module wiring, first frame, and examples. |
| [Core API](Core-API) | Frame facade, connection types and options, reads, writes, and errors. |
| [Buffers and Lifetimes](Buffers-and-Lifetimes) | Storage fields, minimum sizes, alias matrix, and borrow windows. |
| [Server Guide](Server-Guide) | Accept, upgrade, bind before 101, echo loop, and shutdown. |
| [Client Guide](Client-Guide) | Connect, handshake, mask keys, bind, send, receive, and close. |
| [Messages and Streaming](Messages-and-Streaming) | Raw frames, assembled messages, chunked I/O, UTF-8, and RSV1. |
| [Split and Native Transport](Split-and-Native-Transport) | Split halves, reply sinks, and the native stream adapter. |
| [Handshake and Upgrade](Handshake-and-Upgrade) | Client handshake, strict server validation, upgrade order, and extensions. |
| [Compression](Compression) | Deflater, inflater, output bounds, failure policy, and edge composition. |
| [Backpressure](Backpressure) | Watermarks, admission, control reserve, retries, and inspection. |
| [PubSub](PubSub) | Storage sizing, subscribe, publish, fanout results, and lifetimes. |
| [Testing and Autobahn](Testing-and-Autobahn) | Test tree, commands, conventions, and the Autobahn case set. |
| [Troubleshooting](Troubleshooting) | Error taxonomy, diagnostics, reset safety, and escalation. |
| [_Sidebar](_Sidebar) | Persistent wiki navigation. |
| [_Footer](_Footer) | Repository, issue, and security links shown on every page. |

## Scope and non-goals

This guide covers library usage and does not include benchmark results. It
makes no project-version, release, or compliance claims; Zig 0.17.1 is a tool
requirement, not a library version claim.

Compression is edge-composed. The connection and stream layers carry negotiated
RSV1 and expose compressed-message state, but the caller inflates, validates,
deflates, and writes compressed frames explicitly.

The Autobahn gate covers the configured case set `1-7, 9-10, and 12-13`. Groups
8 and 11 have no cases in the pinned suite, and the action's default list omits
them. A green run is evidence only for that case set, not a compliance claim.

## Next

Continue to [Getting Started](Getting-Started) to fetch the package, wire the
module, and write a first frame.

## Repository references

- [README.md](https://github.com/farbenbuilds/tachyon/blob/main/README.md)
- [CODEBASE.md](https://github.com/farbenbuilds/tachyon/blob/main/CODEBASE.md)
- [CONTRIBUTE.md](https://github.com/farbenbuilds/tachyon/blob/main/CONTRIBUTE.md)
- [src/root.zig](https://github.com/farbenbuilds/tachyon/blob/main/src/root.zig)
- [examples/README.md](https://github.com/farbenbuilds/tachyon/blob/main/examples/README.md)
- [tests/README.md](https://github.com/farbenbuilds/tachyon/blob/main/tests/README.md)
