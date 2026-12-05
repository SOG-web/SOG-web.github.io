---
title: "std.time.epoch"
description: "Generated API reference for std.time.epoch."
sidebar:
  label: "std.time.epoch"
---

# API Reference: `std.time.epoch`

Source: `time/epoch.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Calendar math over Unix epoch days and seconds (UTC, proleptic Gregorian).

The epoch is 1970-01-01T00:00:00Z, a Thursday: `EpochDay` counts whole days
from it and `EpochSeconds` counts seconds. Every conversion is pure integer
math, exact across the full i64 range and independent of the host timezone.
Wall-clock reads go through the `Clock` capability, so callers stay in
charge of which clock they measure against.

---

## Structs

### `const MonthAndDay = struct`

A month and the day within it.


**Fields:**

- `month`
- `day_index`

**Methods:**

- `fn dayNumber(...)`

  One-based day of the month (1 to 31).


### `const YearAndDay = struct`

A year and the zero-based day within it.


**Fields:**

- `year`
- `day`

**Methods:**

- `fn calculateMonthDay(...)`

  Month and day within it for this year-day.

- `fn month(...)`

  Month containing this year-day.

- `fn dayOfYear(...)`

  One-based day of the year (1 to 366).


### `const CivilDate = struct`

**Fields:**

- `year`
- `month`
- `day`

### `const EpochDay = struct`

Days since the epoch (1970-01-01); negative before it.


**Fields:**

- `day`

**Methods:**

- `fn calculateYearDay(...)`

  Year and zero-based day of year for this epoch day.

- `fn getDayOfWeek(...)`

  Day of the week for this epoch day.


### `const DaySeconds = struct`

Seconds since midnight; the time-of-day part of an `EpochSeconds` value.


**Fields:**

- `secs`

**Methods:**

- `fn getHoursIntoDay(...)`

  Hours past midnight (0 to 23).

- `fn getMinutesIntoHour(...)`

  Minutes past the hour (0 to 59).

- `fn getSecondsIntoMinute(...)`

  Seconds past the minute (0 to 59).


### `const EpochSeconds = struct`

Seconds since the epoch (1970-01-01T00:00:00Z); negative before it.


**Fields:**

- `secs`

**Methods:**

- `fn getEpochDay(...)`

  Whole-day part as an `EpochDay`.

- `fn getDaySeconds(...)`

  Time-of-day part as `DaySeconds`.


## Functions

### `fn isLeapYear(`year`)`

True for Gregorian leap years (divisible by 4, except centuries not
divisible by 400). Works for negative (BCE) years too.


### `fn getDaysInYear(`year`)`

Number of days in `year` (365 or 366).


### `fn getDaysInMonth(`year, month`)`

Number of days in `month` of `year` (28-31).


### `fn nextMonth(`month`)`

### `fn floorDivI64(`a, b`)`

### `fn floorModI64(`a, b`)`

### `fn daysFromCivil(`year, month, day`)`

### `fn civilFromDays(`z_in`)`

### `fn epochDayToYearDay(`day`)`

Year and zero-based day of year containing `day` (days since 1970-01-01).


### `fn epochDayToDayOfWeek(`day`)`

Day of the week for `day` (days since 1970-01-01). Epoch day 0 is a
Thursday.


### `fn getDayOfWeek(`year, month, day`)`

Day of the week for a civil date (proleptic Gregorian).


### `fn getMonth(`year_day`)`

Month containing `year_day`.


### `fn epochSecondsToEpochDay(`secs`)`

Whole-day part of `secs` seconds since the epoch (floor division, so
negative times round toward the past).


### `fn epochDayToEpochSeconds(`day`)`

Seconds since the epoch at the start of `day`.


### `fn monthName(`month`)`

Full English month name.


### `fn dayName(`day`)`

Full English day-of-week name.


### `fn timestamp(`clock`)`

Seconds since the Unix epoch from `clock`'s wall time (floored toward the
past across the epoch).


### `fn milliTimestamp(`clock`)`

Milliseconds since the Unix epoch from `clock`'s wall time.


### `fn nanoTimestamp(`clock`)`

Nanoseconds since the Unix epoch from `clock`'s wall time.


## Enums

### `const Month = enum`

- `.jan`
- `.feb`
- `.mar`
- `.apr`
- `.may`
- `.jun`
- `.jul`
- `.aug`
- `.sep`
- `.oct`
- `.nov`
- `.dec`

### `const Weekday = enum`

- `.sunday`
- `.monday`
- `.tuesday`
- `.wednesday`
- `.thursday`
- `.friday`
- `.saturday`

