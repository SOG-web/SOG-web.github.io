---
title: "runtime.streams"
description: "Generated API reference for runtime.streams."
sidebar:
  label: "runtime.streams"
---

# API Reference: `runtime.streams`

Source: `streams.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Hosted standard-stream adapters over the ambient fds 0/1/2.

These are thin wrappers that read and write the process's stdin, stdout, and
stderr without constructing a `Console` capability or opening files. Each
adapter exposes an inherent `read`/`write` and declares the matching
`std.io.io` interface:

- `stdinReader()` → `StdinReader.read(dest)`, `impl io.Reader`
- `stdoutWriter()` → `StdoutWriter.write(data)`, `impl io.Writer`
- `stderrWriter()` → `StderrWriter.write(data)`, `impl io.Writer`
- `readLine(dest)` → one-shot, byte-at-a-time line read

The interface implementations let the adapters be passed where a
`*dyn io.Reader` / `*dyn io.Writer` is expected, so they compose with
`std.io.io.copy`, `std.io.bufio`, and the `Writer.writeAll` default method.

None of them allocate: they call `process.readStdin` / `writeStdout` /
`writeStderr`, which use `unistd.h` directly and retry short writes and
`EINTR`.

## Blocking and cancellation

Reads block the calling thread and are not cancellation-aware: a cancelled
task blocked in `read` or `readLine` cannot observe cancellation until the
read returns. `readLine` reads one byte at a time, so it is for interactive
use; for bulk input call `process.readStdin(dest)` with a large buffer.
Writes are binary-safe and report failure (`error.Failed` / `false`) on a
hard error, including a broken pipe.

## Complete example

```ara
const streams = @import("runtime.streams");

fn main() u8 {
var out = streams.stdoutWriter();
_ = out.write("stdout line\n") catch return 1;
var err = streams.stderrWriter();
_ = err.write("stderr line\n") catch return 2;
var line: [64]u8 = [0];
const n = streams.readLine(line[..]) orelse return 0;
_ = out.write(line[0..n]) catch return 3;
return 0;
}
```

With the input `hello\n`, writes `stdout line` to stdout, `stderr line` to
stderr, then `hello` to stdout, and exits with status `0`. At
end-of-stream (no input) the `readLine` returns `null` and the program
exits `0` after the two writes.

---

## Structs

### `const StdinReader = struct`

Byte reader over stdin (fd 0).

A zero-sized adapter that implements `io.Reader`; obtain one from
`stdinReader` and either call `read` directly or pass the value where a
`*dyn io.Reader` is expected. `read` is the sole declaration, so there is
one method serving both the concrete receiver and the interface witness.


### `const StdoutWriter = struct`

Byte writer over stdout (fd 1).

A zero-sized adapter that implements `io.Writer`; obtain one from
`stdoutWriter` and either call `write` directly or pass the value where a
`*dyn io.Writer` is expected (which also exposes the default `writeAll`).
`write` is the sole declaration, so there is one method serving both the
concrete receiver and the interface witness.


### `const StderrWriter = struct`

Byte writer over stderr (fd 2).

A zero-sized adapter that implements `io.Writer`; obtain one from
`stderrWriter` and either call `write` directly or pass the value where a
`*dyn io.Writer` is expected (which also exposes the default `writeAll`).
`write` is the sole declaration, so there is one method serving both the
concrete receiver and the interface witness.


## Functions

### `fn stdinReader(``)`

Create a `StdinReader`.

Takes no parameters, allocates nothing, and returns the zero-sized adapter
by value; it is safe to create as many as needed. The value satisfies
`*dyn io.Reader`, so it can be handed to `std.io.io.copy` or wrapped in a
`std.io.bufio.BufReader`;
`read` remains directly callable as well.


### `fn stdoutWriter(``)`

Create a `StdoutWriter`.

Takes no parameters, allocates nothing, and returns the zero-sized adapter
by value. The value satisfies `*dyn io.Writer` and therefore gains the
default `writeAll`; `write` remains directly callable as well.


### `fn stderrWriter(``)`

Create a `StderrWriter`.

Takes no parameters, allocates nothing, and returns the zero-sized adapter
by value. The value satisfies `*dyn io.Writer` and therefore gains the
default `writeAll`; `write` remains directly callable as well.


### `fn readLine(`dest`)`

Read one line from stdin into `dest`, excluding the newline.

`dest` is a mutable borrowed `[]u8` written in place; no allocation.
Strips a preceding `\r` (accepts CRLF and LF). Returns `Some(bytes)` where
`dest[0..bytes]` is the line, or `null` at end-of-stream with no bytes read
(a final unterminated line still returns its bytes). If the line is longer
than `dest`, returns `dest.len` with the rest left unread, so callers that
need whole lines should size `dest` generously and check the returned value.
Reads one byte at a time via `process.readStdin`, so prefer
`process.readStdin` with a large buffer for bulk input. Blocking; not
cancellation-aware.


