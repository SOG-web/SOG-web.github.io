---
title: "std.compress.tar"
description: "Generated API reference for std.compress.tar."
sidebar:
  label: "std.compress.tar"
---

# API Reference: `std.compress.tar`

Source: `compress/tar.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

ustar tar create/read (POSIX subset) — no compression.

Reading accepts plain ustar, the ustar `prefix` field, GNU long-name
records (`L`/`K`), and pax extended headers (`x`/`g`); numeric fields
accept both octal and base-256 encodings. Writing emits the `prefix` split
when a path fits the 155 + 100 byte ustar fields and falls back to GNU
long-name records otherwise. Every returned view points into the caller's
archive buffer; nothing is allocated.

For libarchive-backed tar/zip, prefer `std.archive`.

---

## Structs

### `const Header = struct`

Parsed 512-byte ustar header. `name`, `link_name`, and `prefix` are the
stored fields (GNU/pax substitution is applied by `Iterator` and exposed as
`Entry.name`).


**Fields:**

- `name`
- `link_name`
- `prefix`
- `mode`
- `uid`
- `gid`
- `size`
- `mtime`
- `typeflag`

**Methods:**

- `fn isFile(...)`
- `fn isDir(...)`
- `fn isSymLink(...)`

### `const Entry = struct`

One archive member: the parsed header plus a resolved name and the
(unpadded) data view into the archive buffer.


**Fields:**

- `header`
- `name`
- `data`

### `const PaxFields = struct`

**Fields:**

- `name`
- `link_name`
- `size`

### `const Iterator = struct`

Sequential reader over a tar image.

`next` resolves GNU long-name/long-link and pax records transparently, so
callers only see real members. Two consecutive zero blocks (or the end of
the buffer) end iteration.


**Fields:**

- `archive`
- `offset`
- `pending_name`
- `pending_link`
- `pending_size`
- `scratch`

**Methods:**

- `fn init(...)`
- `fn resolvedName(...)`
- `fn resolvedLink(...)`
- `fn clearPending(...)`
- `fn next(...)`

  Return the next archive member, or `null` at the terminator/end.


### `const Writer = struct`

Writer that appends tar members to a caller-owned buffer.


**Fields:**

- `dest`
- `pos`
- `finished`

**Methods:**

- `fn init(...)`
- `fn len(...)`

  Bytes written so far.

- `fn written(...)`

  The written part of the destination buffer.

- `fn ensure(...)`
- `fn writeRaw(...)`
- `fn writeZeros(...)`
- `fn writeRawHeader(...)`
- `fn writeLongRecord(...)`
- `fn writeEntryHeader(...)`
- `fn writeFile(...)`

  Append a regular-file member.

- `fn writeDir(...)`

  Append a directory member. Pass the conventional trailing `/` in `name`.

- `fn writeSymLink(...)`

  Append a symbolic-link member (`typeflag` `'2'`).

- `fn writeHardLink(...)`

  Append a hard-link member (`typeflag` `'1'`).

- `fn terminate(...)`

  Append the two zero blocks that terminate an archive.


### `const StreamEntry = struct`

One archive member from `StreamIterator`: parsed header plus resolved
name. `name`/`header` views point into the iterator's internal buffers
and are overwritten by the next `next()` call; consume the entry data
(via the iterator) before advancing.


**Fields:**

- `header`
- `name`
- `size`

### `const StreamIterator = struct`

Streaming tar reader over any `io.Reader`: entries are produced one at
a time and entry data is read through the iterator itself
(`readData`, or the `io.Reader` impl, which reads the *current*
entry's data and returns 0 at its end). `next()` skips any unread
data and block padding of the previous entry. GNU long names/links
and pax headers are resolved transparently, capped at the iterator's
internal buffers (long-name/link records over 512 bytes and pax
records over 2048 bytes are `error.Unsupported`). Memory is bounded
regardless of archive size.


**Fields:**

- `inner`
- `block`
- `scratch`
- `longname_buf`
- `longlink_buf`
- `pax_buf`
- `pending_name`
- `pending_link`
- `pending_size`
- `data_remaining`
- `data_padding`
- `at_eof`

**Methods:**

- `fn init(...)`

  Create a streaming iterator over `reader`.

- `fn readBlock(...)`
- `fn readExactChunk(...)`
- `fn skipBytes(...)`
- `fn skipRemaining(...)`
- `fn resolvedName(...)`
- `fn resolvedLink(...)`
- `fn clearPending(...)`
- `fn next(...)`

  Return the next archive member, or `null` at the terminator/end.
  Any unread data of the previous entry is skipped first.

- `fn readData(...)`

  Read up to `dest.len` bytes of the current entry's data (0 at the
  entry end). EOF before the entry's declared size is
  `error.Failed`. The block padding after the data is skipped lazily
  by the next `next()` call.


### `const StreamWriter = struct`

Streaming tar writer over any `io.Writer`. Sequence: `writeEntryHeader`
(declares name/size/type), `writeData` chunks totaling exactly `size`,
`finishEntry` (pads to the 512 block boundary), and finally `finish`
(two zero blocks). GNU long-name/long-link records and the ustar
prefix split are emitted exactly as the buffered `Writer` does.
State errors and underlying writer failures are `error.Failed`.


**Fields:**

- `inner`
- `block`
- `finished`
- `in_entry`
- `remaining`
- `padding`

**Methods:**

- `fn init(...)`

  Create a streaming writer over `writer`.

- `fn writeZeros(...)`
- `fn writeHeader(...)`
- `fn writeLongRecord(...)`
- `fn writeEntryHeader(...)`

  Begin an entry: emit any long-name/long-link records and the ustar
  header for `size` data bytes that `writeData` must then supply.

- `fn writeData(...)`

  Supply the next chunk of the current entry's data. Writing the
  final chunk flushes the block padding.

- `fn finishEntry(...)`

  Close the current entry. Fails while declared data is still owed;
  for a fully written entry the padding is already flushed.

- `fn writeFile(...)`

  Append a complete regular-file entry from one in-memory chunk.

- `fn writeDir(...)`

  Append a directory member (name conventionally ends in `/`).

- `fn writeSymLink(...)`

  Append a symbolic link member (`typeflag` `'2'`).

- `fn finish(...)`

  Append the two zero blocks that terminate the archive. Idempotent.


## Functions

### `fn writeOctal(`dest, value, width`)`

### `fn writeNumeric(`dest, value, width`)`

Write `value` as octal in `width - 1` digits plus a NUL terminator, or as
base-256 (high bit of the first byte set) when it does not fit. Returns
`false` only when even base-256 cannot hold the value.


### `fn readNumeric(`src`)`

Parse an octal or base-256 numeric header field. A base-256 field keeps
its magnitude; the sign bit (for negative mtimes) is discarded.


### `fn headerChecksum(`block`)`

### `fn verifyChecksum(`block`)`

### `fn allZero(`block`)`

### `fn field(`block, offset, size`)`

NUL-trimmed view of a fixed-width header field.


### `fn roundUpBlock(`size`)`

### `fn parseHeader(`block`)`

### `fn parseDecimal(`src`)`

### `fn parsePax(`data`)`

### `fn trimLongName(`data`)`

### `fn splitIndex(`name`)`

Split `name` at the last `/` that keeps the suffix within the ustar
`name` field and the prefix within the `prefix` field. Returns the
slash index, or `null` when no split is possible.


### `fn formatHeaderBlock(`block, name, prefix, link_name, mode, uid, gid, size, mtime, typeflag`)`

### `fn writeFile(`dest, name, data`)`

Write a single regular-file ustar archive into `dest` (two zero blocks at end).


### `fn readFirst(`archive`)`

Read the first regular file from a tar archive.


