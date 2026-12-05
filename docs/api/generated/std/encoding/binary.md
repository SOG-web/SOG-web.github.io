---
title: "std.encoding.binary"
description: "Generated API reference for std.encoding.binary."
sidebar:
  label: "std.encoding.binary"
---

# API Reference: `std.encoding.binary`

Source: `encoding/binary.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Big-endian fixed-width codecs over caller-supplied buffers — no allocation.

Free functions take an explicit byte offset into `dest`/`src`; the
`Writer`/`Reader` cursors track that offset for sequential streams. All
values are big-endian and floats are stored as their IEEE-754 bit patterns.
Any operation that would pass the end of the buffer reports
`error.EndOfStream`. Variable-length integers are ULEB128/SLEB128 and
delegate to `std.encoding.leb128`.

---

## Structs

### `const VarInt = struct`

Decoded variable-length integer and the number of bytes consumed.


**Fields:**

- `value`
- `len`

### `const VarIntSigned = struct`

Decoded signed variable-length integer and the number of bytes consumed.


**Fields:**

- `value`
- `len`

### `const Writer = struct`

Sequential big-endian writer over a caller-owned buffer.


**Fields:**

- `output`
- `pos`

**Methods:**

- `fn init(...)`
- `fn remaining(...)`
- `fn putU16(...)`
- `fn putU32(...)`
- `fn putU64(...)`
- `fn putI16(...)`
- `fn putI32(...)`
- `fn putI64(...)`
- `fn putF32(...)`
- `fn putF64(...)`
- `fn putVarInt(...)`
- `fn putVarIntSigned(...)`

### `const Reader = struct`

Sequential big-endian reader over a caller-owned buffer.


**Fields:**

- `input`
- `pos`

**Methods:**

- `fn init(...)`
- `fn remaining(...)`
- `fn getU16(...)`
- `fn getU32(...)`
- `fn getU64(...)`
- `fn getI16(...)`
- `fn getI32(...)`
- `fn getI64(...)`
- `fn getF32(...)`
- `fn getF64(...)`
- `fn getVarInt(...)`
- `fn getVarIntSigned(...)`

## Functions

### `fn hasRoom(`capacity, offset, count`)`

### `fn storeU16(`dest, offset, value`)`

### `fn storeU32(`dest, offset, value`)`

### `fn storeU64(`dest, offset, value`)`

### `fn loadU16(`src, offset`)`

### `fn loadU32(`src, offset`)`

### `fn loadU64(`src, offset`)`

### `fn putU16(`dest, offset, value`)`

Write a big-endian `u16` at `dest[offset..]`.


### `fn putU32(`dest, offset, value`)`

Write a big-endian `u32` at `dest[offset..]`.


### `fn putU64(`dest, offset, value`)`

Write a big-endian `u64` at `dest[offset..]`.


### `fn putI16(`dest, offset, value`)`

Write a signed `i16` as its big-endian two's complement bit pattern.


### `fn putI32(`dest, offset, value`)`

Write a signed `i32` as its big-endian two's complement bit pattern.


### `fn putI64(`dest, offset, value`)`

Write a signed `i64` as its big-endian two's complement bit pattern.


### `fn putF32(`dest, offset, value`)`

Write an `f32` as its big-endian IEEE-754 bit pattern.


### `fn putF64(`dest, offset, value`)`

Write an `f64` as its big-endian IEEE-754 bit pattern.


### `fn getU16(`src, offset`)`

Read a big-endian `u16` from `src[offset..]`.


### `fn getU32(`src, offset`)`

Read a big-endian `u32` from `src[offset..]`.


### `fn getU64(`src, offset`)`

Read a big-endian `u64` from `src[offset..]`.


### `fn getI16(`src, offset`)`

Read a signed `i16` bit pattern from `src[offset..]`.


### `fn getI32(`src, offset`)`

Read a signed `i32` bit pattern from `src[offset..]`.


### `fn getI64(`src, offset`)`

Read a signed `i64` bit pattern from `src[offset..]`.


### `fn getF32(`src, offset`)`

Read an `f32` bit pattern from `src[offset..]`.


### `fn getF64(`src, offset`)`

Read an `f64` bit pattern from `src[offset..]`.


### `fn putVarInt(`dest, offset, value`)`

Write a ULEB128 variable-length integer at `dest[offset..]` and return the
bytes written. A malformed value cannot occur here; a truncated destination
reports `error.EndOfStream`.


### `fn putVarIntSigned(`dest, offset, value`)`

Write an SLEB128 variable-length integer at `dest[offset..]`.


### `fn getVarInt(`src, offset`)`

Read a ULEB128 variable-length integer from `src[offset..]`. Truncated and
over-wide encodings both report `error.EndOfStream`.


### `fn getVarIntSigned(`src, offset`)`

Read an SLEB128 variable-length integer from `src[offset..]`.


