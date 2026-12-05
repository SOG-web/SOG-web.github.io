---
title: "std.hash.xxhash"
description: "Generated API reference for std.hash.xxhash."
sidebar:
  label: "std.hash.xxhash"
---

# API Reference: `std.hash.xxhash`

Source: `hash/xxhash.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

xxHash (XXH32 and XXH64), a fast non-cryptographic hash
(https://github.com/Cyan4973/xxHash, v0.8.3), reimplemented in pure Ara.

The one-shot functions (`xxHash32`, `xxHash64`) and the streaming hashers
(`XxHash32`, `XxHash64`) follow the reference algorithm byte-for-byte: the
accumulator lanes, the finalize tail, and the avalanche step all match
`XXH32`/`XXH64` in the C library, including the zero-length and seeded
cases. `XxHash64.hash` is the seed-first form used by the other `std.hash`
hashers; the free `xxHash64(bytes, seed)` keeps the historical argument
order for callers of `std.crypto.hash`.

---

## Structs

### `const XxHash64 = struct`

Streaming XXH64 hasher.


**Fields:**

- `total_len`
- `acc`
- `buf`
- `buf_len`

**Methods:**

- `fn init(...)`

  Starts a stream with `seed` (use `0` for the default hash).

- `fn update(...)`
- `fn finalize(...)`
- `fn hash(...)`

  One-shot hash: `init(seed)` + `update(input)` + `finalize`.


### `const XxHash32 = struct`

Streaming XXH32 hasher.


**Fields:**

- `total_len`
- `large_len`
- `acc`
- `buf`
- `buf_len`

**Methods:**

- `fn init(...)`

  Starts a stream with `seed` (use `0` for the default hash).

- `fn update(...)`
- `fn finalize(...)`
- `fn hash(...)`

  One-shot hash: `init(seed)` + `update(input)` + `finalize`.


## Functions

### `fn rotl64(`x, r`)`

### `fn rotl32(`x, r`)`

### `fn read64Le(`data`)`

### `fn read32Le(`data`)`

### `fn copyInto(`dst, src`)`

### `fn xxh64Round(`acc, input`)`

### `fn xxh64MergeRound(`acc, val`)`

### `fn xxh64Avalanche(`hash_in`)`

### `fn xxh64Consume(`acc, data, offset`)`

Absorbs `len` bytes (a multiple of 32, at least one block) into the four
lanes starting at `offset`, returning the index just past the consumed
blocks.


### `fn xxh64Merge(`acc`)`

### `fn xxh64Finalize(`hash_in, tail`)`

Digests the final `len & 31` bytes (`tail`) and avalanches.


### `fn xxHash64(`input, seed`)`

One-shot XXH64. Argument order matches `std.crypto.hash.xxHash64`.


### `fn xxh32Round(`acc, input`)`

### `fn xxh32Avalanche(`hash_in`)`

### `fn xxh32Consume(`acc, data, offset`)`

### `fn xxh32Merge(`acc`)`

### `fn xxh32Finalize(`hash_in, tail`)`

Digests the final `tail.len & 15` bytes and avalanches.


### `fn xxHash32(`input, seed`)`

One-shot XXH32. Argument order matches `std.crypto.hash.xxHash32`.


