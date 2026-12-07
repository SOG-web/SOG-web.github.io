---
title: "std.collections.iter"
description: "Generated API reference for std.collections.iter."
sidebar:
  label: "std.collections.iter"
---

# API Reference: `std.collections.iter`

Source: `collections/iter.ara`

Reference generated from typed HIR by `araba doc`.

---

Iterator protocol and adapters.

Adapters are lazy structs with `next` + `into_iterator` so they work with
`for`. Closures or function values are passed as the transform/predicate
generic `F` (same pattern as `tests/bootstrap/closures.ara`).

---

## Structs

### `const RangeIter = struct`

| Field | Type |
| --- | --- |
| `current` | `usize` |
| `end` | `usize` |
| `inclusive` | `bool` |

## Interfaces

### `const Iterator = interface`

### `const IntoIterator = interface`

## Impls

- `impl Iterator for RangeIter`
- `impl IntoIterator for RangeIter`
- `impl Iterator for SliceIter(T: type)` (`T`)
- `impl IntoIterator for SliceIter(T: type)` (`T`)
- `impl Iterator for MapIter(I: type, F: type, U: type)` (`I, F, U`)
- `impl IntoIterator for MapIter(I: type, F: type, U: type)` (`I, F, U`)
- `impl Iterator for FilterIter(I: type, F: type, T: type)` (`I, F, T`)
- `impl IntoIterator for FilterIter(I: type, F: type, T: type)` (`I, F, T`)
- `impl Iterator for EnumerateIter(I: type, T: type)` (`I, T`)
- `impl IntoIterator for EnumerateIter(I: type, T: type)` (`I, T`)
- `impl Iterator for TakeIter(I: type, T: type)` (`I, T`)
- `impl IntoIterator for TakeIter(I: type, T: type)` (`I, T`)
- `impl Iterator for SkipIter(I: type, T: type)` (`I, T`)
- `impl IntoIterator for SkipIter(I: type, T: type)` (`I, T`)
- `impl Iterator for ZipIter(A: type, B: type, T: type, U: type)` (`A, B, T, U`)
- `impl IntoIterator for ZipIter(A: type, B: type, T: type, U: type)` (`A, B, T, U`)

## Functions

### `fn next(self: *RangeIter) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn into_iterator(self: *const RangeIter) RangeIter`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn range(start: usize, end: usize) RangeIter`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn range_inclusive(start: usize, end: usize) RangeIter`

**Declared effects:** unannotated

**Inferred effects:** `pure`

## Generic Templates

### `const SliceIter = struct`

**Generics:** `T`

| Field | Type |
| --- | --- |
| `data` | `T` |
| `index` | `usize` |

### `const MapIter = struct`

**Generics:** `I, F, U`

| Field | Type |
| --- | --- |
| `inner` | `I` |
| `f` | `F` |

### `const FilterIter = struct`

**Generics:** `I, F, T`

| Field | Type |
| --- | --- |
| `inner` | `I` |
| `pred` | `F` |

### `const Enumerated = struct`

**Generics:** `T`

| Field | Type |
| --- | --- |
| `index` | `usize` |
| `item` | `T` |

### `const EnumerateIter = struct`

**Generics:** `I, T`

| Field | Type |
| --- | --- |
| `inner` | `I` |
| `index` | `usize` |

### `const TakeIter = struct`

**Generics:** `I, T`

| Field | Type |
| --- | --- |
| `inner` | `I` |
| `remaining` | `usize` |

### `const SkipIter = struct`

**Generics:** `I, T`

| Field | Type |
| --- | --- |
| `inner` | `I` |
| `remaining` | `usize` |

### `const Pair = struct`

**Generics:** `T, U`

| Field | Type |
| --- | --- |
| `left` | `T` |
| `right` | `U` |

### `const ZipIter = struct`

**Generics:** `A, B, T, U`

| Field | Type |
| --- | --- |
| `left` | `A` |
| `right` | `B` |

### `fn slice(data: T) SliceIter(T)`

**Generics:** `T`

### `fn map(inner: I, f: fn(T: type) U) MapIter(I, fn(T) U, U)`

**Generics:** `I, T, U`

### `fn filter(inner: I, pred: fn(T: type) bool) FilterIter(I, fn(T) bool, T)`

**Generics:** `I, T`

### `fn enumerate(inner: I) EnumerateIter(I, T: type)`

**Generics:** `I, T`

### `fn take(inner: I, n: usize) TakeIter(I, T: type)`

**Generics:** `I, T`

### `fn skip(inner: I, n: usize) SkipIter(I, T: type)`

**Generics:** `I, T`

### `fn zip(left: A, right: B) ZipIter(A, B, T: type, U: type)`

**Generics:** `A, B, T, U`

### `fn count(inner: I) usize`

**Generics:** `I`

### `fn fold(inner: I, initial: Acc, f: fn(Acc, T: type) Acc) Acc`

**Generics:** `I, Acc, T`

### `fn any(inner: I, pred: fn(T: type) bool) bool`

**Generics:** `I, T`

### `fn all(inner: I, pred: fn(T: type) bool) bool`

**Generics:** `I, T`

### `fn find(inner: I, pred: fn(T: type) bool) T`

**Generics:** `I, T`

### `fn collect(inner: I, out: T) usize`

**Generics:** `I, T`

Drain `inner` into `out` (capacity-limited). Returns count written.


