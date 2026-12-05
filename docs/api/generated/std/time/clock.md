---
title: "std.time.clock"
description: "Generated API reference for std.time.clock."
sidebar:
  label: "std.time.clock"
---

# API Reference: `std.time.clock`

Source: `time/clock.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Clock capability: wall, monotonic, and sleeping.

`Clock` is the interface with `SystemClock` (the OS clock) and `FakeClock`
(a manually advanced test double); `sleepNanos` blocks the calling thread.
Time is exposed as raw nanoseconds; use `std.time.time` for typed durations
and instants.

---

## Structs

### `const SystemClock = struct`

### `const FakeClock = struct`

Deterministic clock for simulated concurrency tests.


**Fields:**

- `mono`
- `wall`

## Traits & Interfaces

### `const Clock = interface`

## Functions

### `fn sleepNanos(`nanos`)`

Sleep the calling thread for at least `nanos` nanoseconds using POSIX nanosleep.


### `fn localOffsetSecs(`unix_secs`)`

Offset of the host's local timezone from UTC at the Unix instant
`unix_secs`, in seconds east of UTC (negative west). Uses the C library's
`localtime_r`, so it honours `TZ` and `/etc/localtime`; returns 0 when the
host cannot convert the instant.


### `fn fakeClockAdvance(`clock, delta`)`

