---
title: "std.collections.cmp"
description: "Generated API reference for std.collections.cmp."
sidebar:
  label: "std.collections.cmp"
---

# API Reference: `std.collections.cmp`

Source: `collections/cmp.ara`

Reference generated from typed HIR by `araba doc`.

---

Comparison helpers: a shared `Ordering` vocabulary plus one-line
`compare`/`eq`/`less` wrappers.

## Model

All helpers are pure, allocation-free, and borrow their arguments. `Ordering`
is a copyable enum. Use these at call sites that need a three-way result;
`std.collections.slice` keeps using `<` and predicates directly.

## Example

A complete program that orders two integers and two byte slices. Exit code
`0`.

```ara
const cmp = @import("std.collections.cmp");

fn main() u8 {
if (cmp.compare(i32, 1, 2) != .Less) return 1;
if (cmp.compareBytes("b", "a") != .Greater) return 2;
if (!cmp.eq(i32, 5, 5)) return 3;
if (!cmp.less(i32, 1, 2)) return 4;
return 0;
}
```
Relative order of two comparable values (`Less < Equal < Greater`).

---

## Functions

### `fn compareBytes(a: []const u8, b: []const u8) Ordering`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Lexicographic compare of two byte slices.


## Generic Templates

### `fn compare(a: T, b: T) Ordering`

**Generics:** `T`

Compare two values that support `<` / `==`.


### `fn eq(a: T, b: T) bool`

**Generics:** `T`

True when `compare(a, b)` is `.Equal`.


### `fn less(a: T, b: T) bool`

**Generics:** `T`

True when `a` is strictly less than `b`.


## Enums

### `const Ordering = enum`

- `.Less`
- `.Equal`
- `.Greater`

