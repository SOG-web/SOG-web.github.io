---
title: "std.encoding.base64"
description: "Generated API reference for std.encoding.base64."
sidebar:
  label: "std.encoding.base64"
---

# API Reference: `std.encoding.base64`

Source: `encoding/base64.ara`

Reference generated from typed HIR by `araba doc`.

---

Base64 encoding/decoding (RFC 4648) over caller-supplied buffers — no
allocation. `encode`/`decode` use the standard alphabet (`+`/`/`);
`encodeUrl`/`decodeUrl` use the URL-safe alphabet (`-`/`_`). Both pad
with `=` to a multiple of 4 output characters.

---

## Functions

### `fn stdAlphabet() [:0]const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Base64 encoding/decoding (RFC 4648) over caller-supplied buffers — no
allocation. `encode`/`decode` use the standard alphabet (`+`/`/`);
`encodeUrl`/`decodeUrl` use the URL-safe alphabet (`-`/`_`). Both pad
with `=` to a multiple of 4 output characters.


### `fn urlAlphabet() [:0]const u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn valueInAlphabet(alpha: [:0]const u8, c: u8) ?u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn encodedLen(src_len: usize) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Bytes needed to base64-encode `src_len` bytes (including padding).


### `fn encodeCore(dest: []u8, src: []const u8, alpha: [:0]const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn decodeCore(dest: []u8, src: []const u8, alpha: [:0]const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn encode(dest: []u8, src: []const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Standard-alphabet encode. Returns bytes written, or `null` if `dest` is
smaller than `encodedLen(src.len)`.


### `fn decode(dest: []u8, src: []const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Standard-alphabet decode. Returns bytes written, or `null` on malformed
input (wrong length, invalid character, misplaced padding) or an
undersized `dest`.


### `fn encodeUrl(dest: []u8, src: []const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

URL-safe-alphabet (`-`/`_`) encode.


### `fn decodeUrl(dest: []u8, src: []const u8) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

URL-safe-alphabet (`-`/`_`) decode.


