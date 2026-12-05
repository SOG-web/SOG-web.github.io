---
title: "std.text.string"
description: "Generated API reference for std.text.string."
sidebar:
  label: "std.text.string"
---

# API Reference: `std.text.string`

Source: `text/string.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Native owned UTF-8 text and C-string resources.

Language builtins `str`, `CStr`, and `char` are the borrowed/value side.
This module owns the allocating `String` / `CString` resources and
`StringBuilder`. Byte buffers remain `std.mem.bytes`.

---

## Structs

### `const String = struct`

Owned UTF-8 text. Move-only; mutation preserves validity at public points.


**Fields:**

- `bytes`
- `length`
- `capacity`
- `allocator`

**Methods:**

- `fn init(...)`
- `fn withCapacity(...)`
- `fn from(...)`
- `fn fromBytes(...)`
- `fn fromBytesLossy(...)`
- `fn lenBytes(...)`
- `fn capacityOf(...)`
- `fn isEmpty(...)`
- `fn asStr(...)`
- `fn asBytes(...)`
- `fn reserve(...)`
- `fn append(...)`
- `fn appendBytes(...)`
- `fn appendChar(...)`
- `fn truncate(...)`
- `fn clear(...)`
- `fn clone(...)`
- `fn deinit(...)`

### `const StringBuilder = struct`

Incremental UTF-8 builder finishing into `String`.


**Fields:**

- `inner`

**Methods:**

- `fn init(...)`
- `fn deinit(...)`
- `fn append(...)`
- `fn appendBytes(...)`
- `fn appendChar(...)`
- `fn finish(...)`

### `const CString = struct`

Owned NUL-terminated C string with no interior NUL.


**Fields:**

- `bytes`
- `length`
- `capacity`
- `allocator`

**Methods:**

- `fn from(...)`
- `fn asCStr(...)`
- `fn asBytes(...)`
- `fn deinit(...)`

