---
title: "std.encoding.protobuf"
description: "Generated API reference for std.encoding.protobuf."
sidebar:
  label: "std.encoding.protobuf"
---

# API Reference: `std.encoding.protobuf`

Source: `encoding/protobuf.ara`

Reference generated from typed HIR by `araba doc`.

---

Protobuf wire-format primitives (RFC-style varint/tag codec).

This is the low-level layer a generated or hand-written message codec is
built on: `Iterator` walks fields of a message buffer yielding the field
number, wire type, and payload (a borrowed slice for length-delimited
fields, a varint/fixed value otherwise). Groups are rejected — modern
schemas do not use them. Everything is bounds-checked; malformed input
yields `error.Invalid` instead of reading past the buffer.

---

## Structs

### `const Field = struct`

One decoded field. Exactly one payload member is meaningful, selected by
`wire`: `u64` for Varint, bytes for Len, `f64_bits`/`f32_bits` storage
for I64/I32 (read them with `getF64`/`getF32`).


| Field | Type |
| --- | --- |
| `number` | `u32` |
| `wire` | `Wire` |
| `varint` | `u64` |
| `bytes` | `[]const u8` |
| `fixed` | `u64` |

### `const Iterator = struct`

Field-walking iterator over one message buffer.


| Field | Type |
| --- | --- |
| `src` | `[]const u8` |
| `pos` | `usize` |

## Functions

### `fn init(src: []const u8) Iterator`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn next(self: *Iterator) ProtoError!?Field`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Next field, or `null` at end of buffer. `bytes` borrows `src`.


### `fn putVarint(dest: []u8, offset: usize, value: u64) ProtoError!usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Encodes `value` as an unsigned LEB128 varint into `dest` at `offset`.
Returns the number of bytes written.


### `fn putTag(dest: []u8, offset: usize, number: u32, wire: Wire) ProtoError!usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Encodes a field tag: `(number << 3) | wire_type`.


### `fn tag(number: u32, wire: Wire) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Tag varint value for `number`/`wire` (pair with `putVarint`).


### `fn wireBits(wire: Wire) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn wireFromBits(bits: u64) ProtoError!Wire`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn getVarint(src: []const u8, pos: *usize) ProtoError!u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Reads one unsigned varint from `src` at `pos` (advanced past it). At most
10 bytes, and the 10th must contribute only bit 0 (u64 range).


### `fn zigzagDecode(value: u64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Zigzag-decodes a sint32/sint64 varint payload.


### `fn zigzagEncode(value: i64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Zigzag-encodes a signed value into its varint payload bits.


## Enums

### `const Wire = enum`

- `.Varint`
- `.I64`
- `.Len`
- `.SGroup`
- `.EGroup`
- `.I32`

## Error Sets

### `const ProtoError = error`

- `Invalid`
- `Truncated`
- `BufferTooSmall`

