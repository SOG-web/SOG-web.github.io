---
title: "std.hash.adler32"
description: "Generated API reference for std.hash.adler32."
sidebar:
  label: "std.hash.adler32"
---

# API Reference: `std.hash.adler32`

Source: `hash/adler32.ara`

Reference generated from typed HIR by `araba doc`.

---

Adler-32 (RFC 1950), the zlib stream check value.

Sums are accumulated in 64-bit integers and reduced modulo 65521 every 5552
bytes (the largest block that cannot overflow the accumulator), which is the
standard zlib formulation.

---

## Structs

### `const Adler32 = struct`

Adler-32 (RFC 1950), the zlib stream check value.

Sums are accumulated in 64-bit integers and reduced modulo 65521 every 5552
bytes (the largest block that cannot overflow the accumulator), which is the
standard zlib formulation.


| Field | Type |
| --- | --- |
| `s1` | `u32` |
| `s2` | `u32` |

## Functions

### `fn init() Adler32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Start a new stream (`adler` of empty input is 1).


### `fn update(self: *Adler32, bytes: []const u8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn finalize(self: *const Adler32) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn hash(bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn adler32(prior: u32, bytes: []const u8) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

`adler32(prior, bytes)` with the zlib calling convention: `prior` is a
previous `adler32`/`Adler32.finalize` result (use `1` to start).


