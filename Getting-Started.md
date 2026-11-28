[Home](Home) > Getting Started

# Getting Started

Go from an empty project to a written WebSocket frame, then run the verified
echo examples.

## Requirements

- Zig 0.17.1.
- zslay is pulled by the tachyon package, so you do not add it separately.
- Examples and tests require a full repository checkout. A fetched package does
  not contain them.

The optional Nix shell pins the toolchain:

```sh
nix develop
zig version
```

`zig version` must print `0.17.1`.

## Fetch and pin

Add the package by commit rather than by release tag. Replace `<commit>` with a
full commit hash you have reviewed:

```sh
zig fetch --save=tachyon "https://github.com/farbenbuilds/tachyon/archive/<commit>.tar.gz"
```

The command writes a `tachyon` entry into `build.zig.zon`, including the URL and
content hash. Re-run it when you intentionally update the pin.

## Add the module

In your `build.zig`, add the dependency module to the executable or library that
uses WebSockets. This is an excerpt to place after the target and optimize
options are resolved and after the executable exists (the wiring shown in
`README.md` lines 25-31):

```zig
const tachyon = b.dependency("tachyon", .{
    .target = target,
    .optimize = optimize,
}).module("tachyon");
exe.root_module.addImport("tachyon", tachyon);
```

The dependency exposes one module named `tachyon`. Your source imports it with
this statement:

```zig
const tachyon = @import("tachyon");
```

## Encode a first frame

This complete program builds an unmasked FIN text frame and serializes it into a
caller-owned buffer:

```zig
const std = @import("std");
const tachyon = @import("tachyon");

pub fn main() !void {
    var payload = [_]u8{ 'h', 'i' };
    const frame = tachyon.Frame.text(&payload);
    var wire: [tachyon.MaxHeadSize + payload.len]u8 = undefined;
    const bytes = try frame.write(&wire);
    std.debug.assert(bytes.len == 4);
}
```

`Frame.text` takes `tachyon.Payload`, which is `[]u8`; the payload must stay
mutable. `Frame.write` copies the header and payload into `wire`, so `wire` must
not alias the payload. The safe size is `MaxHeadSize + payload.len`; the actual
minimum is the frame's encoded header length plus the payload length. A buffer
shorter than the encoded frame returns `error.BufferTooShort`.

The frame is unmasked because it was constructed without a masking key. Client
connections add masking automatically when the frame is written through a
client-role `WebSocket`.

## Run the examples

From a full checkout:

```sh
zig build examples
```

The binaries are installed under `zig-out/bin/`. Start one server:

```sh
./zig-out/bin/tachyon-echo-server
```

or the split variant:

```sh
./zig-out/bin/tachyon-echo-server-split
```

Do not run both at once: they both listen on `ws://127.0.0.1:8080/` by default.
Set `PORT` for the server; the example client continues to connect to 8080. In
another terminal, run the client:

```sh
./zig-out/bin/tachyon-echo-client
```

The client connects, performs the handshake, sends one text frame, checks the
echo, and closes with status 1000. The servers preserve fragmentation and echo
raw frames; see [Messages and Streaming](Messages-and-Streaming) when you need
whole-message validation.

## Package contents

The default `zig build` builds the static library only. It does not build the
examples, the Autobahn fixture, or the tests.

A published package contains the build files, the generated Nix dependency
views, the flake files, `src/`, `LICENSE`, and `README.md`. It does not contain
`tests/`, `examples/`, or `benches/`. Link to the repository for those files.

## Where to go next

- [Core API](Core-API) for the frame and connection surface.
- [Buffers and Lifetimes](Buffers-and-Lifetimes) before sizing storage.
- [Server Guide](Server-Guide) for an accept and upgrade loop.
- [Client Guide](Client-Guide) for connect, handshake, and close.

Related: [Core API](Core-API), [Buffers and Lifetimes](Buffers-and-Lifetimes),
[Server Guide](Server-Guide), [Client Guide](Client-Guide).

## Next

Continue to [Core API](Core-API) to learn the frame facade and the unsplit
connection.

## Repository references

- [README.md](https://github.com/farbenbuilds/tachyon/blob/main/README.md)
- [build.zig](https://github.com/farbenbuilds/tachyon/blob/main/build.zig)
- [build.zig.zon](https://github.com/farbenbuilds/tachyon/blob/main/build.zig.zon)
- [examples/README.md](https://github.com/farbenbuilds/tachyon/blob/main/examples/README.md)
- [examples/echo_server.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_server.zig)
- [examples/echo_client.zig](https://github.com/farbenbuilds/tachyon/blob/main/examples/echo_client.zig)
