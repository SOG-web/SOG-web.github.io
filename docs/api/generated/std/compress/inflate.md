---
title: "std.compress.inflate"
description: "Generated API reference for std.compress.inflate."
sidebar:
  label: "std.compress.inflate"
---

# API Reference: `std.compress.inflate`

Source: `compress/inflate.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Pure-Ara DEFLATE decompressor (RFC 1951) with zlib (RFC 1950) and
gzip (RFC 1952) wrappers — the OLA-611 body port of the vendored C zlib
*decode* path.

This module exists **alongside** the C-backed helpers in
`std.compress.compress`; nothing here is wired into the public surface yet.
Parity is proven by the `compress.inflate` vector domain
(`tools/vectors/ara/inflate_producer.ara`, golden from CPython `zlib`)
before any call-site swap or vendor deletion.

Implementation notes:
- Canonical Huffman decode, bit serial (puff style): `counts[len]` plus a
canonical `symbols` array, decoded one bit per table level.
- All three RFC 1951 block types: stored (with `~LEN` validation),
fixed Huffman, dynamic Huffman (code-length tree with the 16/17/18
repeat codes).
- Table validation mirrors zlib's `inflate_table`: over-subscribed length
sets are rejected; incomplete sets are accepted only for exactly one
length-1 code (an all-empty tree decodes to nothing and errors on use).
- Back-references copy byte-by-byte from the 32 KiB window, so overlapping
copies (`distance < length`) decode correctly.
- The public one-shot functions reproduce `std.compress.compress`'s
`inflateRaw`/`uncompress`/`gzipUncompress` error mapping exactly:
`error.BufferTooSmall` only for an empty destination with non-empty
input, `error.DecompressFailed` for everything else (truncation,
malformed streams, bad checksum, output overflow).

---

## Structs

### `const BitReader = struct`

LSB-first bit reader over the compressed input.


**Fields:**

- `src`
- `pos`
- `bitbuf`
- `bitcnt`

**Methods:**

- `fn new(...)`
- `fn getBit(...)`

  One bit, or null at end of input.

- `fn getBits(...)`

  Up to 25 bits, least significant bit first.

- `fn align(...)`

  Discard the unused bits of the current byte (RFC 1951 stored blocks).

- `fn getByte(...)`

  One whole input byte; assumes any buffered bits were already dropped.


### `const Huffman = struct`

Canonical Huffman code: frequencies per length plus the symbols listed in
canonical order. Decoding walks lengths 1..15 one bit at a time (puff).


**Fields:**

- `counts`
- `symbols`
- `have`

**Methods:**

- `fn empty(...)`
- `fn build(...)`

  Build from `lengths` (one code length per symbol, 0 = unused).
  Returns false for an invalid code set. `strict` (the code-length tree)
  additionally rejects incomplete sets, matching zlib's `inflate_table`
  where an incomplete set is legal only outside `CODES` and only for a
  single length-1 code. An all-zero set is accepted and never decodes.

- `fn decode(...)`

  Decode one symbol, or null for a bad code / exhausted input.


### `const Decoder = struct`

One-shot stream decoder: framing, blocks, tables, and output window all
live here. Created per call; allocates nothing.


**Fields:**

- `br`
- `dest`
- `out`
- `format`
- `lit`
- `dist`

**Methods:**

- `fn new(...)`
- `fn requireBits(...)`
- `fn requireByte(...)`
- `fn emit(...)`
- `fn header(...)`
- `fn skipToZero(...)`
- `fn trailer(...)`
- `fn run(...)`
- `fn storedBlock(...)`
- `fn buildFixedTables(...)`
- `fn readDynamicTables(...)`
- `fn huffmanBlock(...)`

## Functions

### `fn decodeStream(`dest, src, format`)`

Decode one stream of `format` into `dest`; returns the produced byte count.


### `fn inflateRaw(`dest, src`)`

One-shot headerless DEFLATE (RFC 1951) decompression. Mirrors
`std.compress.compress`'s C-backed `inflateRaw` exactly, including its
error mapping: `BufferTooSmall` only for an empty destination with
non-empty input, `DecompressFailed` for malformed, truncated, or
destination-overflowing streams. Trailing bytes after the final block are
ignored, like zlib.


### `fn inflateZlib(`dest, src`)`

One-shot RFC 1950 zlib-stream decompression (header + Adler-32 trailer);
mirrors the C-backed `uncompress` error mapping.


### `fn inflateGzip(`dest, src`)`

One-shot RFC 1952 gzip decompression (header + CRC-32/ISIZE trailer);
mirrors the C-backed `gzipUncompress` error mapping.


## Enums

### `const Format = enum`

- `.Raw`
- `.Zlib`
- `.Gzip`

