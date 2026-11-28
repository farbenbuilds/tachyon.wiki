[Home](Home) > Testing and Autobahn

# Testing and Autobahn

Run the local Debug and ReleaseSafe suites, extend category coverage, and
interpret the Autobahn fixture for exactly the case set it covers.

## Test layout

| Path | Coverage |
| --- | --- |
| `tests/main.zig` | Aggregates every category file for the Debug and ReleaseSafe steps. |
| `tests/support.zig` | Shared fixtures and test-only readers and writers. |
| `tests/*-test/` | Category folders such as frame, connection, stream, split, deflate, and pubsub. |
| `tests/autobahn-test/server.zig` | Repository-only Autobahn echo fixture; not part of the aggregate test. |

Library sources contain no test blocks. New coverage belongs under
`tests/<area>-test/`, not in `src/`.

## Local commands

```sh
zig build test
zig build test --summary all
zig build check
zig fmt --check .
zig build autobahn-server -Doptimize=ReleaseSafe
```

`zig build test` builds and runs the aggregate twice, once with Debug safety and
once with ReleaseSafe, so overflow and bounds behavior is exercised in both
modes. `zig build check` type-checks the library and both test artifacts without
running them. `zig fmt --check .` is the formatting gate.

`zig build autobahn-server` only builds and installs the fixture as
`zig-out/bin/tachyon-autobahn`. It does not run the Autobahn suite. Examples and
tests require a full repository checkout because the published package excludes
those directories.

## Test conventions

- Name tests `<Area>: <behavior>`, for example
  `Frame: encodes a masked extended-length header`.
- Keep one behavior per test block.
- Assert typed errors on failure paths.
- Cover boundary lengths where the changed code interprets lengths: 0, 1, 125,
  126, 127, 65535, 65536, and the configured maximum.
- Cover malformed input: reserved bits, fragmented control frames, one-byte close
  payloads, invalid close codes, invalid UTF-8 reasons, and truncated headers.
- Keep payloads caller-owned. Do not move an allocator into the frame core.
- Reuse `tests/support.zig` for fixtures shared by more than one category.
- Run Debug and ReleaseSafe before review.

The native-stream category opens a loopback TCP pair through the caller's
`std.Io.Threaded` instance. The tests exercise the real `std.Io.net.Stream.reader`
and `writer` paths without spawning a test task.

## Adding coverage

1. Choose the matching `tests/<area>-test/` folder, or add a category folder
   when the protocol area has none.
2. Add a focused test to an existing `<concern>_test.zig` file or create a new
   file for a distinct concern.
3. Import the new file from `tests/main.zig`.
4. Reuse `tests/support.zig` for shared fixtures.
5. Update `tests/README.md` with the new file or category.
6. Run `zig build test` and `zig fmt --check .`.

## Autobahn fixture

`tests/autobahn-test/server.zig` is a repository-only executable. It is not
imported by `tests/main.zig`; the Autobahn suite is the integration test.

The fixture:

- binds `127.0.0.1:9001`;
- accepts one connection at a time;
- performs strict `upgrade.incoming` validation and writes a 101 with
  `handshake.write_response` or `handshake.write_response_with_extensions`;
- uses the native `std.Io.net.Stream` transport;
- echoes assembled text and binary messages as one FIN frame;
- relies on the connection layer for automatic pong and close handling;
- maps peer failures to close codes 1002 and 1007, and oversized messages to
  1009;
- inflates negotiated permessage-deflate messages before text validation and
  echoes them with RSV1;
- keeps uncompressed clients on the strict path.

The fixture encodes or parses no frame header and applies no mask. Framing,
masking, UTF-8 validation, close policy, and queue admission stay in tachyon and
zslay.

## Covered case set

The configured gate covers:

```text
1-7, 9-10, and 12-13
```

Groups 8 and 11 have no cases in the pinned testsuite, and the action's default
list omits them. The gate therefore covers every case the suite ships.

Compression cases 12-13 are enabled through the fixture's negotiated
permessage-deflate composition. Uncompressed cases still exercise the strict
no-extension path.

## Interpreting results

A green Autobahn run is evidence only for the configured case set. It is not a
compliance claim for Autobahn or for compression.

- A failure in a covered case is a real regression or a fixture bug; investigate
  before changing the case list.
- A skipped group is not a pass. Groups 8 and 11 are absent from the pinned
  suite, not silently successful.
- Compression behavior is covered for the negotiated fixture on cases 12-13,
  not for every possible peer composition.

The workflow is defined in
[.github/workflows/autobahn.yml](https://github.com/farbenbuilds/tachyon/blob/main/.github/workflows/autobahn.yml).
The local test workflow is
[.github/workflows/test.yml](https://github.com/farbenbuilds/tachyon/blob/main/.github/workflows/test.yml).

## Future integration work

Fuzzing and a full loopback echo suite are not implemented. Do not claim fuzz
coverage, a complete loopback matrix, or runtime coverage beyond what the
repository actually runs.

## Next

Continue to [Troubleshooting](Troubleshooting) to map errors and symptoms to
fixes.

Related: [Compression](Compression), [Backpressure](Backpressure),
[PubSub](PubSub), [Troubleshooting](Troubleshooting).

## Repository references

- [tests/README.md](https://github.com/farbenbuilds/tachyon/blob/main/tests/README.md)
- [tests/main.zig](https://github.com/farbenbuilds/tachyon/blob/main/tests/main.zig)
- [tests/support.zig](https://github.com/farbenbuilds/tachyon/blob/main/tests/support.zig)
- [tests/autobahn-test/server.zig](https://github.com/farbenbuilds/tachyon/blob/main/tests/autobahn-test/server.zig)
- [.github/workflows/test.yml](https://github.com/farbenbuilds/tachyon/blob/main/.github/workflows/test.yml)
- [.github/workflows/autobahn.yml](https://github.com/farbenbuilds/tachyon/blob/main/.github/workflows/autobahn.yml)
