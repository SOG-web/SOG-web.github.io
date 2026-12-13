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


### `const GzipWriter = struct`

Streaming gzip writer over any `io.Writer`, driven by a `Deflater` in
`.Gzip` container mode. `write` consumes all of `data` (looping until
the deflater accepts it); `finish` flushes the stream terminator.
Call `finish` before dropping, or the trailer is lost. Codec failures
surface as `io.StreamError.Failed`. The deflater owns zlib state from
`allocator` and is released by this writer's drop.


**Fields:**

- `deflater`
- `inner`

**Methods:**

- `fn init(...)`

  Create a gzip writer compressing into `writer`, staging compressed
  output through `out_buffer` (caller-owned, non-empty).

- `fn write(...)`

  Compress one chunk; returns `data.len` (all input accepted) or a
  stream error. Compressed bytes may be buffered inside zlib until
  `finish` when `out_buffer` is large.

- `fn finish(...)`

  Write the gzip trailer. Idempotent after success.


### `const GzipReader = struct`

Streaming gzip reader over any `io.Reader`, driven by an `Inflater` in
`.Gzip` container mode. Reads decompress through caller-owned in/out
scratch buffers, so memory stays bounded regardless of input size.
Multi-member gzip files stop at the end of the first member (the
inflater reports stream end there). Truncated or corrupt input is
`error.Failed`. The inflater owns zlib state from `allocator`.


**Fields:**

- `inflater`
- `inner`
- `in_buffer`
- `produced`
- `pos`
- `at_eof`

**Methods:**

- `fn init(...)`

  Create a gzip reader decompressing from `reader` through the
  caller-owned `in_buffer`/`out_buffer` scratch pair (both non-empty).

- `fn refill(...)`

### `const ZstdWriter = struct`

Streaming zstd writer over any `io.Writer`, driven by a
`ZSTD_CStream` context. `write` consumes all input (looping until the
stream accepts it, given output space in `out_buffer`); `finish`
ends the frame. The context is freed by this writer's drop. Codec
failures surface as `io.StreamError.Failed`.


**Fields:**

- `ctx`
- `inner`
- `out_buffer`
- `ended`

**Methods:**

- `fn init(...)`

  Create a zstd writer at compression `level` (zstd levels, default
  3) staging output through caller-owned `out_buffer` (non-empty).

- `fn ctxPtr(...)`
- `fn write(...)`

  Compress one chunk; returns `data.len` on success.

- `fn finish(...)`

  End the frame. Idempotent after success.


### `const ZstdReader = struct`

Streaming zstd reader over any `io.Reader`, driven by a
`ZSTD_DStream` context. Decompression writes straight into the caller's
`dest` through caller-owned `in_buffer` scratch, so memory stays
bounded. Concatenated frames decode transparently. Truncated or
corrupt input is `error.Failed`.


**Fields:**

- `ctx`
- `inner`
- `in_buffer`
- `in_pos`
- `in_len`
- `frame_complete`
- `input_eof`

**Methods:**

- `fn init(...)`

  Create a zstd reader decompressing from `reader` through the
  caller-owned `in_buffer` scratch (non-empty).


### `const BrotliWriter = struct`

Streaming brotli writer over any `io.Writer`, driven by a
`BrotliEncoderState`. `write` consumes all input (PROCESS operation,
looping until accepted); `finish` runs FINISH until the encoder
reports finished. The state is destroyed by this writer's drop.
Codec failures surface as `io.StreamError.Failed`.


**Fields:**

- `state`
- `inner`
- `out_buffer`

**Methods:**

- `fn init(...)`

  Create a brotli writer at `quality` (0..11, default 6) staging
  output through caller-owned `out_buffer` (non-empty).

- `fn write(...)`

  Compress one chunk; returns `data.len` on success.

- `fn finish(...)`

  Finish the stream. Idempotent after success.


### `const BrotliReader = struct`

Streaming brotli reader over any `io.Reader`, driven by a
`BrotliDecoderState`. Decompression writes straight into the caller's
`dest` through caller-owned `in_buffer` scratch. Truncated or corrupt
input is `error.Failed` (detected as a decode call that makes no
progress with input remaining, or EOF before the stream finished).


**Fields:**

- `state`
- `inner`
- `in_buffer`
- `in_pos`
- `in_len`
- `input_eof`
- `done`

**Methods:**

- `fn init(...)`

  Create a brotli reader decompressing from `reader` through the
  caller-owned `in_buffer` scratch (non-empty).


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

### `fn writeAllTo(`writer, data`)`

Short-write loop over a dyn writer (same contract as the interface
default `writeAll`, inlined so the streaming wrappers' inherent write
methods do not pull in the may-reallocate effect of the dyn dispatch).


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

