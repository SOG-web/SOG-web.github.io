---
title: "std.math"
description: "Generated API reference for std.math."
sidebar:
  label: "std.math"
---

# API Reference: `std.math`

Source: `math.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Returns the smaller of two values.

---

## Structs

### `const Modf = struct`

Result of `modf` — the two parts of `x` split at the decimal point.


**Fields:**

- `integral`
- `fractional`

### `const Frexp = struct`

Result of `frexp` — `x` split into a significand and a power of two.


**Fields:**

- `significand`
- `exponent`

### `const Wide128 = struct`

Exact 128-bit product halves of a widening multiply.


**Fields:**

- `low`
- `high`

## Functions

### `fn min(`a, b`)`

Returns the smaller of two values.


### `fn max(`a, b`)`

Returns the larger of two values.


### `fn clamp(`value, low, high`)`

Clamps value to [low, high].


### `fn abs(`x`)`

Returns the absolute value of a signed integer.


### `fn signum(`x`)`

Returns -1, 0, or 1 depending on the sign.


### `fn divCeil(`a, b`)`

Integer division that rounds up.


### `fn divExact(`a, b`)`

Returns true if a is evenly divisible by b.


### `fn mod(`a, b`)`

Euclidean modulo (always non-negative).


### `fn isPowerOfTwo(`x`)`

True when `x` is a positive power of two.


### `fn nextPowerOfTwo(`x`)`

Smallest power of two greater than or equal to `x`. Returns `1` for `0`.
Does not detect overflow when `x` is larger than the type's highest power of two.


### `fn countOnes(`x`)`

Population count — number of set bits in `x`.


### `fn sqrtImpl(`x`)`

Square root (`libm`).


### `fn sqrt(`x`)`

### `fn sqrt32(`x`)`

### `fn sinImpl(`x`)`

Sine (`libm`).


### `fn sin(`x`)`

### `fn sin32(`x`)`

### `fn cosImpl(`x`)`

Cosine (`libm`).


### `fn cos(`x`)`

### `fn cos32(`x`)`

### `fn tanImpl(`x`)`

Tangent (`libm`).


### `fn tan(`x`)`

### `fn tan32(`x`)`

### `fn expImpl(`x`)`

`e^x` (`libm`).


### `fn exp(`x`)`

### `fn exp32(`x`)`

### `fn logImpl(`x`)`

Natural logarithm (`libm`).


### `fn log(`x`)`

### `fn log32(`x`)`

### `fn powImpl(`base, exponent`)`

`x^y` (`libm`).


### `fn pow(`base, exponent`)`

### `fn pow32(`base, exponent`)`

### `fn copysign64(`magnitude, sign`)`

### `fn floorImpl(`x`)`

Floor, generic over `f32`/`f64`, pure Ara (no libm): exact for every
finite input. Values at/above 2^52 in magnitude are already integral.


### `fn floor(`x`)`

### `fn floor32(`x`)`

### `fn ceilImpl(`x`)`

Ceiling, generic over `f32`/`f64`, pure Ara (no libm).


### `fn ceil(`x`)`

### `fn ceil32(`x`)`

### `fn roundImpl(`x`)`

Round to nearest integer, halves away from zero (matching libm
`round`), generic over `f32`/`f64`, pure Ara (no libm).


### `fn round(`x`)`

### `fn round32(`x`)`

### `fn sqrtPure(`x`)`

Pure-Ara square root (Newton iteration on a scaled seed), generic over
`f32`/`f64`, for freestanding targets without libm. Accurate to ~1 ulp
in f64 (16 iterations from a [1, 4) seed); NaN propagates, negative
input yields NaN, infinities pass through.


### `fn isNanImpl(`x`)`

True when `x` is NaN (any payload, either sign), generic over
`f32`/`f64` (pure bit inspection, no libm).


### `fn isInfImpl(`x`)`

True when `x` is positive or negative infinity, generic over
`f32`/`f64`.


### `fn isFiniteImpl(`x`)`

True when `x` is neither NaN nor infinite, generic over `f32`/`f64`.


### `fn isNormalImpl(`x`)`

True when `x` is a normal number: not zero, subnormal, infinite, or
NaN. Generic over `f32`/`f64`.


### `fn signbitImpl(`x`)`

True when the sign bit of `x` is set. Covers -0.0 and negative NaNs.
Generic over `f32`/`f64`.


### `fn isNan(`x`)`

### `fn isNan32(`x`)`

### `fn isInf(`x`)`

### `fn isInf32(`x`)`

### `fn isFinite(`x`)`

### `fn isFinite32(`x`)`

### `fn isNormal(`x`)`

### `fn isNormal32(`x`)`

### `fn signbit(`x`)`

### `fn signbit32(`x`)`

### `fn copysignImpl(`magnitude, sign`)`

Value with the magnitude of `magnitude` and the sign of `sign`,
generic over `f32`/`f64` (pure bit manipulation, no libm).


### `fn copysign(`magnitude, sign`)`

### `fn copysign32(`magnitude, sign`)`

### `fn copySign(`magnitude, sign`)`

Camel-case alias for `copysign`.


### `fn copySign32(`magnitude, sign`)`

Camel-case alias for `copysign32`.


### `fn truncImpl(`x`)`

Round toward zero, generic over `f32`/`f64`, pure Ara (no libm).


### `fn trunc(`x`)`

### `fn trunc32(`x`)`

### `fn modf(`x`)`

Splits `x` into integral and fractional parts (`libm` `modf`).


### `fn fmodImpl(`numerator, denominator`)`

Floating-point remainder with the sign of the numerator (`libm` `fmod`).


### `fn fmod(`numerator, denominator`)`

### `fn fmod32(`numerator, denominator`)`

### `fn rem(`a, b`)`

Integer remainder: the sign follows the numerator, like `%`.


### `fn divTrunc(`a, b`)`

Integer division truncated toward zero (plain `/`).


### `fn divFloor(`a, b`)`

Division rounded toward negative infinity. Traps on division by zero.


### `fn gcd(`a, b`)`

Greatest common divisor of `a` and `b` (always non-negative).


### `fn lcm(`a, b`)`

Least common multiple of `a` and `b`; zero when either input is zero.


### `fn maxInt(``)`

Maximum value representable by integer type `T`.


### `fn minInt(``)`

Minimum value representable by integer type `T`.


### `fn Log2Int(``)`

The smallest unsigned integer type that can hold every valid shift
count for `T` (counts `0..bit-width(T)-1`): shift counts are typed
with this width, so an out-of-range count is a type error where the
width allows it (see `@truncate(Log2Int(T), n)`).


### `fn clz(`x`)`

Number of leading zero bits in `x` (the full width when `x` is zero).
Thin alias over the compiler `@clz` builtin: a single
`llvm.ctlz` and O(1) at runtime.


### `fn ctz(`x`)`

Number of trailing zero bits in `x` (the full width when `x` is zero).
Thin alias over the compiler `@ctz` builtin.


### `fn popCount(`x`)`

Number of set bits in `x` (population count). Thin alias over the compiler
`@popCount` builtin.


### `fn bitReverse(`x`)`

Reverse the bit order of `x`. Thin alias over the compiler `@bitReverse`
builtin.


### `fn rotl(`x, r`)`

Rotate `x` left by `r` bits (the count is taken modulo the bit width).


### `fn rotr(`x, r`)`

Rotate `x` right by `r` bits (the count is taken modulo the bit width).


### `fn byteSwap(`x`)`

Reverse the byte order of `x` (identity for one-byte integers). Thin alias
over the compiler `@byteSwap` builtin.


### `fn log2Impl(`x`)`

Base-2 logarithm (`libm`).


### `fn log2(`x`)`

### `fn log232(`x`)`

### `fn log10Impl(`x`)`

Base-10 logarithm (`libm`).


### `fn log10(`x`)`

### `fn log1032(`x`)`

### `fn exp2Impl(`x`)`

`2^x` (`libm`).


### `fn exp2(`x`)`

### `fn exp232(`x`)`

### `fn expm1Impl(`x`)`

`e^x - 1`, accurate near zero (`libm`).


### `fn expm1(`x`)`

### `fn expm132(`x`)`

### `fn log1pImpl(`x`)`

`log(1 + x)`, accurate near zero (`libm`).


### `fn log1p(`x`)`

### `fn log1p32(`x`)`

### `fn hypotImpl(`x, y`)`

`sqrt(x*x + y*y)` without intermediate overflow (`libm`).


### `fn hypot(`x, y`)`

### `fn hypot32(`x, y`)`

### `fn atan2Impl(`y, x`)`

Two-argument arctangent (`libm`).


### `fn atan2(`y, x`)`

### `fn atan232(`y, x`)`

### `fn asinImpl(`x`)`

Arcsine (`libm`).


### `fn asin(`x`)`

### `fn asin32(`x`)`

### `fn acosImpl(`x`)`

Arccosine (`libm`).


### `fn acos(`x`)`

### `fn acos32(`x`)`

### `fn atanImpl(`x`)`

Arctangent (`libm`).


### `fn atan(`x`)`

### `fn atan32(`x`)`

### `fn sinhImpl(`x`)`

Hyperbolic sine (`libm`).


### `fn sinh(`x`)`

### `fn sinh32(`x`)`

### `fn coshImpl(`x`)`

Hyperbolic cosine (`libm`).


### `fn cosh(`x`)`

### `fn cosh32(`x`)`

### `fn tanhImpl(`x`)`

Hyperbolic tangent (`libm`).


### `fn tanh(`x`)`

### `fn tanh32(`x`)`

### `fn asinhImpl(`x`)`

Inverse hyperbolic sine (`libm`).


### `fn asinh(`x`)`

### `fn asinh32(`x`)`

### `fn acoshImpl(`x`)`

Inverse hyperbolic cosine (`libm`).


### `fn acosh(`x`)`

### `fn acosh32(`x`)`

### `fn atanhImpl(`x`)`

Inverse hyperbolic tangent (`libm`).


### `fn atanh(`x`)`

### `fn atanh32(`x`)`

### `fn cbrtImpl(`x`)`

Cube root (`libm`).


### `fn cbrt(`x`)`

### `fn cbrt32(`x`)`

### `fn powiImpl(`base, exponent`)`

`base^exponent` for an integer exponent, by repeated squaring.


### `fn powi(`base, exponent`)`

### `fn fmaImpl(`a, b, c`)`

Fused multiply-add `a*b + c` with a single rounding (`libm`).


### `fn fma(`a, b, c`)`

### `fn fma32(`a, b, c`)`

### `fn frexp(`x`)`

Splits `x` into a normalized significand and power of two (`libm` `frexp`).


### `fn ldexpImpl(`x, exponent`)`

`x * 2^exponent` (`libm`).


### `fn ldexp(`x, exponent`)`

### `fn ldexp32(`x, exponent`)`

### `fn nextAfterImpl(`x, y`)`

Next representable f64 after `x` in the direction of `y` (`libm`).


### `fn nextAfter(`x, y`)`

### `fn nextAfter32(`x, y`)`

### `fn order(`a, b`)`

Returns how `a` orders against `b`. NaN compares as `.Eq`.


### `fn compare(`a, b, op`)`

Applies comparison `op` to `a` and `b`.


### `fn isSignedInt(``)`

### `fn checkedAdd(`a, b`)`

`a + b`, or `null` on overflow.


### `fn checkedSub(`a, b`)`

`a - b`, or `null` on overflow.


### `fn checkedMul(`a, b`)`

`a * b`, or `null` on overflow.


### `fn checkedNeg(`a`)`

`-a`, or `null` for the type minimum (whose negation overflows).


### `fn checkedDiv(`a, b`)`

`a / b` truncated toward zero, or `null` on division by zero or the
`min / -1` overflow case.


### `fn saturatingAdd(`a, b`)`

`a + b` clamped to the representable range of `T`.


### `fn saturatingSub(`a, b`)`

`a - b` clamped to the representable range of `T`.


### `fn saturatingMul(`a, b`)`

`a * b` clamped to the representable range of `T`.


### `fn saturatingNeg(`a`)`

`-a` clamped to the representable range of `T`.


### `fn wideningMul(`a, b`)`

Widening multiply: the exact product of `a` and `b` as two 64-bit
halves, computed in 128 bits. `T` must be at most 64 bits wide (the
product of two 64-bit significands fits exactly); wider `T` traps
via `unreachable` rather than silently truncating.


### `fn clamp01(`x`)`

### `fn easeInQuad(`x`)`

Quadratic ease-in (`t*t`).


### `fn easeOutQuad(`x`)`

Quadratic ease-out (`1 - (1-t)^2`).


### `fn easeInOutQuad(`x`)`

Quadratic ease-in-out.


### `fn easeInCubic(`x`)`

Cubic ease-in (`t^3`).


### `fn easeOutCubic(`x`)`

Cubic ease-out.


### `fn easeInOutCubic(`x`)`

Cubic ease-in-out.


### `fn easeInOutSine(`x`)`

Sine ease-in-out.


## Enums

### `const Order = enum`

- `.Lt`
- `.Eq`
- `.Gt`

### `const CompareOperator = enum`

- `.lt`
- `.lte`
- `.eq`
- `.neq`
- `.gt`
- `.gte`

## Submodules

- [`std.math.big`](/docs/api/generated/std/math/big)
- [`std.math.complex`](/docs/api/generated/std/math/complex)
- [`std.math.decimal`](/docs/api/generated/std/math/decimal)
- [`std.math.fractions`](/docs/api/generated/std/math/fractions)
- [`std.math.simd`](/docs/api/generated/std/math/simd)
- [`std.math.stats`](/docs/api/generated/std/math/stats)
- [`std.math.vec`](/docs/api/generated/std/math/vec)

