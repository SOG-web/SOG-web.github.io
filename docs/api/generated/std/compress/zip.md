---
title: "std.compress.zip"
description: "Generated API reference for std.compress.zip."
sidebar:
  label: "std.compress.zip"
---

# API Reference: `std.compress.zip`

Source: `compress/zip.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

ZIP archive read/write.

**Experimental completeness:** store + deflate members and a
central-directory reader/writer are usable, but ZIP64, encryption, and
data descriptors are unsupported. Do not treat the ZIP surface as a
stable production promise beyond the exercised store/deflate paths.

Reading walks the central directory (multi-entry `Archive`/`Iterator`) and
supports method 0 (store) and method 8 (deflate, via the raw one-shot
helper in `std.compress.compress`); each `Entry.read` verifies the CRC-32
with `std.hash.crc`. Writing emits local headers with the size/CRC fields
filled in (no data descriptors), then the central directory and EOCD.
ZIP64 is not supported: names are limited to 65535 bytes, members to
65535 entries, and sizes/offsets must fit in 32 bits.

For libarchive-backed tar/zip, prefer `std.archive`.

---

## Structs

### `const Entry = struct`

One archive member read from the central directory.

`data` is the raw payload exactly as stored in the archive (the stored
bytes, or the DEFLATE stream); use `read` to obtain the decompressed
content with CRC verification.


**Fields:**

- `name`
- `data`
- `crc`
- `method`
- `size`
- `compressed_size`
- `flags`

**Methods:**

- `fn isEncrypted(...)`
- `fn isStored(...)`
- `fn isDeflated(...)`
- `fn read(...)`

  Decompress (or copy) the member into `out`, which must be at least
  `size` bytes, and verify the stored CRC-32. Returns the number of
  decompressed bytes.


### `const Archive = struct`

Sequential reader over the central directory of a ZIP image.


**Fields:**

- `archive`
- `pos`
- `remaining`

**Methods:**

- `fn init(...)`

  Locate the end-of-central-directory record and prepare iteration.

- `fn count(...)`

  Number of members the central directory declares.

- `fn next(...)`

  Return the next member, or `null` when the directory is exhausted.


### `const Iterator = struct`

Iterator-shaped view over the same central directory as `Archive`,
for callers that prefer the `Iterator.init`/`next` naming.


**Fields:**

- `inner`

**Methods:**

- `fn init(...)`
- `fn count(...)`

  Number of members the central directory declares.

- `fn next(...)`

  Return the next member, or `null` when the directory is exhausted.


### `const Writer = struct`

Writer that appends ZIP members to a caller-owned buffer.

Sizes and the CRC-32 are written into each local header, so no data
descriptors are emitted; `finish` then walks the local headers back and
emits the central directory and EOCD.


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
- `fn writeFile(...)`

  Append a member. `Store` copies `data` into the archive verbatim;
  `Deflate` compresses it with raw DEFLATE (RFC 1951).

- `fn finish(...)`

  Write the central directory and end-of-central-directory record.
  Returns the total archive length in bytes.


## Functions

### `fn writeU16(`dest, pos, value`)`

### `fn writeU32(`dest, pos, value`)`

### `fn readU16(`src, pos`)`

### `fn readU32(`src, pos`)`

### `fn findEocd(`archive`)`

### `fn writeStore(`dest, name, data`)`

Write a single-entry store ZIP into `dest`. Returns bytes written.


### `fn readFirst(`archive`)`

Read the first store entry from a ZIP buffer (legacy single-entry helper).


## Enums

### `const Method = enum`

- `.Store`
- `.Deflate`

