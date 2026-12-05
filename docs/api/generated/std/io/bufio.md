---
title: "std.io.bufio"
description: "Generated API reference for std.io.bufio."
sidebar:
  label: "std.io.bufio"
---

# API Reference: `std.io.bufio`

Source: `io/bufio.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Buffered I/O over caller-owned buffers (Go `bufio` subset).

`SliceReader` / `SliceWriter` operate on memory. `BufReader` / `BufWriter`
wrap `*dyn io.Reader` / `*dyn io.Writer` with an explicit buffer —
no ambient libc globals.

---

## Structs

### `const SliceReader = struct`

Line/byte scanner over a fixed input slice.


**Fields:**

- `input`
- `pos`

**Methods:**

- `fn remaining(...)`
- `fn isEmpty(...)`

### `const SliceWriter = struct`

Growing write buffer over a fixed slice (flush is a no-op — caller owns dest).


**Fields:**

- `dest`
- `length`

**Methods:**

- `fn written(...)`

### `const BufReader = struct`

Buffered reader over any `*dyn Reader`. `buffer` is caller-owned scratch.


**Fields:**

- `reader`
- `buffer`
- `start`
- `end`

**Methods:**

- `fn readLine(...)`
- `fn readUntil(...)`

### `const BufWriter = struct`

Buffered writer over any `*dyn Writer`. Call `bufFlush` to push pending bytes.


**Fields:**

- `writer`
- `buffer`
- `length`

**Methods:**

- `fn flush(...)`

## Functions

### `fn sliceReader(`input`)`

### `fn remaining(`self`)`

### `fn isEmpty(`self`)`

### `fn read(`self, dest`)`

Read up to `dest.len` bytes. Returns count read (0 at EOF).


### `fn readUntil(`self, dest, delim`)`

Read until `delim` (exclusive) into `dest`. Returns bytes written, or
`null` if `dest` is too small. Consumes the delimiter when found.


### `fn readLine(`self, dest`)`

Read a line (terminated by `\n`, optional preceding `\r`). Returns bytes
written without the terminator, or `null` if `dest` is too small.


### `fn readAll(`self, dest`)`

Copy all remaining bytes into `dest`. Returns count, or `null` if too small.


### `fn sliceWriter(`dest`)`

### `fn writeAll(`self, data`)`

### `fn written(`self`)`

### `fn bufReader(`reader, buffer`)`

### `fn fill(`self`)`

### `fn bufReadLine(`self, dest`)`

Read one line into `dest` (no terminator). Returns length, or `null` at EOF
with no bytes. Returns `error.Failed` if `dest` is too small.


### `fn bufReadUntil(`self, dest, delim`)`

Read until `delim` into `dest`.


### `fn bufRead(`self, dest`)`

Read up to `dest.len` bytes from the buffer (refilling as needed).
Returns count read, or 0 at EOF.


### `fn bufWriter(`writer, buffer`)`

### `fn bufFlush(`self`)`

### `fn bufWriteAll(`self, data`)`

### `fn scanSplit(`input, sep, out`)`

Split `input` on `sep` into `out` views (same as `str.splitN`).


### `fn scanLines(`input, out`)`

Split `input` into lines (handles `\n` and `\r\n`).


