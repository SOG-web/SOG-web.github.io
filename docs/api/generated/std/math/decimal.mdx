---
title: "std.math.decimal"
description: "Generated API reference for std.math.decimal."
sidebar:
  label: "std.math.decimal"
---

# API Reference: `std.math.decimal`

Source: `math/decimal.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Exact base-10 fixed-point arithmetic for financial and config values.

A `Decimal` is an `i128` coefficient times `10^-scale`: no binary
floating-point rounding anywhere in parse/add/sub/mul, and division
rounds half away from zero at a caller-chosen output scale. Values
are kept normalized (trailing zeros stripped) so `1.50 == 1.5`.
Operations that would overflow the `i128` coefficient (or the `u8`
scale) return `null` instead of wrapping.

---

## Structs

### `const Decimal = struct`

Exact decimal value: `coeff * 10^-scale`.


**Fields:**

- `coeff`
- `scale`

**Methods:**

- `fn init(...)`

  Construct from raw parts, normalized (trailing zeros stripped).

- `fn parse(...)`

  Parse `[-]digits[.digits]` (at least one digit overall). Returns
  `null` on malformed input or coefficient overflow.

- `fn format(...)`

  Canonical decimal text (`-12.340` parses and formats as `-12.34`;
  zero is `0`). Returns bytes written, or `null` when too small.

- `fn toF64(...)`

  Approximate `f64` value (rounds like any float conversion).

- `fn isZero(...)`

  True when the value is exactly zero.

- `fn neg(...)`

  Negation (exact; no overflow case after normalization bounds,
  except a coefficient of exactly `i128` minimum from `init`).

- `fn aligned(...)`
- `fn add(...)`

  Exact sum, or `null` on coefficient overflow.

- `fn sub(...)`

  Exact difference, or `null` on coefficient overflow.

- `fn mul(...)`

  Exact product (scales add), or `null` on overflow.

- `fn div(...)`

  Quotient rounded half away from zero at `result_scale` fractional
  digits; `null` on division by zero or overflow while scaling.

- `fn compare(...)`

  Exact total order. Falls back to `f64` comparison only when scale
  alignment would overflow `i128` (values beyond ~1e38 apart).

- `fn eql(...)`

  Exact equality (`1.50` equals `1.5`).


## Functions

### `fn pow10Checked(`exp`)`

