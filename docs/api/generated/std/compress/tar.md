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


### `fn writeFile(`dest, name, data`)`

Write a single regular-file ustar archive into `dest` (two zero blocks at end).


### `fn readFirst(`archive`)`

Read the first regular file from a tar archive.


