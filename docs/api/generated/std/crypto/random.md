---
title: "std.crypto.random"
description: "Generated API reference for std.crypto.random."
sidebar:
  label: "std.crypto.random"
---

# API Reference: `std.crypto.random`

Source: `crypto/random.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Deterministic pseudo-random numbers (xoshiro256**).

`Random` is the generator interface; `Xoshiro256` is the shipped
implementation, constructed with `seeded(seed)` for reproducible sequences.
The free functions (`intRangeU64`, `intRange`, `float01`, `shuffleU8`) take
a `*dyn Random` and borrow it.

**Not for secrets.** This is a fast, seedable PRNG for tests, sampling, and
games. Use `std.crypto.fill` for keys, tokens, and nonces.

## Example

A complete program that draws a reproducible value. Exit code `0`.

```ara
const random = @import("std.crypto.random");

fn main() u8 {
var rng = random.seeded(42);
var dyn_rng: *dyn random.Random = &rng;
const value = random.intRangeU64(dyn_rng, 0, 9);
if (value > 9) return 1;
return 0;
}
```

---

## Traits & Interfaces

### `const Random = interface`

## Functions

### `fn seeded(`seed`)`

### `fn uniformBelow(`rng, bound`)`

Uniform `u64` in `[0, bound)`, by rejection sampling.

`bound` must be non-zero. `rng.nextU64() % bound` is **not** uniform unless
`bound` divides `2^64`, so the draws in the leading partial block — the
smallest `threshold` with `threshold % bound == 0` — are rejected and
redrawn. This is the same algorithm as `std.rand.uintLessThan`, repeated
here because `std.rand.Rng` and `crypto.random.Random` are distinct
interfaces (there is no core interface both could be reached through).


### `fn intRangeU64(`rng, min, max`)`

Uniform `u64` in `[min, max]` inclusive, for every `min <= max`.

**Total**: the width `max - min + 1` is never formed, because it is not
representable when the interval is the whole `u64` range (`min == 0`,
`max == maxInt(u64)`) — the old `max - min + 1` trapped on checked
arithmetic there, and `min + nextU64() % span` was modulo-biased for every
non-power-of-two width despite this function being documented as uniform
(OLA-1750). Offsets are drawn with `uniformBelow` instead, so the result is
uniform over the interval and the full-width case is one raw draw.
**Not for cryptography** — use `crypto.fill` for keys and seeds.


### `fn intRange(`rng, min, max`)`

Uniform `i64` in `[min, max]` inclusive, for every `min <= max`.

**Total**: the width is computed in `u64`, so the full-width interval
(`minInt(i64)`..`maxInt(i64)`) no longer traps on a checked `i64`
subtraction, and the offset is drawn with the unbiased
`intRangeU64`/`uniformBelow` path. `min + offset` cannot overflow because
`offset <= max - min`. **Not for cryptography.**


### `fn float01(`rng`)`

Uniform double in `[0.0, 1.0)`. **Not for cryptography.**


### `fn shuffleU8(`rng, slice`)`

Fisher–Yates shuffle for `[]u8`. **Not for cryptography.**

Every `j` comes from `intRangeU64`, so the permutation is uniform over the
draws the generator produces. The modulo this inherited (OLA-1750) biased
each step by at most one draw in `2^64` — far too small for any sample to
resolve, which is precisely why the draw is rejection sampling now rather
than a remainder.


