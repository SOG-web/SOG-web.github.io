---
title: "std.io"
description: "Generated API reference for std.io."
sidebar:
  label: "std.io"
---

# API Reference: `std.io`

Source: `io.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Byte streams and the console capability.

`Reader` and `Writer` are the stream interfaces (`read` returns 0 at EOF;
`writeAll` is a default method). `Console` prints to stdout/stderr and hands
back raw stream handles. `copy` moves bytes between two stream objects
through a caller scratch buffer. `FileStream`/`TcpStreamIo`/`UnixStreamIo`
adapt existing file and socket types to the stream interfaces without
colliding with their inherent `read`/`write`.

Nothing here owns storage; the adapters borrow the underlying file/socket,
which must outlive them.

---

## Structs

### `const ConsoleWriter = struct`

Adapter so a `Console` can be used as a `*dyn Writer`, which is what lets
the comptime template engine stream a formatted message straight to a
console instead of staging it through a fixed output buffer.

OLA-1720. The adapter goes through the console's own `print` / `eprint`
methods — the ones RFC 0019 / OLA-1446 already ceiling at `@effects(io)` — so
a formatted write carries the same `io` row a plain `console.print` does
rather than a wider one. `to_stderr` selects the destination. (A raw-handle
variant would need `Console.write` plus the `stdout()` / `stderr()`
accessors, and those accessors carry no declared row, so the method path is
the one that keeps the effect ceiling tight.)


**Fields:**

- `console`
- `to_stderr`

### `const FileStream = struct`

Adapter so `fs.File` can be used as `*dyn Reader` / `*dyn Writer`
without colliding with File's inherent `read`/`write`.


**Fields:**

- `file`

### `const TcpStreamIo = struct`

Adapter for `net.TcpStream` as `*dyn Reader` / `*dyn Writer`.


**Fields:**

- `stream`

### `const UnixStreamIo = struct`

Adapter for `net.UnixStream` as `*dyn Reader` / `*dyn Writer`.


**Fields:**

- `stream`

### `const OsConsole = struct`

Default `Console` implementation: writes through the runtime's standard
streams. Zero-sized and stateless, so it is safe to construct inline
(`OsConsole {}`) and share across threads.


## Traits & Interfaces

### `const Console = interface`

### `const Reader = interface`

### `const Writer = interface`

## Functions

### `fn consoleOutWriter(`console`)`

### `fn consoleErrWriter(`console`)`

### `fn copy(`reader, writer, scratch`)`

Copy `reader` into `writer` using `scratch` as a bounce buffer.


### `fn fileStream(`file`)`

### `fn tcpStreamIo(`stream`)`

### `fn unixStreamIo(`stream`)`

## Submodules

- [`std.io.bufio`](/docs/api/generated/std/io/bufio)
- [`std.io.printf`](/docs/api/generated/std/io/printf)
- [`std.io.stdio_raw`](/docs/api/generated/std/io/stdio_raw)

