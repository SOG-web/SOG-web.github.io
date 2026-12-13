---
title: "std.math.simd"
description: "Generated API reference for std.math.simd."
sidebar:
  label: "std.math.simd"
---

# API Reference: `std.math.simd`

Source: `math/simd.ara`

Reference generated from typed HIR by `araba doc`.

---

Portable SIMD-style helpers over plain arrays.

The compiler has no vector type, so these operate on `[N]T` arrays and
slices with elementwise loops the backend is free to auto-vectorize:
the shapes (splat/iota/shuffle/select/reduce/bitmask) mirror
`std.simd`, but storage is ordinary array memory the caller owns.
Lengths are taken from the destination slice; operand slices must be
at least that long (runtime bounds checks apply).
Fill every element of `dest` with `value` (broadcast/splat).

---

## Functions

### `fn maskFromBools(values: []const bool) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Pack booleans into a bitmask (bit `i` set iff `values[i]` is true).
At most the first 64 entries are considered.


### `fn anyTrue(values: []const bool) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

True iff any element is true.


### `fn allTrue(values: []const bool) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

True iff every element is true (vacuously true for empty input).


### `fn countTrue(values: []const bool) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Count of true elements.


## Generic Templates

### `fn splat(dest: T, value: T) void`

**Generics:** `T`

Portable SIMD-style helpers over plain arrays.

The compiler has no vector type, so these operate on `[N]T` arrays and
slices with elementwise loops the backend is free to auto-vectorize:
the shapes (splat/iota/shuffle/select/reduce/bitmask) mirror
`std.simd`, but storage is ordinary array memory the caller owns.
Lengths are taken from the destination slice; operand slices must be
at least that long (runtime bounds checks apply).
Fill every element of `dest` with `value` (broadcast/splat).


### `fn iota(dest: T) void`

**Generics:** `T`

Fill `dest` with `0, 1, 2, ...`. Integer element types only
(the index is truncated into `T`).


### `fn addVec(dest: T, a: T, b: T) void`

**Generics:** `T`

Elementwise `a[i] + b[i]` into `dest`.


### `fn subVec(dest: T, a: T, b: T) void`

**Generics:** `T`

Elementwise `a[i] - b[i]` into `dest`.


### `fn mulVec(dest: T, a: T, b: T) void`

**Generics:** `T`

Elementwise `a[i] * b[i]` into `dest`.


### `fn divVec(dest: T, a: T, b: T) void`

**Generics:** `T`

Elementwise `a[i] / b[i]` into `dest`.


### `fn minVec(dest: T, a: T, b: T) void`

**Generics:** `T`

Elementwise minimum into `dest`.


### `fn maxVec(dest: T, a: T, b: T) void`

**Generics:** `T`

Elementwise maximum into `dest`.


### `fn negVec(dest: T, a: T) void`

**Generics:** `T`

Elementwise negation into `dest`.


### `fn shuffle2(dest: T, a: T, b: T, indices: u8) void`

**Generics:** `T`

Gather `dest[i] = srcs[indices[i]]` where index `< len(srcs)` selects
from `a` and index `>= len(a)` selects from `b` at `index - len(a)`
(the two-source shuffle shape). Out-of-range indices panic via the
runtime bounds check.


### `fn reduceAdd(values: T) T`

**Generics:** `T`

Horizontal sum of all elements (0 for empty input). Integer overflow
wraps in `T` arithmetic (checked backend), like a scalar loop.


### `fn reduceMul(values: T) T`

**Generics:** `T`

Horizontal product of all elements (1 for empty input).


### `fn reduceMin(values: T) T`

**Generics:** `T`

Smallest element (0 for empty input).


### `fn reduceMax(values: T) T`

**Generics:** `T`

Largest element (0 for empty input).


### `fn dotProduct(a: T, b: T) T`

**Generics:** `T`

Dot product `sum(a[i] * b[i])`. Lengths must match (the shorter length
wins if they differ — iterate over `a` and bounds-check `b`).


### `fn selectVec(dest: T, mask: bool, a: T, b: T) void`

**Generics:** `T`

Elementwise select: `dest[i] = mask[i] ? a[i] : b[i]`.


### `fn selectBits(dest: T, mask: u64, a: T, b: T) void`

**Generics:** `T`

Elementwise select by bitmask: bit `i` of `mask` chooses `a[i]` over
`b[i]`. Bits past the destination length are ignored.


