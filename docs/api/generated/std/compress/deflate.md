---
title: "std.compress.deflate"
description: "Generated API reference for std.compress.deflate."
sidebar:
  label: "std.compress.deflate"
---

# API Reference: `std.compress.deflate`

Source: `compress/deflate.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Pure-Ara DEFLATE compressor (RFC 1951) with a zlib (RFC 1950) wrapper —
the OLA-611 body port of the vendored C zlib *encode* path, the second
pure-Ara codec body after `std.compress.inflate`.

This module exists **alongside** the C-backed helpers in
`std.compress.compress`; nothing here is wired into the public surface,
and the C zlib stays the production default (OLA-612, and the
"before deletion" clause of the OLA-611 acceptance box). Byte-identical
output with zlib is *not* claimed — OLA-611 only requires spec-valid,
self-consistent streams plus honest ratio/throughput deltas, proven by:
- Ara deflate -> Ara inflate round-trip (`std.compress.inflate`),
- Ara deflate -> C `inflateRaw`/`uncompress` differential acceptance,
see `tests/unit/std/deflate_test.ara`.

Implementation notes:
- Real LZ77 + Huffman coding, not a stored-blocks wrapper: a 3-byte-hash
chained match finder (chain depth and "nice length" scale with the
level), a 32 KiB sliding-window constraint enforced on every match, and
length 3..258 / distance 1..32768 per RFC 1951 3.2.5.
- Token blocks of up to 16384 literals/matches are cost-compared between
stored, fixed-Huffman, and dynamic-Huffman encodings; the cheapest
block type is emitted, dynamic blocks carrying a code-length (clen)
tree with the 16/17/18 repeat codes.
- Huffman code lengths come from a heap-built tree plus DFS depths,
length-limited by frequency rescaling (halving) until every code fits
15 bits (lit/len, dist) or 7 bits (clen); the resulting tables are
always complete codes, so `std.compress.inflate` validates them under
its strict table rules. Degenerate distance trees (zero or one used
code) get zlib-style 1-bit dummies so the table stays complete.
- The final-block bit and an end-of-block code terminate the stream; the
last partial byte is zero-padded, matching what decoders must tolerate.
- `deflateRaw` mirrors the C one-shot's `BufferTooSmall` guard for an
empty destination with non-empty input; unlike C (which surfaces a full
destination as `CompressFailed`), a mid-stream capacity exhaustion
reports `error.BufferTooSmall` and never writes out of bounds.

---

## Structs

### `const BitWriter = struct`

LSB-first bit writer over the destination. Every full byte passes a
capacity check, so a too-small destination yields `BufferTooSmall`
without ever writing out of bounds.


**Fields:**

- `dest`
- `pos`
- `bitbuf`
- `bitcnt`

**Methods:**

- `fn new(...)`
- `fn putBits(...)`

  Emit the low `n` bits of `value` (0 < n <= 16), least significant
  bit first.

- `fn putByte(...)`
- `fn align(...)`

  Byte-align, padding the current partial byte with zero bits (stored
  blocks byte-align their LEN field this way).

- `fn finish(...)`

  Flush the trailing partial byte (zero-padded) at end of stream.


### `const Encoder = struct`

The whole compressor: match finder, token buffer, per-block trees, and
the bit writer. Created per `deflateRaw` call; owns four heap buffers
(freed by `deinit` on every path) and allocates nothing else.


**Fields:**

- `src`
- `w`
- `max_chain`
- `nice_len`
- `head`
- `prev`
- `t_len`
- `t_dist`
- `t_count`
- `block_start`
- `lit_freq`
- `dist_freq`
- `clen_freq`
- `lit_len`
- `dist_len`
- `clen_len`
- `clen_perm`
- `lit_code`
- `dist_code`
- `clen_code`
- `scan_sym`
- `scan_extra`
- `scan_bits`
- `scan_count`

**Methods:**

- `fn init(...)`
- `fn deinit(...)`
- `fn hashAt(...)`
- `fn addLiteral(...)`
- `fn addMatch(...)`
- `fn collectTokens(...)`

  Collect one block of tokens starting at `pos` (greedy longest match,
  hash-chain limited by `max_chain`, early abandon at `nice_len`);
  returns the position after the block.

- `fn pushScan(...)`
- `fn scanInto(...)`

  RLE a code-length run into clen scan symbols (literals 0..15, repeats
  16 + 2 bits, 17 + 3 bits, 18 + 7 bits), RFC 1951 3.2.7.

- `fn lastUsed(...)`

  Last (highest) index + 1 with a non-zero length, floored at `from`;
  scans `len_arr[0..until]`.

- `fn blockHeader(...)`
- `fn emitStoredChunk(...)`
- `fn emitStored(...)`
- `fn emitFixed(...)`
- `fn emitEmptyFinal(...)`
- `fn emitDynamic(...)`
- `fn flushBlock(...)`

  Count frequencies + cost inputs, build the three trees, pick the
  cheapest of stored/fixed/dynamic, and emit one block.

- `fn run(...)`

## Functions

### `fn fixedLength(`sym`)`

RFC 1951 3.2.6 fixed literal/length code length for symbol `sym`.


### `fn fixedCode(`sym`)`

RFC 1951 3.2.6 fixed literal/length code (MSB-first value; reverse before
emitting LSB-first bits).


### `fn reverseBits(`value, n`)`

Reverse the low `n` bits of `value` for LSB-first emission (RFC 1951:
Huffman codes are written starting from the most significant bit, which
the bit-packed stream carries as the low bits first).


### `fn lenIndex(`length`)`

Length code index 0..28 for a match length of 3..258 (symbol 257 + idx).


### `fn distIndex(`dist`)`

Distance code index 0..29 for a distance of 1..32768.


### `fn heapLess(`a, b, node_freq`)`

### `fn heapPop(`heap, len, node_freq`)`

Remove the minimum: caller passes the pre-pop length; the last element
replaces the root and the heap sifts over `len - 1` entries.


### `fn heapPush(`heap, len, node, node_freq`)`

### `fn buildCodeLengths(`freqs, count, max_bits, lens`)`

Build near-optimal, *complete* Huffman code lengths for `freqs[0..count]`
with every code at most `max_bits` long. Symbols with zero frequency get
length 0. The caller guarantees either 0, or at least 2 non-zero symbols
(a one-symbol tree would be incomplete and the table validator rejects
it); the length limit is enforced by halving all non-zero frequencies and
rebuilding — each pass shrinks the frequency range toward uniform, so it
terminates with a balanced tree (ceil(log2(count)) bits).


### `fn genCodes(`lens, count, codes`)`

Canonical codes (bit-reversed, ready for LSB-first emission) from code
lengths. Completeness of `lens` guarantees `next_code` never overflows.


### `fn storedStream(`dest, src`)`

Whole-stream stored blocks (level 0): the DEFLATE framing zlib produces
with `Z_NO_COMPRESSION`.


### `fn chainFor(`level`)`

### `fn niceFor(`level`)`

### `fn deflateRaw(`dest, src, level`)`

One-shot headerless DEFLATE (RFC 1951) compression of `src` into `dest`.
Returns the compressed byte count. Mirrors the C-backed
`std.compress.compress`'s `deflateRaw` contract (`level` 0..9, or -1 for
the default level 6; an invalid level yields `error.CompressFailed`), so
it is a drop-in sibling: the produced streams decode under
`std.compress.inflate`'s `inflateRaw` and under the C `inflateRaw`.
Unlike the C helper — where a too-small destination surfaces as
`CompressFailed` — capacity exhaustion here reports
`error.BufferTooSmall`; nothing is ever written outside `dest`.


### `fn deflateZlib(`dest, src, level`)`

One-shot RFC 1950 zlib stream: 2-byte CMF/FLG header, a `deflateRaw`
body at `level`, and a big-endian Adler-32 trailer (via
`std.hash.adler32`). `dest` must hold `deflateRaw`'s output plus 6
bytes; returns the total byte count. Decodes under the pure-Ara
`inflateZlib` and under the C-backed `uncompress`.


