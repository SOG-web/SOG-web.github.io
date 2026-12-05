---
title: "std.time.stopwatch"
description: "Generated API reference for std.time.stopwatch."
sidebar:
  label: "std.time.stopwatch"
---

# API Reference: `std.time.stopwatch`

Source: `time/stopwatch.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Monotonic stopwatch built on the `Clock` capability.

---

## Structs

### `const Stopwatch = struct`

Monotonic stopwatch.

Every reading comes from `Clock.monotonicNanos`, so the stopwatch never
goes backwards when the wall clock is adjusted.

Rules, chosen for predictability:
- `start` always begins a fresh measurement: any accumulated time is
discarded and timing starts at the current monotonic reading. There is
no pause/resume mode — call `stop` to freeze and `reset` to clear.
- `stop` freezes the accumulated time and is idempotent.
- `reset` zeroes the accumulated time; while running, timing simply
continues from the reset moment.
- `lap` reports the time since the previous lap boundary (or since the
last `start`) and moves that boundary forward; total elapsed time is
never changed by `lap`.


**Fields:**

- `clock`
- `running`
- `started_ns`
- `elapsed_ns`
- `lap_mark_ns`

**Methods:**

- `fn new(...)`
- `fn start(...)`

  Begin a fresh measurement, discarding any previously accumulated time.
  Calling `start` while running restarts from now.

- `fn stop(...)`

  Freeze the accumulated elapsed time. Idempotent.

- `fn reset(...)`

  Zero the accumulated time. While running, timing continues from now;
  while stopped, the stopwatch stays stopped.

- `fn elapsed(...)`

  Total elapsed monotonic nanoseconds.

- `fn running(...)`

  True while the stopwatch is running.

- `fn lap(...)`

  Nanoseconds since the previous lap boundary (or since the last
  `start`) and move the boundary to now. Never negative; a stopped
  stopwatch reports 0 once the final interval has been consumed.

- `fn accumulated(...)`

