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


### `const StreamEntry = struct`

One archive member header from `StreamReader`. `name` points into the
reader's internal name buffer and is overwritten by the next `next()`
call. When the entry uses a data descriptor (flag bit 3), `crc`,
`size`, and `compressed_size` are zero in the local header; the real
values are verified at entry end and available via
`StreamReader.entryCrc()`/`entrySizes()` after the data is consumed.


**Fields:**

- `name`
- `method`
- `flags`
- `crc`
- `size`
- `compressed_size`

**Methods:**

- `fn isStored(...)`
- `fn isDeflated(...)`

### `const StreamReader = struct`

Streaming ZIP reader over any `io.Reader`: walks local file headers
sequentially (no central-directory seek), so archives can be consumed
from pipes and sockets. Entry data is read through the reader itself
(`readData`, or the `io.Reader` impl, which serves the *current*
entry and returns 0 at its end; CRC-32 is verified at the entry end
and a mismatch is `error.Failed` instead of the final 0). `next()`
skips any unread data of the previous entry. Supported: Store and
Deflate, with or without data descriptors (stored entries with a
descriptor are `error.Unsupported` — their size is unknowable
upfront); encrypted and ZIP64 entries are `error.Unsupported`. Names
longer than the internal 1024-byte buffer are `error.Unsupported`.
Iteration stops at the central directory signature (or clean EOF).


**Fields:**

- `allocator`
- `inner`
- `out_buffer`
- `name_buf`
- `header_buf`
- `comp_buf`
- `in_pos`
- `in_len`
- `inflater`
- `inflater_active`
- `in_entry`
- `entry_done`
- `method`
- `flags`
- `expected_crc`
- `has_descriptor`
- `descriptor_read`
- `crc_running`
- `produced_crc`
- `remaining_stored`
- `produced`
- `pos`
- `at_eof`

**Methods:**

- `fn init(...)`

  Create a streaming reader. `out_buffer` (non-empty) is the inflater
  scratch for Deflate entries, borrowed for the reader's lifetime.

- `fn refill(...)`
- `fn readExactTo(...)`
- `fn skipRemaining(...)`
- `fn dropInflater(...)`
- `fn entryCrc(...)`

  CRC-32 of the current entry as verified (or expected, before the
  data is fully consumed): the header CRC, or the descriptor CRC
  once the descriptor has been read.

- `fn next(...)`

  Advance to the next entry, skipping unread data of the previous
  one. Returns `null` at the central directory / clean EOF.

- `fn finishDeflateEntry(...)`
- `fn readData(...)`

  Read up to `dest.len` bytes of the current entry's decompressed
  data (0 at the entry end, after CRC verification). Truncated or
  corrupt input, and CRC mismatch, are `error.Failed`.


### `const StreamMeta = struct`

**Fields:**

- `name`
- `method`
- `flags`
- `crc`
- `comp_size`
- `uncomp_size`
- `local_offset`

### `const StreamWriter = struct`

Streaming ZIP writer over any `io.Writer`: local headers are emitted
with a data descriptor (flag bit 3, signature included) because sizes
and CRC are only known at entry end, so entries compress/write
incrementally; `finish` then emits the central directory from the
metadata retained in the allocator (names are duplicated). `Store`
and `Deflate` (raw, via `Deflater`) are supported; ZIP64 is not
(names, counts, sizes, and offsets must fit the classic fields).
State errors and underlying writer failures are `error.Failed`;
allocation failure of retained metadata is `error.Failed` as well.


**Fields:**

- `allocator`
- `inner`
- `out_buffer`
- `deflater`
- `deflater_spent`
- `metas`
- `meta_count`
- `written_total`
- `finished`
- `in_entry`
- `entry_name`
- `entry_method`
- `entry_flags`
- `entry_has_descriptor`
- `entry_crc`
- `entry_comp`
- `entry_uncomp`
- `entry_offset`

**Methods:**

- `fn init(...)`

  Create a streaming writer. `out_buffer` (non-empty) stages Deflate
  output and backs the deflater created up front (recreated per
  Deflate entry).

- `fn writeRaw(...)`
- `fn growMetas(...)`
- `fn writeEntryHeader(...)`

  Begin an entry: emit its local header (sizes/CRC deferred to the
  data descriptor) and duplicate `name` for the central directory.

- `fn writeData(...)`

  Supply the next chunk of the current entry's uncompressed data.

- `fn finishEntry(...)`

  Close the current entry: flush the deflater, emit the data
  descriptor, and retain metadata for the central directory.

- `fn writeFile(...)`

  Append a complete entry from one in-memory chunk. Store entries
  take the known-size path (real CRC/sizes in the local header, no
  data descriptor) so streaming readers can bound them; Deflate
  entries go through the descriptor path like chunked writes.

- `fn freeMetas(...)`
- `fn finish(...)`

  Emit the central directory and EOCD. Idempotent after success;
  retained metadata is freed either way on drop.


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


### `fn emptyMetas(``)`

## Enums

### `const Method = enum`

- `.Store`
- `.Deflate`

