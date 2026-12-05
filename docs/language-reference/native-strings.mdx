---
title: Native Strings
description: Ara 1.0 text, bytes, ownership, and C-string types — str, String, char, CStr, and CString.
sidebar:
  label: Native Strings
  icon: type
  order: 8
---

# Native Strings

Ara distinguishes **text**, **bytes**, **ownership**, and **C-string**
representation. This page is the language contract for those types.

## Type matrix

| Type | Ownership | Invariant | Notes |
| --- | --- | --- | --- |
| `str` | Borrowed view | Valid UTF-8 | Immutable fat `{ptr,len}`; may contain `U+0000` |
| `String` | Owned resource | Valid UTF-8 | Explicit allocator; fallible growth |
| `[]const u8` / `[]u8` | Borrowed view | Arbitrary bytes | Existing slice rules |
| `OwnedBytes` | Owned resource | Arbitrary bytes | `std.mem.bytes` |
| `CStr` | Borrowed view | NUL-terminated, no interior NUL | Need not be UTF-8 |
| `CString` | Owned resource | NUL-terminated, no interior NUL | Explicit allocator |
| `char` | Value | One Unicode scalar | 32-bit; not C `char` |

## Contextual literals

A `"..."` literal uses its **expected type** when a declaration, parameter,
return type, or field already determines the representation:

```ara
const text: str = "hello";
const bytes: []const u8 = "hello";
const terminated: [:0]const u8 = "hello";
const c_name: CStr = "hello";
```

With no expected type, the default is `str`. Contextual typing never
allocates. Implicit conversion to `String` or `CString` is rejected:

```ara
const bad: String = "nope"; // error — use try String.from(allocator, "...")
```

`[]u8` is also rejected for a bare literal: a mutable view needs an owner.

## Character literals

`'…'` defaults to `char`. An expected `u8` accepts exactly one representable
byte without requiring a `b'…'` prefix. Non-ASCII scalars such as `'λ'` do
not silently become one byte.

## Indexing

Integer indexing of `str` is rejected. Choose bytes, codepoints, or
graphemes explicitly:

```ara
const byte = text.asBytes()[2];
```

## Standard library

Owned algorithms live in `std.text.string` (`String`, `StringBuilder`,
`CString`). The legacy `text.str.Str` validated helper is limited to borrowed
sentinel-slice APIs that still use that representation; it owns no storage and
is not an alternative to native `str` for new text APIs. Full text-domain
migration remains tracked by OLA-459.

## Concurrency

`str` / `CStr` follow owner/static provenance and `Sync`. `String` /
`CString` are transferable when constructed with a Sync-capable allocator.
