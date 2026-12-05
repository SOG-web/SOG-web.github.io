---
title: "std.hash.murmur"
description: "Generated API reference for std.hash.murmur."
sidebar:
  label: "std.hash.murmur"
---

# API Reference: `std.hash.murmur`

Source: `hash/murmur.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

MurmurHash3 x86 32-bit (https://github.com/aappleby/smhasher).

`hash` uses the reference default seed `0xC70F6907`, matching Zig's
`std.hash.Murmur3_32`; use `hashWithSeed` to vary it. `hashUint32`/
`hashUint64` hash a fixed-width value without byte-slicing it.

---

## Structs

### `const Murmur3_32 = struct`

**Methods:**

- `fn hash(...)`
- `fn hashWithSeed(...)`
- `fn hashUint32(...)`
- `fn hashUint32WithSeed(...)`
- `fn hashUint64(...)`
- `fn hashUint64WithSeed(...)`

## Functions

### `fn rotl32(`x, r`)`

### `fn readU32Le(`data`)`

### `fn finalize32(`h1, len`)`

