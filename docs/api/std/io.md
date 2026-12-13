---
title: I/O
description: std.io — Reader and Writer interfaces for byte streams, buffered and in-memory adapters, the Console capability, and compile-time-checked formatted printing.
sidebar:
  label: I/O
  icon: arrow-left-right
  order: 5
---

`std.io` describes a *stream*: a source you read bytes from, or a sink you write
bytes to, with no concern for whether the bytes live in memory, in a file, or on a
socket.

## When to reach for it

Use it when code should work with any byte source or sink: a parser that reads from
"a reader", a logger that writes to "a writer". Then the same code runs over a file
in production and over a string in a test.

| You need | Use instead |
| --- | --- |
| To open, create, or delete a file | [`std.fs`](/docs/api/std/fs); `io.fileStream` then wraps the open file |
| A network connection | [`std.net`](/docs/api/std/net); `io.tcpStreamIo` wraps a socket |
| To print a value quickly | [`std.console`](/docs/api/std/console) |
| Leveled log lines | [`std.log`](/docs/api/std/log) |

The module has three leaves: `io` (the interfaces and adapters), `bufio` (in-memory
and buffered readers and writers), and `printf` (formatted printing).

## Import

```ara
const io = @import("std.io");
const bufio = @import("std.io.bufio");
const printf = @import("std.io.printf");
```

## A first example

This program copies one in-memory stream into another through a four-byte scratch
buffer. It exits with `0`.

```ara
const io = @import("std.io");
const bufio = @import("std.io.bufio");
const str = @import("std.text.str");

fn main() u8 {
    const source: []const u8 = "ping-pong";
    var reader = bufio.sliceReader(source);
    var output: [16]u8 = [0];
    var writer = bufio.sliceWriter(output[0..]);
    var scratch: [4]u8 = [0];

    const total = io.copy(&reader, &writer, scratch[0..]) catch return 1;
    if (total != source.len) return 2;
    if (!str.eql(writer.written(), source)) return 3;
    return 0;
}
```

`io.copy` repeatedly reads up to four bytes into `scratch` and writes them out. You
choose the scratch size: no hidden allocation happens. `&reader` and `&writer` are
passed as `*dyn io.Reader` and `*dyn io.Writer`: *dynamic* interface values that
let one function accept any type that implements the interface.

## Key types and functions

### `std.io.io`

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `Reader.read(dest)` | Fill `dest` with bytes and return the count; `0` is end of stream | `StreamError` | no |
| `Writer.write(data)` | Accept some of `data`; may take only a prefix, but must make progress | `StreamError` | no |
| `Writer.writeAll(data)` | Loop until all of `data` is written; zero progress becomes `error.Failed` | `StreamError` | no |
| `copy(reader, writer, scratch)` | Move all bytes through your scratch buffer; return the total | `StreamError` | no |
| `Console` | Print and eprint capability: `print`, `eprint`, `write`, `stdout`, `stderr` | no (best-effort) | no |
| `OsConsole` | The real console over the standard streams | no | owns nothing |
| `fileStream(*fs.File)` | A `Reader` and `Writer` over an open file | `StreamError` | borrows the file |
| `tcpStreamIo(*net.TcpStream)`, `unixStreamIo(*net.UnixStream)` | The same over a socket | `StreamError` | borrows the socket |

`StreamError` is `error { Failed }`.

### `std.io.bufio`

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `sliceReader(input)` | Read from a borrowed slice: `read`, `readUntil`, `readLine`, `readAll(dest)` | `null` if `dest` is too small | borrows `input` |
| `sliceWriter(dest)` | Write into a caller buffer: `writeAll` returns the count or `null`; `written()` gives the filled prefix | `null` if full | you own `dest` |
| `bufReader(reader, buffer)` | Buffer another reader: `read`, `readLine`, `readUntil` | `bufio.Error`; `null` at end | you own `buffer` |
| `bufWriter(writer, buffer)` | Buffer another writer: `bufWriteAll`, then `flush` | `bufio.Error` | you own `buffer` |
| `limitReader(reader, count)` | `Reader` that stops after `count` bytes without draining the source | `StreamError` | no |
| `chainReader(first, second)` | Concatenation of two readers, drained in order | `StreamError` | no |
| `countingReader(reader)`, `countingWriter(writer)` | Wrappers tallying bytes passed through (`bytesRead()` / `bytesWritten()`) | `StreamError` | no |
| `teeWriter(primary, secondary)` | Every accepted write is mirrored to a second writer | `StreamError` | no |
| `multiWriter(writers)` | Fan-out: every buffer written in full to each writer | `StreamError` | no |
| `BitReader.init(reader)`, `BitWriter.init(writer)` | LSB-first bit streams (DEFLATE order): `readBits`/`writeBits`, `alignToByte`, `flush` | `StreamError` | no |
| `pipe(buffer)` with `pipe.reader()` / `pipe.writer()` | Bounded in-memory pipe between threads over caller storage; `closeWriter()` drains then EOFs, `closeReader()` fails later writes | `StreamError.Failed` | you own `buffer`; drop-managed inside |
| `cursor(buffer)` + `Seekable` | Seekable in-memory stream (`seek`/`tell` with `Whence`) over a fixed buffer; writes past the end fail | `SeekError`, `StreamError` | no |
| `scanSplit(input, sep, out)`, `scanLines(input, out)` | Split input into views stored in `out`; return how many | no | views borrow `input` |

### `std.io.printf`

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `print(tpl, args)`, `eprint(tpl, args)` | Print a formatted message to standard output or error | no | no |
| `printTo(console, tpl, args)`, `eprintTo(...)` | The same to an explicit `Console` | no | no |
| `format(dest, tpl, args)` | Render into your buffer; return the length | `null` if it does not fit | your buffer |
| `printToWriter(writer, tpl, args)`, `formatWriter(...)` | Stream to any `Writer` with no size limit | `StreamError` | no |

`tpl` must be a string known at compile time. The compiler checks every `{}`
placeholder against the arguments, so a missing or extra argument is a compile
error (diagnostic A3043). A placeholder is `{`, an optional name or index, an
optional `:spec`, and `}`. The spec supports fill, alignment, sign, `#`, zero
padding, width, precision, and the type letters `b c d e E f g o p s x X`.
`{{` and `}}` are literal braces. The argument is a tuple such as `(a, b)`; use
`(a,)` for exactly one value.

There is no general `readAll(allocator, reader)`. `SliceReader.readAll(dest)`
fills a buffer you provide, and `File.readAllAlloc` in [`std.fs`](/docs/api/std/fs)
grows memory for a file.

## Common patterns

### Read lines from any reader

`bufReader` adds a buffer over a reader so that `readLine` can find line ends.
`readLine` returns `null` at the end of the input.

```ara
const bufio = @import("std.io.bufio");

fn main() u8 {
    var source = bufio.sliceReader("alpha\nbeta\n");
    var scratch: [8]u8 = [0];
    var reader = bufio.bufReader(&source, scratch[0..]);

    var line: [16]u8 = [0];
    var count: usize = 0;
    while (true) {
        const got = reader.readLine(line[0..]) catch return 1;
        const n = got orelse break;
        if (n == 0) return 2;
        count = count + 1;
    }
    if (count != 2) return 3;
    return 0;
}
```

### Batch small writes

A buffered writer collects small writes and sends them in larger pieces. Call
`flush` before you read the result or drop the writer, because buffered bytes that
were not flushed are lost.

```ara
const bufio = @import("std.io.bufio");
const str = @import("std.text.str");

fn main() u8 {
    var out: [32]u8 = [0];
    var sink = bufio.sliceWriter(out[0..]);
    var scratch: [8]u8 = [0];
    var buffered = bufio.bufWriter(&sink, scratch[0..]);

    bufio.bufWriteAll(&buffered, "hello, ") catch return 1;
    bufio.bufWriteAll(&buffered, "buffered world") catch return 2;
    buffered.flush() catch return 3;

    if (!str.eql(sink.written(), "hello, buffered world")) return 4;
    return 0;
}
```

### Split text into lines

`scanLines` handles both `\n` and `\r\n` and fills views into your array. It does
not copy.

```ara
const bufio = @import("std.io.bufio");
const str = @import("std.text.str");

fn main() u8 {
    var lines: [4][]const u8 = undefined;
    const n = bufio.scanLines("alpha\nbeta\r\ngamma", lines[0..]);
    if (n != 3) return 1;
    if (!str.eql(lines[1], "beta")) return 2;
    return 0;
}
```

### Format text into a buffer

```ara
const printf = @import("std.io.printf");
const str = @import("std.text.str");

fn main() u8 {
    const a: u32 = 1;
    const b: u32 = 2;
    const sum: u32 = 3;
    var buf: [32]u8 = [0];
    const n = printf.format(buf[0..], "{} + {} = {}", (a, b, sum)) orelse return 1;
    if (!str.eql(buf[0..n], "1 + 2 = 3")) return 2;
    return 0;
}
```

### The console capability

`OsConsole` is the real console. Code that takes a `*const dyn io.Console` can be
tested with a fake one. Standard output is `print`; standard error is `eprint`.
Leveled and structured log lines go to standard error.

```ara
const io = @import("std.io");

fn main() u8 {
    const console = io.OsConsole {};
    console.print("hello from std.io\n");
    console.eprint("diagnostics go to stderr\n");
    return 0;
}
```

Inside a hosted program, prefer `process.console()` or `app.console`, so a test can
substitute an in-memory console. Standard-stream adapters that implement `Reader`
and `Writer` live in [runtime streams](/docs/api/runtime/streams).

## Pitfalls

- **`write` may write less than you gave it.** Call `writeAll`, or loop on the count,
  or you will lose the tail of the data.
- **`0` from `read` means the stream ended**, not "nothing yet".
- **Adapters borrow.** `fileStream(&file)` and `tcpStreamIo(&stream)` hold a pointer
  to the underlying resource. The file or socket must outlive the adapter, and you
  still close it yourself. See [Memory in Àrà](/docs/guide/memory).
- **You own the scratch buffer.** A `bufReader` or `bufWriter` uses the slice you
  provide. If that array goes out of scope first, the buffer dangles.
- **Flush buffered writers.** Bytes in a `BufWriter` reach the destination only on
  `flush` or when the buffer fills.
- **Console output is best-effort.** `print` returns nothing, so a failed write
  (a closed pipe) is silent. Write through a `File` or stream when you must know.
- **`printf.print` has a size cap.** A message longer than 1024 bytes is replaced
  by a notice that says it was not emitted, rather than being cut short. Use
  `printToWriter` for output of any size.

## Status

<Status id="std.core" />

## Full API

[std.io](/docs/api/generated/std/io), with the leaves
[io](/docs/api/generated/std/io/io),
[bufio](/docs/api/generated/std/io/bufio),
[printf](/docs/api/generated/std/io/printf), and
[stdio_raw](/docs/api/generated/std/io/stdio_raw).
