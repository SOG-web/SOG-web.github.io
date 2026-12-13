---
title: "std.encoding.ascii85"
description: "Generated API reference for std.encoding.ascii85."
sidebar:
  label: "std.encoding.ascii85"
---

# API Reference: `std.encoding.ascii85`

Source: `encoding/ascii85.ara`

Reference generated from typed HIR by `araba doc`.

---

Ascii85 (Adobe) encoding over caller buffers — no allocation.

Groups of 4 bytes become 5 characters in `'!'`..`'u'`; a trailing short
group of `n` bytes becomes `n + 1` characters. A group of four zero bytes
encodes as the single character `'z'` (and `'z'` is rejected inside a
group, per the Adobe spec). Decoding ignores whitespace, accepts the
`z` shorthand and short final groups, and rejects values above
`u32` max, characters outside `'!'`..`'u'`, and a one-character final
group. Optional `<~` / `~>` framing is *not* handled — pass the bare body.

---

## Functions

### `fn encodedLen(src_len: usize) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Bytes needed to Ascii85-encode `src_len` bytes (accounting for `z`).


### `fn encode(dest: []u8, src: []const u8) Ascii85Error!usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Ascii85-encodes `src` into `dest`. Returns bytes written, or
`error.BufferTooSmall` (nothing is written past `dest.len`).


### `fn skipSpace(src: []const u8, pos: *usize) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn decodedLen(src: []const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Decoded byte count for Ascii85 `src` (whitespace ignored), or `null` on
invalid input — use `decode` to learn which error occurred.


### `fn decode(dest: []u8, src: []const u8) Ascii85Error!usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Decodes Ascii85 `src` into `dest`. Returns bytes written.


## Error Sets

### `const Ascii85Error = error`

- `Invalid`
- `BufferTooSmall`

