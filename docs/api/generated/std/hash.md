---
title: "std.hash"
description: "Generated API reference for std.hash."
sidebar:
  label: "std.hash"
---

# API Reference: `std.hash`

Source: `hash/mod.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Non-cryptographic checksums and hashes (Zig `std.hash` analogue).

- `crc`: CRC-32 (IEEE, zlib/zip), CRC-32C (Castagnoli), CRC-64/XZ, CRC-64/ECMA-182.
- `adler32`: zlib Adler-32.
- `fnv`: FNV-1 and FNV-1a, 32- and 64-bit.
- `wyhash`: Wyhash final, one-shot and streaming.
- `xxhash`: xxHash XXH32/XXH64, one-shot and streaming.
- `murmur`: MurmurHash3 x86 32-bit.

Every hasher exposes the same streaming shape:
`init()` -> `update(bytes)` (repeatable) -> `finalize()`, plus a one-shot
`hash(...)` convenience. States are value structs; they may be copied
mid-stream to fork a computation.

---

## Submodules

- [`std.hash.adler32`](/docs/api/generated/std/hash/adler32)
- [`std.hash.crc`](/docs/api/generated/std/hash/crc)
- [`std.hash.fnv`](/docs/api/generated/std/hash/fnv)
- [`std.hash.murmur`](/docs/api/generated/std/hash/murmur)
- [`std.hash.siphash`](/docs/api/generated/std/hash/siphash)
- [`std.hash.wyhash`](/docs/api/generated/std/hash/wyhash)
- [`std.hash.xxhash`](/docs/api/generated/std/hash/xxhash)

