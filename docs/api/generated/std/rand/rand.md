---
title: "std.rand.rand"
description: "Generated API reference for std.rand.rand."
sidebar:
  label: "std.rand.rand"
---

# API Reference: `std.rand.rand`

Source: `rand/rand.ara`

Reference generated from typed HIR by `araba doc`.

---

Deterministic pseudo-random number generators and sampling helpers.

Every generator here is seedable and reproducible: the same seed always
produces the same sequence, on every run and platform. **The seedable
PRNGs are not cryptographically secure** — they are for simulations,
sampling, shuffling, and tests. For keys, passwords, tokens, IVs, or any
other secret material use `std.crypto.random` (the `crypto.fill` /
`CryptoRandom` surface), which draws from OS entropy. The one exception is
`ChaCha20.initKey`: given a secret key it is the ChaCha20 stream cipher
(RFC 8439) and is cryptographically strong.

# Generators

- `SplitMix64` — 64-bit output; the standard seed expander (also used here
to derive the two-word seeds of the PCG engines).
- `Pcg64` — PCG XSL RR 128/64 (the canonical `pcg64` member of the PCG
family): 128-bit LCG state, 64-bit xorshift-then-random-rotate output.
`initStream(state, stream)` reproduces the reference two-argument
constructor; `init(seed)` derives both words from SplitMix64.
- `Pcg32` — PCG XSH RR 64/32 with the same seeding convention as the
general-purpose PCG32 engine.
- `Sfc64` / `Sfc32` — Practically Random SFC ("small fast counting")
generators: 64-bit and 32-bit outputs over a/b/c/counter state.
- `ChaCha8` / `ChaCha12` / `ChaCha20` — ChaCha keystream generators.
`init(seed)` expands the seed through SplitMix64 into the 32-byte key
with a zero nonce (treat the seed as public); `initKey(key, nonce)`
takes the standard 32-byte key and 12-byte nonce (RFC 8439), so a
secret key yields a cryptographically strong stream.

Each generator offers `init(seed)`, `next()`, and `fork()`, which copies
the current state so the copy continues the same stream independently.
`Pcg32`/`Sfc32` expose `next() u32`; their interface bridge combines two
draws into a `u64`.

# Sampling helpers

Helpers are written against the `Rng` interface (a mutable generator
pointer, like `std.crypto.random.Random`): `uintLessThan`/`uintAtMost`
(unbiased, rejection-sampled), `intRange` (inclusive), `float01` /
`floatRange` (53-bit resolution), `boolWeighted`, `weightedIndex`, and a
generic `shuffle` (Fisher-Yates).

## Example

A complete program that draws from a deterministic `SplitMix64` and forks
its stream. Exit code `0`.

```ara
const rand = @import("std.rand.rand");

fn main() u8 {
var rng = rand.SplitMix64.init(42);
const first = rng.next();
const second = rng.next();
if (first == second) return 1;
var forked = rng.fork();
_ = forked.next();
return 0;
}
```
Mutable generator interface used by the sampling helpers: one 64-bit draw
per call. Implemented by every generator in this module.

---

## Structs

### `const SplitMix64 = struct`

SplitMix64: a 64-bit output generator used to expand a single seed into
longer sequences. Its short state makes it ideal for seeding other
engines, not for long simulations. **Not cryptographic.**


| Field | Type |
| --- | --- |
| `s` | `u64` |

### `const Pcg64 = struct`

PCG XSL RR 128/64 (the canonical `pcg64`): a 128-bit LCG over two `u64`
words whose output folds the state and applies a data-dependent rotation.
Period 2^128 with 2^127 streams. **Not cryptographic.**


| Field | Type |
| --- | --- |
| `state_hi` | `u64` |
| `state_lo` | `u64` |
| `inc_hi` | `u64` |
| `inc_lo` | `u64` |

### `const Pcg32 = struct`

PCG XSH RR 64/32: a 64-bit LCG with a 32-bit xorshift-then-rotate output.
Seeded exactly like the general-purpose PCG32 engine (SplitMix64 expands
the seed into state and stream). **Not cryptographic.**


| Field | Type |
| --- | --- |
| `s` | `u64` |
| `i` | `u64` |

### `const Sfc64 = struct`

SFC64 (Practically Random "small fast counting"): the fastest engine in its
family with a four-word state. **Not cryptographic.**


| Field | Type |
| --- | --- |
| `a` | `u64` |
| `b` | `u64` |
| `c` | `u64` |
| `counter` | `u64` |

### `const Sfc32 = struct`

SFC32: the 32-bit member of the SFC family, same structure as `Sfc64` with
32-bit words. **Not cryptographic.**


| Field | Type |
| --- | --- |
| `a` | `u32` |
| `b` | `u32` |
| `c` | `u32` |
| `counter` | `u32` |

### `const ChaCha8 = struct`

ChaCha with 8 rounds: `init(seed)` expands the seed through
`SplitMix64`, `initKey(key, nonce)` takes the standard 32-byte key and
12-byte nonce, and `next()` returns 8 keystream bytes.


| Field | Type |
| --- | --- |
| `core` | `ChaChaCore$n8` |

### `const ChaCha12 = struct`

ChaCha with 12 rounds; same surface as `ChaCha8`.


| Field | Type |
| --- | --- |
| `core` | `ChaChaCore$n12` |

### `const ChaCha20 = struct`

ChaCha with 20 rounds (the standard ChaCha20 of RFC 8439); same surface as
`ChaCha8`.


| Field | Type |
| --- | --- |
| `core` | `ChaChaCore$n20` |

### `const ChaChaCore$n8 = struct`

| Field | Type |
| --- | --- |
| `key` | `[8]u32` |
| `nonce` | `[3]u32` |
| `counter` | `u32` |
| `block` | `[64]u8` |
| `offset` | `usize` |

### `const ChaChaCore$n12 = struct`

| Field | Type |
| --- | --- |
| `key` | `[8]u32` |
| `nonce` | `[3]u32` |
| `counter` | `u32` |
| `block` | `[64]u8` |
| `offset` | `usize` |

### `const ChaChaCore$n20 = struct`

| Field | Type |
| --- | --- |
| `key` | `[8]u32` |
| `nonce` | `[3]u32` |
| `counter` | `u32` |
| `block` | `[64]u8` |
| `offset` | `usize` |

## Interfaces

### `const Rng = interface`

**Methods:**

- `fn nextU64(dyn Rng) u64`

## Impls

- `impl Rng for SplitMix64`
- `impl Rng for Pcg64`
- `impl Rng for Pcg32`
- `impl Rng for Sfc64`
- `impl Rng for Sfc32`
- `impl Rng for ChaCha8`
- `impl Rng for ChaCha12`
- `impl Rng for ChaCha20`

## Functions

### `fn init(seed: u64) SplitMix64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a 64-bit seed.


### `fn next(self: *SplitMix64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Advances the state and returns the next 64-bit value.


### `fn fork(self: *const SplitMix64) SplitMix64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the current state; the copy continues the same stream without
disturbing this generator.


### `fn nextU64(self: *SplitMix64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init(seed: u64) Pcg64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a single seed. Both the initial state and the
stream selector are derived from `SplitMix64(seed)`.


### `fn initStream(init_state: u64, stream: u64) Pcg64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Reference two-argument construction: `init_state` is the initial LCG
state and `stream` selects an independent stream (stored odd as
`(stream << 1) | 1`). Used for known-answer testing against the
canonical PCG implementation.


### `fn seed(self: *Pcg64, seed_value: u64) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Re-seeds an existing generator from one 64-bit seed.


### `fn step(self: *Pcg64) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Advances the 128-bit LCG state by one step.


### `fn next(self: *Pcg64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Steps the LCG and returns the next 64-bit output.


### `fn fork(self: *const Pcg64) Pcg64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the current 128-bit state and stream into an independent
generator that continues the same sequence.


### `fn nextU64(self: *Pcg64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init(seed: u64) Pcg32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a single seed.


### `fn seedTwo(init_s: u64, init_i: u64) Pcg32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Reference two-argument construction: `init_s` seeds the state word and
`init_i` seeds the stream selector (stored odd as `(init_s << 1) | 1`,
then mixed with `init_i`).


### `fn next(self: *Pcg32) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Steps the LCG and returns the next 32-bit output.


### `fn fork(self: *const Pcg32) Pcg32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the current state; the copy continues the same stream.


### `fn nextU64(self: *Pcg32) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init(seed: u64) Sfc64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a single seed; mirrors the reference seeding
(all three words start at the seed, then 12 warm-up rounds run).


### `fn next(self: *Sfc64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Advances the state and returns the next 64-bit value.


### `fn fork(self: *const Sfc64) Sfc64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the current state; the copy continues the same stream.


### `fn nextU64(self: *Sfc64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init(seed: u32) Sfc32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a single 32-bit seed; all three words start at
the seed, then 12 warm-up rounds run.


### `fn next(self: *Sfc32) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Advances the state and returns the next 32-bit value.


### `fn fork(self: *const Sfc32) Sfc32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the current state; the copy continues the same stream.


### `fn nextU64(self: *Sfc32) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init(seed: u64) ChaCha8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn initKey(key_bytes: []const u8, nonce_bytes: []const u8) ChaCha8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn next(self: *ChaCha8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn fork(self: *const ChaCha8) ChaCha8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn nextU64(self: *ChaCha8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init(seed: u64) ChaCha12`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn initKey(key_bytes: []const u8, nonce_bytes: []const u8) ChaCha12`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn next(self: *ChaCha12) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn fork(self: *const ChaCha12) ChaCha12`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn nextU64(self: *ChaCha12) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn init(seed: u64) ChaCha20`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn initKey(key_bytes: []const u8, nonce_bytes: []const u8) ChaCha20`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn next(self: *ChaCha20) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn fork(self: *const ChaCha20) ChaCha20`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn nextU64(self: *ChaCha20) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn readU32Le(bytes: []const u8, offset: usize) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Reads a little-endian `u32` at `offset` (the caller guarantees room).


### `fn quarterRound(s: []u32, a: usize, b: usize, c: usize, d: usize) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

One ChaCha quarter round over the 16-word state in `s`.


### `fn rotl32(x: u32, r: u32) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

32-bit rotate-left. `r` must be in `0..31`.


### `fn rotl64(x: u64, r: u64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

64-bit rotate-left. `r` must be in `0..63`.


### `fn rotr64(x: u64, r: u64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

64-bit rotate-right. `r` must be in `0..63`.


### `fn mulHi64(a: u64, b: u64) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

High 64 bits of the unsigned 128-bit product `a * b`, built from 32-bit
limbs (no 128-bit integer type required).


### `fn uintLessThan(rng: dyn Rng, bound: u64) u64`

**Declared effects:** unannotated

**Inferred effects:** `alloc, free, io, panic, async, block, atomic, unsafe, nondet`

Uniform `u64` in `[0, bound)` via rejection sampling. `bound == 0` returns
0; there is no modulo bias. **Not cryptographic.**


### `fn uintAtMost(rng: dyn Rng, at_most: u64) u64`

**Declared effects:** unannotated

**Inferred effects:** `alloc, free, io, panic, async, block, atomic, unsafe, nondet`

Uniform `u64` in `[0, at_most]` (inclusive). **Not cryptographic.**


### `fn intRange(rng: dyn Rng, min: i64, max: i64) i64`

**Declared effects:** unannotated

**Inferred effects:** `alloc, free, io, panic, async, block, atomic, unsafe, nondet`

Uniform `i64` in `[min, max]` inclusive. When `max <= min` the single
value `min` is returned. The span `max - min` must fit in `i64` (no
wraparound across the full 64-bit range). **Not cryptographic.**


### `fn float01(rng: dyn Rng) f64`

**Declared effects:** unannotated

**Inferred effects:** `alloc, free, io, panic, async, block, atomic, unsafe, nondet`

Uniform `f64` in `[0.0, 1.0)` with 53 bits of resolution. **Not
cryptographic.**


### `fn floatRange(rng: dyn Rng, min: f64, max: f64) f64`

**Declared effects:** unannotated

**Inferred effects:** `alloc, free, io, panic, async, block, atomic, unsafe, nondet`

Uniform `f64` in `[min, max)`. When `max <= min` the single value `min` is
returned. **Not cryptographic.**


### `fn boolWeighted(rng: dyn Rng, percent: u32) bool`

**Declared effects:** unannotated

**Inferred effects:** `alloc, free, io, panic, async, block, atomic, unsafe, nondet`

True with `percent` percent probability (`0` returns always false, `100`
or more always true). **Not cryptographic.**


### `fn weightedIndex(rng: dyn Rng, weights: []const u64) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `alloc, free, io, panic, async, block, atomic, unsafe, nondet`

Picks an index into `weights` with probability proportional to each
weight. Returns `null` for an empty slice or when every weight is zero.
Weights are summed with wrapping arithmetic, so callers should keep the
total below 2^64. **Not cryptographic.**


### `fn init(seed: u64) ChaChaCore$n8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a single seed: `SplitMix64(seed)` fills
the 8 key words, the nonce is zero, and the counter starts at 0.
The seed is expanded deterministically, so treat it as public.


### `fn initKey(key_bytes: []const u8, nonce_bytes: []const u8) ChaChaCore$n8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from the standard 32-byte key and 12-byte
nonce, starting at counter 0. Pass a secret key to get a
cryptographically strong keystream.


### `fn next(self: *ChaChaCore$n8) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Returns the next 8 keystream bytes as a little-endian `u64`.


### `fn fork(self: *const ChaChaCore$n8) ChaChaCore$n8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the key, nonce, counter, and any buffered keystream, so the
copy continues the same stream independently.


### `fn refill(self: *ChaChaCore$n8) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Generates one 64-byte keystream block and advances the counter.


### `fn init(seed: u64) ChaChaCore$n12`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a single seed: `SplitMix64(seed)` fills
the 8 key words, the nonce is zero, and the counter starts at 0.
The seed is expanded deterministically, so treat it as public.


### `fn initKey(key_bytes: []const u8, nonce_bytes: []const u8) ChaChaCore$n12`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from the standard 32-byte key and 12-byte
nonce, starting at counter 0. Pass a secret key to get a
cryptographically strong keystream.


### `fn next(self: *ChaChaCore$n12) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Returns the next 8 keystream bytes as a little-endian `u64`.


### `fn fork(self: *const ChaChaCore$n12) ChaChaCore$n12`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the key, nonce, counter, and any buffered keystream, so the
copy continues the same stream independently.


### `fn refill(self: *ChaChaCore$n12) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Generates one 64-byte keystream block and advances the counter.


### `fn init(seed: u64) ChaChaCore$n20`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from a single seed: `SplitMix64(seed)` fills
the 8 key words, the nonce is zero, and the counter starts at 0.
The seed is expanded deterministically, so treat it as public.


### `fn initKey(key_bytes: []const u8, nonce_bytes: []const u8) ChaChaCore$n20`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Creates a generator from the standard 32-byte key and 12-byte
nonce, starting at counter 0. Pass a secret key to get a
cryptographically strong keystream.


### `fn next(self: *ChaChaCore$n20) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Returns the next 8 keystream bytes as a little-endian `u64`.


### `fn fork(self: *const ChaChaCore$n20) ChaChaCore$n20`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Copies the key, nonce, counter, and any buffered keystream, so the
copy continues the same stream independently.


### `fn refill(self: *ChaChaCore$n20) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Generates one 64-byte keystream block and advances the counter.


## Generic Templates

### `const ChaChaCore = struct`

**Generics:** `rounds`

| Field | Type |
| --- | --- |
| `key` | `[8]u32` |
| `nonce` | `[3]u32` |
| `counter` | `u32` |
| `block` | `[64]u8` |
| `offset` | `usize` |

### `fn shuffle(rng: dyn Rng, items: T) void`

**Generics:** `T`

