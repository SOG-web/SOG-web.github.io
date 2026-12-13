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


### `const LimitReader = struct`

Reader that yields at most `remaining` bytes from `inner`, then EOF
without touching `inner` again. `take`-style limiting (Zig
`streamLimited`).


**Fields:**

- `inner`
- `remaining`

### `const ChainReader = struct`

Reader that drains `first` and then continues with `second` (the
concatenation of two streams, without copying either).


**Fields:**

- `first`
- `second`
- `first_done`

### `const CountingReader = struct`

Reader that counts every byte successfully read through it.


**Fields:**

- `inner`
- `count`

**Methods:**

- `fn bytesRead(...)`

  Bytes read so far through this wrapper.


### `const CountingWriter = struct`

Writer that counts every byte successfully written through it.


**Fields:**

- `inner`
- `count`

**Methods:**

- `fn bytesWritten(...)`

  Bytes written so far through this wrapper.


### `const TeeWriter = struct`

Writer that duplicates every accepted write to a second writer (log
mirroring). The primary write happens first; the bytes it accepted are
then written in full to `secondary`. If the secondary fails, the error
propagates even though the primary already accepted the bytes — tee
sinks are not transactional.


**Fields:**

- `primary`
- `secondary`

### `const MultiWriter = struct`

Writer that writes every buffer in full to each of several writers
(fan-out). `write` returns only after all sinks accepted all of
`data`; a failure partway leaves earlier sinks already written.


**Fields:**

- `writers`

### `const BitReader = struct`

LSB-first bit reader over a byte reader (DEFLATE bit order): bits are
consumed from the low end of the bit buffer, bytes refill it low-first.
`readBits(count)` with `count <= 32`; running into EOF with fewer than
`count` bits left is `error.Failed`.


**Fields:**

- `inner`
- `bit_buffer`
- `bit_count`
- `at_eof`

**Methods:**

- `fn init(...)`

  Wrap `inner` for LSB-first bit reads.

- `fn readBits(...)`

  Read `count` bits (0..32) as an unsigned integer, LSB-first.

- `fn alignToByte(...)`

  Discard bits up to the next byte boundary of the underlying stream.


### `const BitWriter = struct`

LSB-first bit writer over a byte writer (DEFLATE bit order): bits are
accumulated low-first and flushed a byte at a time. Call `flush` (or
`alignToByte`, which pads with zero bits) before treating the
underlying stream as byte-aligned again.


**Fields:**

- `inner`
- `bit_buffer`
- `bit_count`

**Methods:**

- `fn init(...)`

  Wrap `inner` for LSB-first bit writes.

- `fn writeBits(...)`

  Queue the low `count` bits of `value` (0..32), flushing whole bytes
  to the underlying writer as they fill.

- `fn flush(...)`

  Flush a final partial byte (zero-padded) if any bits are pending.

- `fn alignToByte(...)`

  Pad to the next byte boundary with zero bits (same as `flush`).


### `const Cursor = struct`

In-memory seekable stream over a caller-owned buffer: reads and writes
share one cursor (`read` advances it, `write` overwrites at it), with
no growth — writes past the end return `error.Failed`.


**Fields:**

- `buffer`
- `pos`

**Methods:**

- `fn remaining(...)`

  Unread bytes from the cursor to the end.

- `fn written(...)`

  Bytes written/present before the cursor.


### `const Pipe = struct`

Bounded in-memory byte pipe over caller storage (ring buffer), for
producer/consumer hand-off between threads. Writers block while the
buffer is full, readers block while it is empty; `closeWriter` lets
readers drain then see EOF, `closeReader` makes later writes fail.
Handles are the `PipeReader`/`PipeWriter` adapters below; keep the
`Pipe` alive until both sides are done.


**Fields:**

- `mutex`
- `room_available`
- `data_available`
- `buffer`
- `start`
- `len`
- `writer_closed`
- `reader_closed`

**Methods:**

- `fn reader(...)`

  Reader end; one `PipeReader` per reader thread (the pipe itself is
  safe to share, concurrent readers race on the read position).

- `fn writer(...)`

  Writer end.

- `fn closeWriter(...)`

  Signal EOF after the buffered bytes drain. Idempotent.

- `fn closeReader(...)`

  Make later writes fail with `error.Failed`. Idempotent. Buffered
  bytes remain readable.


### `const PipeReader = struct`

Reading end of a `Pipe` (see `Pipe`).


**Fields:**

- `pipe`

### `const PipeWriter = struct`

Writing end of a `Pipe` (see `Pipe`). `write` accepts as much as fits
right now (blocking only when the buffer is completely full), so
`writeAll` loops as the reader drains.


**Fields:**

- `pipe`

## Traits & Interfaces

### `const Console = interface`

### `const Reader = interface`

### `const Writer = interface`

### `const Seekable = interface`

## Functions

### `fn consoleOutWriter(`console`)`

### `fn consoleErrWriter(`console`)`

### `fn copy(`reader, writer, scratch`)`

Copy `reader` into `writer` using `scratch` as a bounce buffer.


### `fn fileStream(`file`)`

### `fn tcpStreamIo(`stream`)`

### `fn unixStreamIo(`stream`)`

### `fn limitReader(`inner, count`)`

Wrap `inner` so reads stop after `count` bytes.


### `fn chainReader(`first, second`)`

Chain `first` into `second`.


### `fn countingReader(`inner`)`

Wrap `inner` with a byte counter.


### `fn countingWriter(`inner`)`

Wrap `inner` with a byte counter.


### `fn teeWriter(`primary, secondary`)`

Tee `primary` writes into `secondary` as well.


### `fn multiWriter(`writers`)`

Fan out to `writers` (borrowed slice of writer handles).


### `fn cursor(`buffer`)`

Create a cursor over `buffer` (borrowed), positioned at 0.


### `fn pipe(`buffer`)`

Create a pipe buffering into `buffer` (borrowed; capacity is its length,
must be non-empty).


## Enums

### `const Whence = enum`

- `.start`
- `.current`
- `.end`

## Submodules

- [`std.io.bufio`](/docs/api/generated/std/io/bufio)
- [`std.io.printf`](/docs/api/generated/std/io/printf)
- [`std.io.stdio_raw`](/docs/api/generated/std/io/stdio_raw)

