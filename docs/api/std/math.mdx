---
title: Math
description: std.math — integer and float helpers, plus separate modules for vectors, complex numbers, exact fractions, and big integers.
sidebar:
  label: Math
  icon: sigma
  order: 13
---

`std.math` holds the everyday numeric helpers (min, max, clamp, division rules, bit tricks, square roots), and four sibling modules cover vectors, complex numbers, exact fractions, and integers of any size.

## When to reach for it

| You need | Use |
| --- | --- |
| Min, max, clamp, rounding division, GCD, bit counting, square root, trigonometry | `std.math` |
| 2D, 3D, or 4D coordinates and directions | `std.math.vec` |
| Numbers with a real and an imaginary part | `std.math.complex` |
| Exact ratios such as `1/3` with no rounding error | `std.math.fractions` |
| Integers larger than 64 bits (factorials, key material) | `std.math.big` |
| Wrapping or saturating arithmetic | The operators `+%`, `-%`, `*%` and the saturating forms, not a library call |
| Random numbers | `std.rand`. See [Tooling](/docs/api/std/tooling). |

## Import

`std.math` is a flat module of scalar helpers. The other four are separate sibling modules, and `std.math` does **not** re-export them. Import each one you use.

```ara
const math = @import("std.math");
const vec = @import("std.math.vec");
const complex = @import("std.math.complex");
const fractions = @import("std.math.fractions");
const big = @import("std.math.big");
```

## A first example

```ara
const math = @import("std.math");

fn main() u8 {
    if (math.max(i32, 3, 5) != 5) return 1;
    if (math.min(i32, 3, 5) != 3) return 2;
    // clamp(T, value, low, high)
    if (math.clamp(i32, 10, 0, 5) != 5) return 3;
    if (math.divCeil(i32, 5, 2) != 3) return 4;
    if (math.mod(i32, -5, 3) != 1) return 5;
    if (math.gcd(u32, 12, 18) != 6) return 6;
    if (math.nextPowerOfTwo(u32, 5) != 8) return 7;
    if (math.sqrt(16.0) != 4.0) return 8;
    return 0;
}
```

Two things to notice. Generic helpers take the type as the **first argument** (`math.max(i32, 3, 5)`), because the signature uses an inline binder (`T: type`). And `mod(-5, 3)` is `1`, not `-2`: `mod` is the Euclidean modulo, so it is never negative for a positive divisor.

## Key functions

Float functions come in `f64` and `f32` forms: the bare name (`sqrt`, `sin`, …) takes/returns `f64`, and the `32`-suffixed name (`sqrt32`, `sin32`, …) takes/returns `f32` (computed by widening to `f64` for the C `math.h` call and narrowing back). `floor`, `ceil`, `round`, `trunc` (and their `32` forms), the classification helpers, and `copysign` are pure Ara with no libm dependency, and `sqrtPure` (generic over `f32`/`f64`) is a pure Newton-iteration square root for freestanding targets. None allocate and none return an error union. An invalid float input produces NaN or infinity as in IEEE 754.

| Group | Declarations | Notes |
| --- | --- | --- |
| Integer and rational helpers | `min`, `max`, `clamp`, `abs`, `signum`, `divCeil`, `divExact`, `mod`, `rem`, `divTrunc`, `divFloor`, `gcd`, `lcm`, `maxInt(T)`, `minInt(T)` | Follow Àrà's checked-arithmetic rules: overflow traps. |
| Bit helpers | `isPowerOfTwo`, `nextPowerOfTwo`, `countOnes`, `clz`, `ctz`, `popCount`, `bitReverse`, `rotl`, `rotr`, `byteSwap` | `nextPowerOfTwo` does not report overflow. |
| Elementary floats | `sqrt`, `sin`, `cos`, `tan`, `asin`, `acos`, `atan`, `atan2`, `exp`, `exp2`, `expm1`, `log`, `log2`, `log10`, `log1p`, `pow`, `powi` (`sqrtPure` is the libm-free sqrt) | `powi` takes an `i32` exponent. |
| Other floats | `floor`, `ceil`, `round`, `trunc` (pure Ara), `fmod`, `modf`, `hypot`, `cbrt`, `fma`, `sinh`, `cosh`, `tanh`, `asinh`, `acosh`, `atanh`, `frexp`, `ldexp`, `nextAfter` | `frexp` remains `f64`-only. |
| Classification | `isNan`, `isInf`, `isFinite`, `isNormal`, `signbit`, `copysign`, `copySign` | Both widths (`f64` bare, `f32` as `…32`). |
| Checked arithmetic | `checkedAdd`, `checkedSub`, `checkedMul`, `checkedNeg`, `checkedDiv` (return `?T`), `saturatingAdd/Sub/Mul/Neg` (clamp), `wideningMul` (exact 128-bit product halves for ≤64-bit `T`) | Checks run before the operation; no intermediate overflows. |
| Easing | `easeInQuad`, `easeOutQuad`, `easeInOutQuad`, `easeInCubic`, `easeOutCubic`, `easeInOutCubic`, `easeInOutSine` | Input clamped to 0..1. |
| Constants | `pi`, `e`, `floatEps`, `floatMax`, `floatMin`, plus `f32` spellings (`pi32`, `e32`, `floatEps32`, `floatMax32`, `floatMin32`) | |
| Ordering | `Order` (`Lt`, `Eq`, `Gt`) with `invert`; `CompareOperator`; `order`, `compare` | `compare(T, a, b, .lt)` returns a `bool`. |

### Structured-math modules

| Module | Type | What it gives you | Can fail | Allocates |
| --- | --- | --- | --- | --- |
| `std.math.vec` | `Vec2`, `Vec3`, `Vec4` | Concrete `f64` structs: `new`, `add`, `sub`, `scale`, `dot`, `length`, `distance`, `lerp`, `normalize`, `approxEql`, plus `cross` on `Vec3` and `perp` on `Vec2` | `normalize` returns `null` for a zero vector | no |
| `std.math.complex` | `Complex { re, im }` | `add`, `sub`, `mul`, `div`, `conj`, `abs`, `arg`, `exp`, `log`, `sqrt`, `fromPolar`, `eql`, constant `i` | Division by zero gives IEEE NaN or infinity, not an error | no |
| `std.math.fractions` | `Fraction` | Reduced `{ numerator: i64, denominator: i64 }` with a positive denominator: `new`, `add`, `sub`, `mul`, `div`, `inverse`, `cmp`, `float`, `toString` | `new`: `DivisionByZero`, `Overflow`. Arithmetic: `Overflow`. `div`: also `DivisionByZero`. | Only `toStringAlloc` |
| `std.math.big` | `Int` | Arbitrary-precision signed integer: `fromI64`, `parse`, `add`, `sub`, `mul`, `pow`, `divMod`, `cmp`, `toStringAlloc` | Every operation can report out-of-memory; `parse` can reject text | Yes. Each result is a new value you free with `deinit(allocator)`. |
| `std.math.simd` | — | Portable vector helpers over plain arrays (no compiler vector type): `splat`, `iota`, `addVec`/`subVec`/`mulVec`/`divVec`, `minVec`/`maxVec`/`negVec`, `shuffle2`, `selectVec`/`selectBits`, `reduceAdd/Mul/Min/Max`, `dotProduct`, `maskFromBools`, `anyTrue`/`allTrue`/`countTrue` | no (runtime bounds checks apply) | no |
| `std.math.decimal` | `Decimal` | Exact base-10 fixed point (`coeff * 10^-scale`, normalized): `parse`, `format`, `add`, `sub`, `mul`, `div` (half away from zero at a chosen scale), `compare`, `eql`, `neg`, `isZero`, `toF64` | `null` on overflow or malformed input | no |
| `std.math.stats` | `Summary` | `mean`, `median`, `mode`, `variance`, `sampleVariance`, `stddev`, `sampleStddev`, `quantile`, `percentile`, `covariance`, `correlation`, `sum`, `summarize` | no (empty input yields 0; correlation of constant input is NaN) | no — order statistics sort caller scratch |

`Int` stores little-endian base-2^32 limbs, uses schoolbook multiplication and binary long division, and is **not constant-time**, so do not use it for secret key arithmetic. It has no float conversion, bitwise, shift, or GCD API.

## Common patterns

### Keep the direction of a vector, or say there is none

```ara
const vec = @import("std.math.vec");

fn main() u8 {
    const a = vec.Vec2.new(3.0, 4.0);
    if (a.length() != 5.0) return 1;

    // Normalizing the zero vector has no direction: you get null.
    const zero = vec.Vec2.new(0.0, 0.0);
    if (zero.normalize() != null) return 2;

    const unit = a.normalize() orelse return 3;
    if (unit.length() > 1.0001) return 4;
    return 0;
}
```

### Add ratios without rounding error

Floats cannot hold `1/3` exactly. A `Fraction` can, and it reduces every result.

```ara
const fractions = @import("std.math.fractions");

fn main() u8 {
    const third = fractions.Fraction.new(1, 3) catch return 1;
    const sixth = fractions.Fraction.new(1, 6) catch return 2;
    const half = third.add(sixth) catch return 3;

    // Results are always reduced: 1/3 + 1/6 is exactly 1/2.
    if (half.numerator != 1 or half.denominator != 2) return 4;

    // A zero denominator is an error, not a crash.
    fractions.Fraction.new(1, 0) catch return 0;
    return 5;
}
```

### Count past 64 bits

`big.Int` owns its memory, so every call takes the allocator that produced the value. See [Memory & Allocators](/docs/api/std/memory) for who frees what.

```ara
const alloc = @import("std.mem.alloc");
const big = @import("std.math.big");

fn main() u8 {
    const allocator = alloc.defaultAllocator();

    var two = big.Int.fromI64(allocator, 2) catch return 1;
    defer two.deinit(allocator);

    // 2^100 does not fit in any machine integer.
    var huge = two.pow(allocator, 100) catch return 2;
    defer huge.deinit(allocator);

    const text = huge.toStringAlloc(allocator) catch return 3;
    defer allocator.free(u8, text);
    if (text.len != 31) return 4; // 1267650600228229401496703205376
    return 0;
}
```

### Choose wrapping or saturating on purpose

The default operators trap on overflow. If you want hash-style wrapping or clamping, say so with the operator (`+%`, `*%`) rather than reaching for a helper.

## Pitfalls

- **Forgetting the type argument.** `math.max(3, 5)` is wrong. Write `math.max(i32, 3, 5)`.
- **`clamp` argument order.** It is `clamp(T, value, low, high)`: the value comes first.
- **`mod` versus `rem`.** For negative operands they differ. `mod(-5, 3)` is `1`, and `rem(-5, 3)` is `-2`.
- **Float equality.** Compare computed floats with `Vec2.approxEql` or a tolerance, not `==`. `Complex.eql` is an absolute-tolerance comparison.
- **Forgetting `deinit` on a `big.Int`.** Each successful operation returns a fresh owned value. Free every one with the allocator that created it, including temporaries.
- **Importing `std.math` and expecting `vec`.** The four structured modules are siblings. Import them directly.
- **Trapping on overflow.** `divFloor` and the integer helpers use checked arithmetic. Validate untrusted input first.

## Status

<Status id="std.core" />

## Full API

Generated reference: [`std.math`](/docs/api/generated/std/math), [`vec`](/docs/api/generated/std/math/vec), [`complex`](/docs/api/generated/std/math/complex), [`fractions`](/docs/api/generated/std/math/fractions), and [`big`](/docs/api/generated/std/math/big).
