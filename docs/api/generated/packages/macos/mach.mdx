---
title: "macos.mach"
description: "Generated API reference for macos.mach."
sidebar:
  label: "macos.mach"
---

# API Reference: `macos.mach`

Source: `macos/src/mach.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Mach time services over `<mach/mach_time.h>` (part of the `macos` package).

Import as `const mach = @import("macos.mach");`. Provides the monotonic
clock the Darwin hosted path needs (`mach_absolute_time`), the
sleep-inclusive variants, and pure-Ara tick/nanosecond conversion driven by
the host timebase.

C boundary: the wrappers call `darwin_uapi` (the `darwin_uapi` C module)
under `...` where a pointer crosses; the public surface exposes
only Ara integers and the Ara-native `TimebaseInfo`, never `[*c]` or the C
`struct mach_timebase_info`.

Ownership: stateless. No allocation, no resource.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

```ara
const mach = @import("macos.mach");

fn main() u8 {
const a = mach.absoluteTime();
if (a == 0) {
return 1;
}
const tb = mach.timebaseInfo();
if (tb.numer == 0 or tb.denom == 0) {
return 2;
}
const ns = mach.nanosFromTicks(a);
if (ns < mach.nanosFromTicks(1)) {
return 3;
}
return 42;
}
```

---

## Structs

### `const TimebaseInfo = struct`

The host's Mach timebase: `numer`/`denom` convert abstract ticks to
nanoseconds (`nanos = ticks * numer / denom`).


**Fields:**

- `numer`
- `denom`

## Functions

### `fn absoluteTime(``)`

`mach_absolute_time()`: the monotonic clock in abstract ticks. It does not
advance while the system sleeps. Takes no arguments.


### `fn approximateTime(``)`

`mach_approximate_time()`: a cheaper, coarser monotonic clock. Takes no
arguments.


### `fn continuousTime(``)`

`mach_continuous_time()`: like `absoluteTime` but advances during sleep.
Takes no arguments.


### `fn continuousApproximateTime(``)`

`mach_continuous_approximate_time()`: the coarse, sleep-inclusive clock.
Takes no arguments.


### `fn timebaseInfo(``)`

Read the host timebase via `mach_timebase_info`. Never fails on Darwin;
returns a zeroed `TimebaseInfo` if the kernel call unexpectedly fails.


### `fn nanosFromTicks(`ticks`)`

Convert Mach ticks to nanoseconds using the host timebase. A zero `denom`
(the kernel call failed) yields `0`.


### `fn ticksFromNanos(`nanos`)`

Convert nanoseconds to Mach ticks using the host timebase. A zero `numer`
yields `0`.


### `fn absoluteNanos(``)`

Convenience: `absoluteTime` converted to nanoseconds.


