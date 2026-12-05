---
title: "std.math.fractions"
description: "Generated API reference for std.math.fractions."
sidebar:
  label: "std.math.fractions"
---

# API Reference: `std.math.fractions`

Source: `math/fractions.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Exact rational numbers backed by an `i64` numerator and denominator.

Invariants maintained by every constructor and operation: `denominator` is
positive, `gcd(|numerator|, denominator) == 1`, and zero is `0/1` with a
positive sign. `new` normalizes sign and fraction; every operation returns
a fresh reduced value.

Errors: division by zero reports `DivisionByZero`; a result that cannot be
represented by the fixed-width pair (including a denominator whose
magnitude is `i64` minimum) reports `Overflow` instead of wrapping.
Arithmetic and comparison use `u128` magnitude intermediates, so no
intermediate product overflows before the representability check.

There is no heap allocation in this module, so `Fraction` has no `deinit`
and no `drop fn`; values are plain copies. `toStringAlloc` is the only
operation that allocates, and it allocates exactly the returned slice.

---

## Structs

### `const Fraction = struct`

A reduced rational number.


**Fields:**

- `numerator`
- `denominator`

**Methods:**

- `fn zero(...)`

  0/1.

- `fn one(...)`

  1/1.

- `fn fromInt(...)`

  The integer `value` as `value/1`.

- `fn magnitude(...)`

  Absolute value of an `i64` as a `u64` (supports `i64` minimum).

- `fn gcd(...)`

  Euclidean gcd; zero inputs yield the other operand.

- `fn makeReduced(...)`

  Reduces `numerator/denominator` (denominator > 0, sign separate) and
  checks that both parts fit the `i64` pair.

- `fn new(...)`

  Creates the reduced fraction `numerator/denominator`. The denominator
  must be non-zero; a negative denominator moves its sign to the
  numerator.

- `fn combine(...)`

  Shared `self + other` / `self - other`; `negate_other` flips the second
  operand's sign.

- `fn add(...)`

  `self + other`.

- `fn sub(...)`

  `self - other`.

- `fn mul(...)`

  `self * other`.

- `fn div(...)`

  `self / other`. Fails with `DivisionByZero` when `other` is zero.

- `fn inverse(...)`

  Reciprocal `1/self` (equivalently `denominator/numerator`).

- `fn negated(...)`

  `-self`. Fails with `Overflow` for the `i64` minimum numerator, whose
  negation is not representable.

- `fn abs(...)`

  `|self|`; shares the `i64` minimum limitation with `negated`.

- `fn cmp(...)`

  Orders `self` against `other`.

- `fn eql(...)`

  Exact equality; reduced values are canonical, so this is field equality.

- `fn isZero(...)`

  True when the value is exactly zero (`0/1`).

- `fn isInteger(...)`

  True when the value is a whole number (`denominator == 1`).

- `fn float(...)`

  The closest `f64` of `numerator/denominator` (rounded by IEEE).

- `fn formatInto(...)`

  Writes `numerator/denominator` into `dest` and returns the byte count,
  or `null` when `dest` is too small (42 bytes always suffice).

- `fn toString(...)`

  Writes `numerator/denominator` into `dest` (for example `-3/4`) and
  returns the byte count, or `null` when `dest` is too small.

- `fn toStringAlloc(...)`

  Allocates and formats `numerator/denominator`; the caller frees the
  returned slice with `a`.


