---
title: Streams
description: Read and write the standard streams through the Reader and Writer interfaces, and read one line at a time.
sidebar:
  label: Streams
  icon: terminal
  order: 4
---

`runtime.streams` wraps stdin, stdout, and stderr in small adapters that fit the `std.io` `Reader` and `Writer` interfaces, plus a `readLine` helper.

<Status id="runtime.hosted" />

Reach for it when code expects a `Reader` or `Writer` (for example `io.copy`), or when you need to read input line by line. For a plain message, `process.print` is shorter.

```ara
const streams = @import("runtime.streams");
```

## Words you need

- The three *standard streams* are numbered byte channels every process starts with: stdin (0) carries input, stdout (1) carries results, stderr (2) carries diagnostics.
- A *reader* produces bytes into a buffer you provide; a *writer* consumes bytes. Both are interfaces, so a function that takes `*dyn Writer` works with a terminal, a file, or a test buffer.

## A first example

```ara
const streams = @import("runtime.streams");

pub fn main() u8 {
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

With the input `hello` and a newline: writes `stdout line` to stdout, `stderr line` to stderr, then `hello` to stdout, and exits `0`. With empty input, `readLine` returns `null` and the program exits `0` after the two writes.

## Key types and functions

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `stdinReader()` → `StdinReader` | implements `io.Reader`; `read(dest)` returns the byte count | `0` means end of input **or** a hard error | no |
| `stdoutWriter()` → `StdoutWriter` | implements `io.Writer`; `write(data)` writes all of `data` | `error.Failed` | no |
| `stderrWriter()` → `StderrWriter` | same, for stderr | `error.Failed` | no |
| `readLine(dest)` | one line without its `\n` or `\r`; `null` only at end of input with no bytes read | no | no |

All three adapters declare the matching interface, so you can pass them as `*dyn Reader` or `*dyn Writer`, use `io.copy`, and call the default `Writer.writeAll`. Empty writes return `0` without touching the operating system. Writes retry short writes and interrupted calls, so `write` accepts the whole slice or fails.

An overlong line fills `dest` and returns `dest.len`; the rest stays unread for the next call.

## Common patterns

- Echo input: loop on `readLine` into a buffer until it returns `null`.
- Write a result to stdout and an error to stderr so redirection (`> out.txt`) keeps them separate.
- Pass `&out` as a `*dyn Writer` into a function that formats output, so a test can pass a buffer.

## Pitfalls

- `read` returning `0` does not say whether input ended or failed. If the difference matters, do not rely on it.
- Reads block the calling thread and are not cancellation-aware. A cancelled task stuck in `read` or `readLine` sees the cancel only after the read returns.
- `readLine` reads one byte per call to the operating system. Use `process.readStdin(dest)` with a large buffer for bulk input.
- A broken pipe on write is reported as `error.Failed`.

## Full API

[runtime.streams](/docs/api/generated/runtime/streams).

Related: [Process & App](/docs/api/runtime/process), [std.io](/docs/api/std/io).
