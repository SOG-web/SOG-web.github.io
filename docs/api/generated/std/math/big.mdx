---
title: "std.math.big"
description: "Generated API reference for std.math.big."
sidebar:
  label: "std.math.big"
---

# API Reference: `std.math.big`

Source: `math/big.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Arbitrary-precision signed integers.

Representation: sign + magnitude. The magnitude is stored as little-endian
base-2^32 limbs in `limbs` (least significant limb first) and `negative`
holds the sign. Zero is canonical: `limbs.len == 0` and `negative == false`;
every constructor and operation normalizes to that form. Base 2^32 keeps
limb arithmetic on `u64` intermediates and lets `fromI64` populate at most
two limbs without division.

Ownership: each `Int` owns its limb allocation. Constructors and arithmetic
operations return fresh values and never mutate their operands, so a caller
must call `deinit(allocator)` exactly once per value it creates. Freeing with
a different allocator than the one that produced the value is undefined.

Deliberate limits (correctness over performance):
- multiplication is schoolbook O(n*m); there is no Karatsuba or FFT;
- `divMod` is restoring binary long division, O(bit_count * limbs);
- parse/format do repeated long division by a small base, O(limbs^2);
- there is no float conversion, no bitwise/shift API, and no gcd;
- arithmetic is not constant-time and must not be used for secrets.

---

## Structs

### `const Int = struct`

A signed arbitrary-precision integer (see the module docs for the exact
representation, ownership rules, and limits).


**Fields:**

- `negative`
- `limbs`

**Methods:**

- `fn emptyLimbs(...)`

  Empty magnitude slice for zero; never freed and never dereferenced.

- `fn trimLength(...)`

  Number of significant limbs, skipping leading (most significant) zeros.

- `fn limbsZero(...)`

  True when every limb is zero (accepts non-canonical buffers).

- `fn magCompare(...)`

  Compares magnitudes, ignoring any leading zero limbs in either slice.

- `fn finishMagnitude(...)`

  Frees `buffer` and returns an exactly-sized copy of its first `used`
  limbs (trimmed of leading zeros). Consumes `buffer` on success and
  failure.

- `fn wrapMagnitude(...)`

  Wraps a finished magnitude in an `Int`, canonicalizing zero to unsigned.

- `fn makeInt(...)`

  Wraps a finished magnitude after consuming its scratch buffer.

- `fn allocateLimbs(...)`

  Allocates `len` limbs (or the zero sentinel when `len` is 0).

- `fn addMagnitudes(...)`

  |x| + |y| into a fresh exact-size magnitude.

- `fn subMagnitudes(...)`

  |x| - |y| into a fresh exact-size magnitude. Requires |x| >= |y|.

- `fn subtractInPlace(...)`

  |x| - |y| in place over the first `len` limbs of `limbs`. Requires
  |x| >= |y|; returns the new significant length.

- `fn divSmallInPlace(...)`

  Divides little-endian `limbs` by the small `divisor` in place and
  returns the remainder (`divisor` must be in 2..2^32-1).

- `fn digitValue(...)`

  Numeric value of a base-36 digit, or `null` for a non-digit byte.

- `fn digitChar(...)`

  Lowercase base-36 digit for `value` (0..35).

- `fn limbBitCount(...)`

  Number of bits needed for a single limb (0 stays 0).

- `fn zero(...)`

  The canonical zero (no allocation).

- `fn fromI64(...)`

  Creates a one- or two-limb value from an `i64`.

- `fn deinit(...)`

  Frees the limb allocation and resets this value to zero. Safe to call
  twice; `allocator` must be the allocator that produced this value.

- `fn copy(...)`

  Deep-copies the value; the copy must be deinitialized separately.

- `fn negated(...)`

  Copy with the opposite sign; zero stays unsigned.

- `fn abs(...)`

  Copy of the magnitude with the sign cleared.

- `fn parse(...)`

  Parses a base-10 string with an optional leading `+`/`-`. Rejects empty
  input, a lone sign, and any byte outside `0-9`.

- `fn parseBase(...)`

  Parses `text` in `base` (2..36) with an optional leading `+`/`-`.
  Lowercase and uppercase digits are accepted; leading zeros are allowed.

- `fn parseMagnitude(...)`

  Accumulates `digits` (sign handled by the caller) by multiply-by-base.

- `fn formatAlloc(...)`

  Renders the value in `base` (2..36) with lowercase digits for bases
  above 10. The returned slice is exactly-sized; free it with `a`.

- `fn toStringAlloc(...)`

  Renders the value in base 10 (see `formatAlloc`).

- `fn add(...)`

  Adds two values, keeping `self`'s sign when the magnitudes add and the
  sign of the larger magnitude when they subtract.

- `fn sub(...)`

  `self - other`.

- `fn mul(...)`

  Schoolbook product of the two magnitudes.

- `fn pow(...)`

  `self^exponent` by repeated squaring. `self^0` is 1, including `0^0`.
  Negative exponents are not representable and are rejected by the type.

- `fn divMod(...)`

  Truncated division and its remainder. The quotient rounds toward zero;
  the remainder keeps the sign of the dividend, so `b*q + r == a` and
  `|r| < |b|`. Fails with `DivisionByZero` for a zero divisor.

- `fn divTrunc(...)`

  Quotient of a truncated division (see `divMod`).

- `fn mod(...)`

  Remainder of a truncated division, with the sign of the dividend
  (see `divMod`).

- `fn cmp(...)`

  Compares two values by sign and magnitude.

- `fn eql(...)`

  True when both values have the same sign and magnitude.

- `fn isZero(...)`

  True when the value is zero.

- `fn isNegative(...)`

  True when the value is strictly negative (zero is not negative).

- `fn isPositive(...)`

  True when the value is strictly positive.

- `fn sign(...)`

  -1, 0, or 1 for negative, zero, or positive values.

- `fn bitCountAbs(...)`

  Number of significant bits in the magnitude (0 for zero).


### `const DivResult = struct`

Quotient and remainder of a truncated division; both own their limbs.


**Fields:**

- `quotient`
- `remainder`

