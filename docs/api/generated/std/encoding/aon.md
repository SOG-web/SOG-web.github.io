---
title: "std.encoding.aon"
description: "Generated API reference for std.encoding.aon."
sidebar:
  label: "std.encoding.aon"
---

# API Reference: `std.encoding.aon`

Source: `encoding/aon.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

AON literal-data parser and formatter (the `araba.aon` notation).

AON is Araba's native data notation: exactly the restricted literal
grammar the compiler accepts for manifests and `*.aon` files — strings
(single-line, triple-quoted, and raw `r"..."`), unsigned integers
(decimal/`0x`/`0o`/`0b`), booleans, enum literals (`.name`), arrays,
and struct literals (`".{ .field = value, ... }"`), with `//` and
`/* */` comments. There are no floats, negatives, identifiers, or
expressions. `parse` builds an owned `Value` tree (free it with
`deinit`); strings/fields are duplicated through the caller's
allocator. `format` renders the canonical form the compiler's own
literal-data formatter accepts, so formatted output re-parses.

---

## Structs

### `const Field = struct`

One `.name = value` member of a struct literal.


**Fields:**

- `name`
- `value`

### `const Parser = struct`

**Fields:**

- `a`
- `input`
- `pos`

**Methods:**

- `fn skipWs(...)`
- `fn peek(...)`
- `fn peekOr(...)`
- `fn dupRange(...)`
- `fn hexValue(...)`
- `fn appendUtf8(...)`
- `fn decodeContent(...)`
- `fn parseString(...)`
- `fn parseInteger(...)`
- `fn isNameStart(...)`
- `fn isNameChar(...)`
- `fn parseName(...)`
- `fn parseValue(...)`
- `fn parseStruct(...)`
- `fn parseArray(...)`

## Functions

### `fn emptyValues(``)`

### `fn emptyFields(``)`

### `fn freeValues(`a, items, count`)`

### `fn freeFields(`a, fields, count`)`

### `fn parse(`a, input`)`

Parse one AON literal document. The root may be any literal value,
but manifests (and this formatter's output at the top level) use a
struct literal. Trailing non-whitespace/comment data is `Invalid`.


### `fn hexDigit(`nibble`)`

### `fn formatInto(`dest, pos, value`)`

### `fn putByte(`dest, pos, byte`)`

### `fn putText(`dest, pos, text`)`

### `fn format(`dest, value`)`

Format `value` into `dest` in canonical AON form. Returns bytes
written, or `error.BufferTooSmall`.


### `fn formatAlloc(`a, value`)`

Format `value` into a freshly allocated buffer (doubling growth).
Caller frees with `a.free(u8, out)`.


