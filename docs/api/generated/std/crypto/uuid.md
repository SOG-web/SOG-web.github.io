---
title: "std.crypto.uuid"
description: "Generated API reference for std.crypto.uuid."
sidebar:
  label: "std.crypto.uuid"
---

# API Reference: `std.crypto.uuid`

Source: `crypto/uuid.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

UUID (RFC 4122) and ULID helpers.

UUID v4 uses `crypto.fill` (OS entropy), never the PRNG.

---

## Structs

### `const Uuid = struct`

128-bit UUID as 16 raw bytes (network / big-endian layout).


**Fields:**

- `bytes`

### `const Ulid = struct`

128-bit ULID (48-bit timestamp ms + 80-bit randomness).


**Fields:**

- `bytes`

## Functions

### `fn v4(``)`

Generate a random UUID version 4.


### `fn version(`id`)`

### `fn eql(`a, b`)`

### `fn format(`dest, id`)`

Format as `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` (36 bytes) into `dest`.


### `fn writeCanonical(`dest, id`)`

### `fn hexNibble(`c`)`

### `fn parseHexByte(`hi, lo`)`

### `fn parse(`s`)`

Parse canonical `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` (dashes required).


### `fn crockfordEncode(`nibble`)`

### `fn crockfordDecode(`c`)`

### `fn ulidNew(`timestamp_ms`)`

Generate a ULID from `timestamp_ms` and OS entropy for the random half.


### `fn ulidFormat(`dest, id`)`

Format ULID as 26 Crockford Base32 characters into `dest`.


### `fn ulidParse(`s`)`

Parse a 26-character Crockford Base32 ULID.


### `fn ulidEql(`a, b`)`

