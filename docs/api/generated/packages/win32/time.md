---
title: "win32.time"
description: "Generated API reference for win32.time."
sidebar:
  label: "win32.time"
---

# API Reference: `win32.time`

Source: `win32/src/time.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 time services (part of the `win32` package).

Import as `const time = @import("win32.time");`. Provides the monotonic tick
count, the high-resolution performance counter, the wall clock as a
`FILETIME` value, `Sleep`, and pure Ara conversions between `FILETIME`
(100-nanosecond intervals since 1601-01-01) and Unix time.

Platform scope: Windows. Off Windows the shim reports `0` / failure for
every kernel call; the pure conversions still run and are exercised by the
host fixture.

C boundary: the kernel calls go through `win32_shim` under `...`
where a pointer crosses. The public surface exposes the raw `u64` FILETIME
value, `i64` nanosecond timestamps, and `bool`, never a C `FILETIME` or
`[*c]`. Ownership: stateless; nothing to release.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

```ara
const time = @import("win32.time");

fn main() u8 {
const ft = time.fileTimeFromUnixNanos(0);
if (ft != time.FILETIME_UNIX_EPOCH) {
return 1;
}
if (time.unixNanosFromFileTime(ft) != 0) {
return 2;
}
return 42;
}
```

---

## Functions

### `fn tickCount64(``)`

The monotonic tick count in milliseconds since the system started, via
`GetTickCount64`. Takes no arguments. Returns `0` off Windows (`0` is also a
legitimate value immediately after boot, so treat it as "unavailable" only
with the documented fallback in mind).


### `fn performanceCounter(``)`

The high-resolution performance counter's current value, via
`QueryPerformanceCounter`. Fails with `error.Failed` off Windows or when
the call fails.


### `fn performanceFrequency(``)`

The high-resolution performance counter's frequency in counts per second,
via `QueryPerformanceFrequency`. Fails with `error.Failed` off Windows.


### `fn systemTimeAsFileTime(``)`

The current UTC wall clock as a `FILETIME` value, via
`GetSystemTimeAsFileTime`. Takes no arguments. Returns `0` off Windows. The
resolution is the system timer tick (about 15 ms); use
`systemTimePreciseAsFileTime` when finer resolution matters.


### `fn systemTimePreciseAsFileTime(``)`

The current UTC wall clock via `GetSystemTimePreciseAsFileTime` (Windows 8+),
with sub-microsecond resolution. Returns `0` off Windows.


### `fn sleep(`ms`)`

Suspend the current thread for `ms` milliseconds via `Sleep`. A no-op off
Windows. `ms == 0` yields the CPU to another ready thread.


### `fn unixNanosFromFileTime(`file_time`)`

Convert a `FILETIME` value to nanoseconds since the Unix epoch. `0` (the
off-Windows fallback) and any value at or before the Unix epoch map to `0`
(the conversion clamps rather than going negative).


### `fn fileTimeFromUnixNanos(`nanos`)`

Convert nanoseconds since the Unix epoch to a `FILETIME` value. A negative
`nanos` (before 1970) clamps to the Unix epoch.


### `fn unixMillisFromFileTime(`file_time`)`

Convert a `FILETIME` value to whole milliseconds since the Unix epoch.


### `fn fileTimeFromUnixMillis(`millis`)`

Convert milliseconds since the Unix epoch to a `FILETIME` value.


### `fn unixNanos(`file_time`)`

Convert a `FILETIME` value to a `std.time`-style nanosecond timestamp
(the same value as `unixNanosFromFileTime`, named for call sites that think
in nanoseconds).


