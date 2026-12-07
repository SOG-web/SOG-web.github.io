---
title: "std.compress"
description: "Generated API reference for std.compress."
sidebar:
  label: "std.compress"
---

# API Reference: `std.compress`

Source: `compress.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Compression and decompression into caller-owned buffers.

Wrap-buffer entry points (`compress`/`uncompress`, `gzip*`, `zstd*`,
`brotli*`, `lzma*`, `deflateRaw`/`inflateRaw`) write into a destination the
caller sizes (use the matching `*Bound`) and return the byte count; they
allocate nothing. `Deflater`/`Inflater` are streaming codecs that borrow
caller-provided input/output buffers and own only the underlying zlib
stream state, released by `deinit`.

All codecs are single-threaded: do not share one `Deflater`/`Inflater`
across threads.

---

## Structs

### `const Deflater = struct`

Streaming DEFLATE compressor.

Create with `Deflater.init`, feed input through `write`, call `finish`
until `finished()` is true, then `deinit` (or rely on `drop fn`).


**Fields:**

- `stream`
- `out`
- `allocator`
- `active`
- `ended`
- `last_consumed`

**Methods:**

- `fn init(...)`

  Initialize a compressor.

  - `level`: zlib level, `-1` (default) or `0..9`.
  - `window`: history window log2, `9..15` (`CompressError` -> `InvalidParameter`).
  - `container`: `.Zlib`, `.Gzip`, or `.Raw`.
  - `out`: caller-owned output buffer (`write`/`finish` fill it). Must be
  non-empty; it is not owned or freed by the deflater.

- `fn write(...)`

  Compress `src`, returning the bytes produced into the `out` buffer.
  Check `consumed()` to see how much of `src` was used; call again with
  `src[consumed()..]` while it is smaller than `src`. The returned view
  must be drained before the next call.

- `fn finish(...)`

  Flush the stream tail. Call repeatedly while `finished()` is false; the
  last call sets `finished()` and contains the zlib/gzip terminator.

- `fn consumed(...)`

  Bytes of the last `src` consumed by `write`.

- `fn finished(...)`

  True once `finish` has emitted the stream terminator.

- `fn totalIn(...)`

  Total input bytes accepted so far (including the final flush).

- `fn totalOut(...)`

  Total output bytes produced so far.

- `fn deinit(...)`

  Release the zlib stream state. Idempotent; safe after `finish` and
  safe to combine with the automatic `drop fn`.


### `const Inflater = struct`

Streaming DEFLATE decompressor.

Symmetric to `Deflater`: `init` takes the allocator, window, container,
and caller-owned output buffer; `write` feeds compressed bytes and returns
decompressed bytes; `finish` verifies the terminator was reached.


**Fields:**

- `stream`
- `out`
- `allocator`
- `active`
- `ended`
- `last_consumed`

**Methods:**

- `fn init(...)`

  Initialize a decompressor. `window` is `9..15`, `container` selects the
  wrapper (`.Zlib`, `.Gzip`, or `.Raw` for a zip entry payload).

- `fn write(...)`

  Decompress `src`, returning the bytes produced into the `out` buffer.
  Check `consumed()` for the input actually used; on malformed input this
  returns `error.DataError` instead of crashing.

- `fn finish(...)`

  Signal that no more input is coming and drain any final output. Returns
  `error.Truncated` when the stream ended before its terminator (corrupt
  or cut-off input); sets `finished()` on success.

- `fn consumed(...)`

  Bytes of the last `src` consumed by `write`.

- `fn finished(...)`

  True once the end-of-stream marker has been seen.

- `fn totalIn(...)`

  Total compressed bytes accepted so far.

- `fn totalOut(...)`

  Total decompressed bytes produced so far.

- `fn deinit(...)`

  Release the zlib stream state. Idempotent.


## Functions

### `fn compress(`dest, src`)`

Compresses `src` into `dest` with zlib's `compress` (zlib-wrapped deflate).
On success returns the compressed byte count.


### `fn uncompress(`dest, src`)`

Decompresses zlib-wrapped data from `src` into `dest`.


### `fn compressBound(`src_len`)`

Upper bound on the compressed size of `src_len` bytes (zlib `compressBound`).


### `fn gzipCompress(`dest, src`)`

Compress `src` into gzip-format `dest`. Returns compressed byte count.


### `fn gzipUncompress(`dest, src`)`

Decompress gzip-format `src` into `dest`. Returns decompressed byte count.


### `fn zstdCompressBound(`src_len`)`

Upper bound on a zstd frame for `src_len` bytes.


### `fn zstdCompress(`dest, src`)`

Compress `src` with zstd (default level 3). Returns compressed byte count.


### `fn zstdDecompress(`dest, src`)`

Decompress a zstd frame from `src` into `dest`. Returns decompressed size.


### `fn brotliCompressBound(`src_len`)`

Upper bound on brotli-compressed size for `src_len` bytes.


### `fn brotliCompress(`dest, src`)`

Compress `src` with brotli (quality 6). Returns compressed byte count.


### `fn brotliDecompress(`dest, src`)`

Decompress brotli data from `src` into `dest`. Returns decompressed size.


### `fn lzmaCompressBound(`src_len`)`

Upper bound on `.xz` compressed size for `src_len` bytes.


### `fn lzmaCompress(`dest, src`)`

Compress `src` into `.xz` container format. Returns compressed byte count.


### `fn lzmaDecompress(`dest, src`)`

Decompress `.xz` container data from `src` into `dest`.


### `fn containerWindow(`container, window`)`

### `fn validWindow(`window`)`

### `fn zeroStream(`stream`)`

### `fn streamPtr(`stream`)`

### `fn streamSize(``)`

### `fn deflateRaw(`dest, src, level`)`

One-shot headerless DEFLATE (RFC 1951) compression of `src` into `dest`.
Returns the compressed byte count. Used by `std.compress.zip`.


### `fn inflateRaw(`dest, src`)`

One-shot headerless DEFLATE (RFC 1951) decompression of `src` into `dest`.
Returns the decompressed byte count and rejects malformed or truncated
input with `error.DecompressFailed`.


## Enums

### `const Container = enum`

- `.Zlib`
- `.Gzip`
- `.Raw`

## Submodules

- [`std.compress.archive`](/docs/api/generated/std/compress/archive)
- [`std.compress.deflate`](/docs/api/generated/std/compress/deflate)
- [`std.compress.inflate`](/docs/api/generated/std/compress/inflate)
- [`std.compress.tar`](/docs/api/generated/std/compress/tar)
- [`std.compress.zip`](/docs/api/generated/std/compress/zip)

