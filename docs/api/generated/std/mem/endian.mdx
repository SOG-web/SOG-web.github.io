---
title: "std.mem.endian"
description: "Generated API reference for std.mem.endian."
sidebar:
  label: "std.mem.endian"
---

# API Reference: `std.mem.endian`

Source: `mem/endian.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Endian-aware integer load/store over byte slices — no allocation, no
multi-byte loads (only `u8` indexing), so there is no alignment UB.

## Model

Every codec borrows the caller's `[]u8`/`[]const u8` and either reads from
or mutates it; nothing allocates and nothing is owned. Reads return `null`
when the buffer is too short; writes return the byte count, or `null` when
the buffer is too short. `Cursor` tracks a position through a buffer using
one configured `ByteOrder` and advances only on success.

## Example

A complete program that writes and reads a little-endian `u32`, then uses
a big-endian `Cursor`. Exit code `0`.

```ara
const endian = @import("std.mem.endian");

fn main() u8 {
var buffer: [8]u8 = [0];
_ = endian.writeU32Le(buffer[0..4], 0x11223344) orelse return 1;
if ((endian.readU32Le(buffer[0..4]) orelse 0) != 0x11223344) return 2;
var cursor = endian.Cursor.new(buffer[0..], .Big);
_ = cursor.writeU16(0x1234) orelse return 3;
return 0;
}
```

## Selecting an order

`ByteOrder`'s `Little` means least-significant byte first; `Big` means
most-significant byte first (network order). The value is passed explicitly
to the free codecs and stored on a `Cursor`.

---

## Structs

### `const Cursor = struct`

Slice-advancing cursor for sequential reads/writes.


**Fields:**

- `data`
- `index`
- `order`

**Methods:**

- `fn new(...)`

  Create a cursor over `data` positioned at offset 0, using `order` for
  every subsequent read/write. Borrows `data` mutably for the cursor's
  lifetime; no copy.

- `fn remaining(...)`

  Number of bytes between the cursor position and the end of `data`
  (0 once the cursor is at or past the end).

- `fn readU16(...)`

  Read a `u16` in the cursor's configured byte order, advancing the
  cursor by 2 bytes. Returns `null` (without advancing) when fewer than 2
  bytes remain.

- `fn writeU16(...)`

  Write `value` as a `u16` in the cursor's configured byte order,
  advancing the cursor by 2 bytes. Returns 2, or `null` (without
  advancing) when fewer than 2 bytes remain.

- `fn readU32(...)`

  Read a `u32` in the cursor's configured byte order, advancing the
  cursor by 4 bytes. Returns `null` (without advancing) when fewer than 4
  bytes remain.

- `fn writeU32(...)`

  Write `value` as a `u32` in the cursor's configured byte order,
  advancing the cursor by 4 bytes. Returns 4, or `null` (without
  advancing) when fewer than 4 bytes remain.

- `fn readU64(...)`

  Read a `u64` in the cursor's configured byte order, advancing the
  cursor by 8 bytes. Returns `null` (without advancing) when fewer than 8
  bytes remain.

- `fn writeU64(...)`

  Write `value` as a `u64` in the cursor's configured byte order,
  advancing the cursor by 8 bytes. Returns 8, or `null` (without
  advancing) when fewer than 8 bytes remain.

- `fn readI8(...)`

  Read a `i8` in the cursor's configured byte order, advancing the
  cursor by 1 byte. Returns `null` (without advancing) when fewer than 1
  bytes remain.

- `fn writeI8(...)`

  Write `value` as a `i8` in the cursor's configured byte order,
  advancing the cursor by 1 byte. Returns 1, or `null` (without
  advancing) when fewer than 1 bytes remain.

- `fn readI16(...)`

  Read a `i16` in the cursor's configured byte order, advancing the
  cursor by 2 bytes. Returns `null` (without advancing) when fewer than 2
  bytes remain.

- `fn writeI16(...)`

  Write `value` as a `i16` in the cursor's configured byte order,
  advancing the cursor by 2 bytes. Returns 2, or `null` (without
  advancing) when fewer than 2 bytes remain.

- `fn readI32(...)`

  Read a `i32` in the cursor's configured byte order, advancing the
  cursor by 4 bytes. Returns `null` (without advancing) when fewer than 4
  bytes remain.

- `fn writeI32(...)`

  Write `value` as a `i32` in the cursor's configured byte order,
  advancing the cursor by 4 bytes. Returns 4, or `null` (without
  advancing) when fewer than 4 bytes remain.

- `fn readI64(...)`

  Read a `i64` in the cursor's configured byte order, advancing the
  cursor by 8 bytes. Returns `null` (without advancing) when fewer than 8
  bytes remain.

- `fn writeI64(...)`

  Write `value` as a `i64` in the cursor's configured byte order,
  advancing the cursor by 8 bytes. Returns 8, or `null` (without
  advancing) when fewer than 8 bytes remain.

- `fn readU128(...)`

  Read a `u128` in the cursor's configured byte order, advancing the
  cursor by 16 bytes. Returns `null` (without advancing) when fewer than 16
  bytes remain.

- `fn writeU128(...)`

  Write `value` as a `u128` in the cursor's configured byte order,
  advancing the cursor by 16 bytes. Returns 16, or `null` (without
  advancing) when fewer than 16 bytes remain.

- `fn readI128(...)`

  Read a `i128` in the cursor's configured byte order, advancing the
  cursor by 16 bytes. Returns `null` (without advancing) when fewer than 16
  bytes remain.

- `fn writeI128(...)`

  Write `value` as a `i128` in the cursor's configured byte order,
  advancing the cursor by 16 bytes. Returns 16, or `null` (without
  advancing) when fewer than 16 bytes remain.

- `fn readF32(...)`

  Read four bytes and reinterpret them as an IEEE-754 single.

- `fn writeF32(...)`

  Write `value` as a `f32` in the cursor's configured byte order,
  advancing the cursor by 4 bytes. Returns 4, or `null` (without
  advancing) when fewer than 4 bytes remain.

- `fn readF64(...)`

  Read eight bytes and reinterpret them as an IEEE-754 double.

- `fn writeF64(...)`

  Write `value` as a `f64` in the cursor's configured byte order,
  advancing the cursor by 8 bytes. Returns 8, or `null` (without
  advancing) when fewer than 8 bytes remain.

- `fn readBytes(...)`

  Borrow the next `count` bytes as a mutable slice, advancing the
  cursor. Returns null (without advancing) when fewer remain.

- `fn writeBytes(...)`

  Copy `bytes` into the buffer, advancing the cursor. Returns the byte
  count, or null (without advancing) when they do not fit.


## Functions

### `fn readInt(`bytes, order`)`

Read an integer of type `T` (any integer type up to 16 bytes) from
`bytes` in `order`. Returns null when `bytes` is shorter than
`@sizeOf(T)`. Bytes are assembled with shifts, so `bytes` needs no
particular alignment:

```ara
const value = endian.readInt(u32, bytes, .Big) orelse return null;
```


### `fn writeInt(`dest, value, order`)`

Write `value` (any integer type up to 16 bytes) into `dest` in `order`.
Returns the number of bytes written, or null when `dest` is shorter than
`@sizeOf(T)`.


### `fn byteSwap(`x`)`

Reverse the byte order of an integer (identity for one-byte types).
Thin alias over the compiler `@byteSwap` builtin.


### `fn readF32Le(`buf`)`

IEEE-754 single-precision bit codec (little endian).


### `fn readF32Be(`buf`)`

IEEE-754 single-precision bit codec (big endian).


### `fn writeF32Le(`buf, value`)`

Write `value` as an IEEE-754 single in little-endian bit order into
`buf`'s first 4 bytes. Returns 4, or `null` when `buf` is shorter than
4 bytes. Mutates `buf`; no allocation.


### `fn writeF32Be(`buf, value`)`

Write `value` as an IEEE-754 single in big-endian bit order into
`buf`'s first 4 bytes. Returns 4, or `null` when `buf` is shorter than
4 bytes. Mutates `buf`; no allocation.


### `fn readF64Le(`buf`)`

IEEE-754 double-precision bit codec (little endian).


### `fn readF64Be(`buf`)`

IEEE-754 double-precision bit codec (big endian).


### `fn writeF64Le(`buf, value`)`

Write `value` as an IEEE-754 double in little-endian bit order into
`buf`'s first 8 bytes. Returns 8, or `null` when `buf` is shorter than
8 bytes. Mutates `buf`; no allocation.


### `fn writeF64Be(`buf, value`)`

Write `value` as an IEEE-754 double in big-endian bit order into
`buf`'s first 8 bytes. Returns 8, or `null` when `buf` is shorter than
8 bytes. Mutates `buf`; no allocation.


### `fn readU16Le(`buf`)`

Read a little-endian `u16` from the first 2 bytes of `buf`.
Returns `null` when `buf` is shorter than 2 bytes. Borrows `buf`; no allocation.


### `fn readU16Be(`buf`)`

Read a big-endian `u16` from the first 2 bytes of `buf`.
Returns `null` when `buf` is shorter than 2 bytes. Borrows `buf`; no allocation.


### `fn writeU16Le(`buf, value`)`

Write `value` as a little-endian `u16` into the first
2 bytes of `buf`. Returns 2, or `null` when `buf` is shorter than 2
bytes. Mutates `buf`; no allocation.


### `fn writeU16Be(`buf, value`)`

Write `value` as a big-endian `u16` into the first
2 bytes of `buf`. Returns 2, or `null` when `buf` is shorter than 2
bytes. Mutates `buf`; no allocation.


### `fn readU32Le(`buf`)`

Read a little-endian `u32` from the first 4 bytes of `buf`.
Returns `null` when `buf` is shorter than 4 bytes. Borrows `buf`; no allocation.


### `fn readU32Be(`buf`)`

Read a big-endian `u32` from the first 4 bytes of `buf`.
Returns `null` when `buf` is shorter than 4 bytes. Borrows `buf`; no allocation.


### `fn writeU32Le(`buf, value`)`

Write `value` as a little-endian `u32` into the first
4 bytes of `buf`. Returns 4, or `null` when `buf` is shorter than 4
bytes. Mutates `buf`; no allocation.


### `fn writeU32Be(`buf, value`)`

Write `value` as a big-endian `u32` into the first
4 bytes of `buf`. Returns 4, or `null` when `buf` is shorter than 4
bytes. Mutates `buf`; no allocation.


### `fn readU64Le(`buf`)`

Read a little-endian `u64` from the first 8 bytes of `buf`.
Returns `null` when `buf` is shorter than 8 bytes. Borrows `buf`; no allocation.


### `fn readU64Be(`buf`)`

Read a big-endian `u64` from the first 8 bytes of `buf`.
Returns `null` when `buf` is shorter than 8 bytes. Borrows `buf`; no allocation.


### `fn writeU64Le(`buf, value`)`

Write `value` as a little-endian `u64` into the first
8 bytes of `buf`. Returns 8, or `null` when `buf` is shorter than 8
bytes. Mutates `buf`; no allocation.


### `fn writeU64Be(`buf, value`)`

Write `value` as a big-endian `u64` into the first
8 bytes of `buf`. Returns 8, or `null` when `buf` is shorter than 8
bytes. Mutates `buf`; no allocation.


### `fn readI16Le(`buf`)`

Read a little-endian `i16` from the first 2 bytes of `buf`.
Returns `null` when `buf` is shorter than 2 bytes. Borrows `buf`; no allocation.


### `fn readI16Be(`buf`)`

Read a big-endian `i16` from the first 2 bytes of `buf`.
Returns `null` when `buf` is shorter than 2 bytes. Borrows `buf`; no allocation.


### `fn writeI16Le(`buf, value`)`

Write `value` as a little-endian `i16` into the first
2 bytes of `buf`. Returns 2, or `null` when `buf` is shorter than 2
bytes. Mutates `buf`; no allocation.


### `fn writeI16Be(`buf, value`)`

Write `value` as a big-endian `i16` into the first
2 bytes of `buf`. Returns 2, or `null` when `buf` is shorter than 2
bytes. Mutates `buf`; no allocation.


### `fn readI32Le(`buf`)`

Read a little-endian `i32` from the first 4 bytes of `buf`.
Returns `null` when `buf` is shorter than 4 bytes. Borrows `buf`; no allocation.


### `fn readI32Be(`buf`)`

Read a big-endian `i32` from the first 4 bytes of `buf`.
Returns `null` when `buf` is shorter than 4 bytes. Borrows `buf`; no allocation.


### `fn writeI32Le(`buf, value`)`

Write `value` as a little-endian `i32` into the first
4 bytes of `buf`. Returns 4, or `null` when `buf` is shorter than 4
bytes. Mutates `buf`; no allocation.


### `fn writeI32Be(`buf, value`)`

Write `value` as a big-endian `i32` into the first
4 bytes of `buf`. Returns 4, or `null` when `buf` is shorter than 4
bytes. Mutates `buf`; no allocation.


### `fn readI64Le(`buf`)`

Read a little-endian `i64` from the first 8 bytes of `buf`.
Returns `null` when `buf` is shorter than 8 bytes. Borrows `buf`; no allocation.


### `fn readI64Be(`buf`)`

Read a big-endian `i64` from the first 8 bytes of `buf`.
Returns `null` when `buf` is shorter than 8 bytes. Borrows `buf`; no allocation.


### `fn writeI64Le(`buf, value`)`

Write `value` as a little-endian `i64` into the first
8 bytes of `buf`. Returns 8, or `null` when `buf` is shorter than 8
bytes. Mutates `buf`; no allocation.


### `fn writeI64Be(`buf, value`)`

Write `value` as a big-endian `i64` into the first
8 bytes of `buf`. Returns 8, or `null` when `buf` is shorter than 8
bytes. Mutates `buf`; no allocation.


### `fn readU128Le(`buf`)`

Read a little-endian `u128` from the first 16 bytes of `buf`.
Returns `null` when `buf` is shorter than 16 bytes. Borrows `buf`; no allocation.


### `fn readU128Be(`buf`)`

Read a big-endian `u128` from the first 16 bytes of `buf`.
Returns `null` when `buf` is shorter than 16 bytes. Borrows `buf`; no allocation.


### `fn writeU128Le(`buf, value`)`

Write `value` as a little-endian `u128` into the first
16 bytes of `buf`. Returns 16, or `null` when `buf` is shorter than 16
bytes. Mutates `buf`; no allocation.


### `fn writeU128Be(`buf, value`)`

Write `value` as a big-endian `u128` into the first
16 bytes of `buf`. Returns 16, or `null` when `buf` is shorter than 16
bytes. Mutates `buf`; no allocation.


### `fn readI128Le(`buf`)`

Read a little-endian `i128` from the first 16 bytes of `buf`.
Returns `null` when `buf` is shorter than 16 bytes. Borrows `buf`; no allocation.


### `fn readI128Be(`buf`)`

Read a big-endian `i128` from the first 16 bytes of `buf`.
Returns `null` when `buf` is shorter than 16 bytes. Borrows `buf`; no allocation.


### `fn writeI128Le(`buf, value`)`

Write `value` as a little-endian `i128` into the first
16 bytes of `buf`. Returns 16, or `null` when `buf` is shorter than 16
bytes. Mutates `buf`; no allocation.


### `fn writeI128Be(`buf, value`)`

Write `value` as a big-endian `i128` into the first
16 bytes of `buf`. Returns 16, or `null` when `buf` is shorter than 16
bytes. Mutates `buf`; no allocation.


### `fn cursorRead(`cursor`)`

### `fn cursorWrite(`cursor, value`)`

## Enums

### `const ByteOrder = enum`

- `.Little`
- `.Big`

