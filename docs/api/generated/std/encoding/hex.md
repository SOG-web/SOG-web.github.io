---
title: "std.encoding.hex"
description: "Generated API reference for std.encoding.hex."
sidebar:
  label: "std.encoding.hex"
---

# API Reference: `std.encoding.hex`

Source: `encoding/hex.ara`

Reference generated from typed HIR by `araba doc`.

---

Hex encoding/decoding over caller-supplied buffers — no allocation.

---

## Functions

### `fn hexDigit(nibble: u8) u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Hex encoding/decoding over caller-supplied buffers — no allocation.


### `fn hexValue(c: u8) ?u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn encodedLen(src_len: usize) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Bytes needed to hex-encode `src_len` bytes.


### `fn encode(dest: []u8, src: []const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Lowercase-hex-encodes `src` into `dest`. Returns bytes written, or `null`
if `dest` is smaller than `encodedLen(src.len)`.


### `fn decode(dest: []u8, src: []const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Decodes hex text `src` (either case) into `dest`. Returns bytes written,
or `null` on an odd length, a non-hex character, or an undersized `dest`.


