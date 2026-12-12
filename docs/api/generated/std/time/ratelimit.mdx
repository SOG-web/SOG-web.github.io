---
title: "std.time.ratelimit"
description: "Generated API reference for std.time.ratelimit."
sidebar:
  label: "std.time.ratelimit"
---

# API Reference: `std.time.ratelimit`

Source: `time/ratelimit.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Token-bucket rate limiter with an injectable clock.

`RateLimiter` holds up to `capacity` tokens and refills at
`refill_per_second` tokens per second (monotonic clock), capped at
capacity. `tryAcquire` takes tokens without waiting; `acquire`
sleeps (through the limiter's `Clock`) until enough tokens accrue.
State is integer nano-tokens guarded by a spinlock, so one limiter
can be shared across threads. With a `clock.FakeClock` the clock
only moves when the test advances it: deterministic tests drive
`tryAcquire` + `fakeClockAdvance` instead of sleeping.

---

## Structs

### `const RateLimiter = struct`

A token-bucket limiter. Thread-safe; share one instance by pointer.


**Fields:**

- `lock`
- `capacity`
- `refill_per_second`
- `available_scaled`
- `last_nanos`
- `clock`

**Methods:**

- `fn new(...)`

  Creates a limiter starting full. Non-positive capacity means
  nothing is ever available; non-positive refill means the bucket
  never refills after draining.

- `fn lockAcquired(...)`
- `fn unlock(...)`
- `fn refillLocked(...)`
- `fn available(...)`

  Whole tokens currently available (after refill).

- `fn tryAcquire(...)`

  Takes `n` tokens if available now. `n <= 0` always succeeds and
  consumes nothing. Never blocks.

- `fn acquire(...)`

  Blocks (via the limiter clock's `sleepNanos`) until `n` tokens
  are available, then takes them. Returns `false` without waiting
  when `n` can never be satisfied (above capacity, or the bucket
  does not refill). With a `FakeClock`, sleep does not advance
  time: drive the clock from elsewhere or use `tryAcquire`.


## Functions

### `fn saturatingMul(`a, b`)`

### `fn saturatingAdd(`a, b`)`

