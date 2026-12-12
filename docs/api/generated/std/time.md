---
title: "std.time"
description: "Generated API reference for std.time."
sidebar:
  label: "std.time"
---

# API Reference: `std.time`

Source: `time.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Typed durations, monotonic instants, and UTC calendar time.

`Duration` is a signed nanosecond span with unit conversions, checked and
saturating arithmetic, and text formatting/parsing (`1h30m`, `250ms`);
`Instant` is a monotonic point read from a `Clock`; `DateTime` is UTC
wall-clock calendar time with validation, calendar arithmetic, RFC 3339
(with fractions and offsets), and pattern-based formatting and parsing.
`UtcOffset`/`OffsetDateTime` carry a fixed offset from UTC. Never use
`Instant` for display or `DateTime` for timeouts — the wall clock can jump,
the monotonic clock cannot. Everything is allocation-free; formatting writes
into a caller buffer.

---

## Structs

### `const Duration = struct`

A span of time, backed by a signed nanosecond count. The plain `add`/`sub`
follow the language's checked arithmetic (overflow traps); use the
`checked*` forms (return `null`) or `saturating*` forms (clamp to
`Duration.max()`/`Duration.min()`) when the operands are not trusted. A
`sub` that goes negative stays negative.


**Fields:**

- `nanos`

**Methods:**

- `fn zero(...)`

  The zero-length span.

- `fn max(...)`

  The longest representable positive span (about 292 years).

- `fn min(...)`

  The longest representable negative span.

- `fn fromNanos(...)`

  Construct a `Duration` from a raw nanosecond count. Negative values are a
  negative span (not clamped).

- `fn fromMicros(...)`
- `fn fromMillis(...)`
- `fn fromSecs(...)`
- `fn fromMinutes(...)`
- `fn fromHours(...)`
- `fn fromDays(...)`
- `fn asNanos(...)`

  Whole units, truncated toward zero.

- `fn asMicros(...)`
- `fn asMillis(...)`
- `fn asSecs(...)`
- `fn asMinutes(...)`
- `fn asHours(...)`
- `fn asDays(...)`
- `fn subsecNanos(...)`

  The sub-second remainder in nanoseconds, with the sign of the span
  (`-1.5s` has `subsecNanos() == -500000000`).

- `fn add(...)`

  Sum of this span and `other`. Overflow traps; see `checkedAdd`.

- `fn sub(...)`

  Difference between this span and `other`. May be negative; overflow
  traps; see `checkedSub`.

- `fn checkedAdd(...)`

  `add`, or `null` when the sum does not fit.

- `fn checkedSub(...)`

  `sub`, or `null` when the difference does not fit.

- `fn checkedMul(...)`

  This span times `factor`, or `null` when the product does not fit.

- `fn saturatingAdd(...)`

  Sum clamped to `max()`/`min()` instead of overflowing.

- `fn saturatingSub(...)`

  Difference clamped to `max()`/`min()` instead of overflowing.

- `fn saturatingMul(...)`

  Product clamped to `max()`/`min()` instead of overflowing.

- `fn div(...)`

  This span divided by `divisor`, truncated toward zero. Returns `null`
  for a zero divisor (and for the single overflowing case, `min() / -1`).

- `fn negate(...)`

  The negated span, or `null` for `min()` (whose negation does not fit).

- `fn abs(...)`

  The absolute value, saturating `min()` to `max()`.

- `fn isZero(...)`
- `fn isNegative(...)`
- `fn eql(...)`

  True when both spans hold the same nanosecond count.

- `fn lessThan(...)`
- `fn lessOrEqual(...)`
- `fn greaterThan(...)`
- `fn greaterOrEqual(...)`
- `fn minOf(...)`

  The shorter of the two spans.

- `fn maxOf(...)`

  The longer of the two spans.

- `fn format(...)`

  Writes the span in Go-style compact form into `dest` and returns the
  bytes written, or `null` when `dest` is too small (32 bytes always
  suffice). Examples: `0s`, `250ms`, `1.5us`, `1h30m0s`, `-2m5.25s`.
  Sub-second spans use `ns`/`us`/`ms`; longer spans use `h`/`m`/`s`.


### `const Instant = struct`

A monotonic point in time — never decreases, and only meaningful within
this process (do not persist it or compare across a restart). Use for
timeouts and elapsed-time measurement; use `DateTime` for anything
user-facing or persisted, since the wall clock can jump.


**Fields:**

- `nanos`

**Methods:**

- `fn now(...)`

  Sample `clock`'s monotonic reading as an `Instant`. Borrows `clock`.

- `fn elapsed(...)`

  Duration from this instant to `clock`'s current monotonic reading. May be
  negative if `clock` went backwards (a `FakeClock` reset).

- `fn remaining(...)`

  Time left until this instant, measured on `clock`; zero once it has
  passed (never negative).

- `fn hasPassed(...)`

  True once `clock`'s monotonic reading has reached this instant.

- `fn durationSince(...)`

  Duration between an `earlier` instant and this one. Negative when `earlier`
  is actually later.

- `fn plusDuration(...)`

  A new instant `duration` after this one (negative moves it earlier).
  Overflow traps; see `saturatingPlus`.

- `fn minusDuration(...)`

  A new instant `duration` before this one.

- `fn saturatingPlus(...)`

  `plusDuration` that clamps at the end of time instead of trapping, for
  "no deadline" style sentinels.

- `fn eql(...)`

  True when both instants hold the same monotonic reading.

- `fn lessThan(...)`

  True when this instant is earlier than `other`.

- `fn lessOrEqual(...)`
- `fn greaterThan(...)`
- `fn greaterOrEqual(...)`

### `const CivilDate = struct`

**Fields:**

- `year`
- `month`
- `day`

### `const DateTime = struct`

UTC wall-clock calendar time with nanosecond precision.

The fields are public, so a value can be built unvalidated (`fromParts`,
a struct literal); `isValid` / `tryFromParts` check the calendar rules
(month 1..12, a day that exists in that month and year including leap
years, hour < 24, minute < 60, second < 60, nanos < 10^9). Everything the
library produces itself (`now`, `fromUnixNanos`, the parsers, arithmetic) is
valid. Leap seconds are not representable.

Calendar arithmetic (`addDays`, `addMonths`, `addDuration`, …) works over
the whole `i32` year range; only `toUnixNanos`/`fromUnixNanos` are limited
to the `i64`-nanosecond window of about 1677-09-21 to 2262-04-11. The type
is always UTC: use `OffsetDateTime` for a fixed offset, and note that there
is no IANA timezone database. Never use this to measure elapsed time or a
timeout — the wall clock can jump forward or backward; use `Instant` for
that instead.


**Fields:**

- `year`
- `month`
- `day`
- `hour`
- `minute`
- `second`
- `nanos`

**Methods:**

- `fn now(...)`

  Current UTC wall-clock time from `clock.nowNanos()`. Borrows `clock`.

- `fn fromUnixNanos(...)`

  Convert Unix-epoch nanoseconds (UTC) into calendar fields. Handles dates
  before 1970 via floor division.

- `fn fromUnixSecs(...)`

  Convert whole Unix seconds (UTC); valid for any `i64` that lands inside
  the `i32` year range, otherwise `null`.

- `fn fromUnixMillis(...)`

  Convert Unix milliseconds (UTC), or `null` outside the `i32` year range.

- `fn toUnixNanos(...)`

  This UTC calendar time as Unix-epoch nanoseconds. Only meaningful for
  instants inside the `i64`-nanosecond window (see the type docs); use
  `toUnixSecs` for the full range.

- `fn toUnixSecs(...)`

  Whole seconds since the Unix epoch, floored (exact for every valid
  value; ignores `nanos`).

- `fn toUnixMillis(...)`

  Whole milliseconds since the Unix epoch, floored.

- `fn formatRfc3339(...)`

  Writes RFC3339 UTC ("2026-08-22T13:04:05Z", 20 bytes, no fractional
  seconds) into `dest`. Returns bytes written, or null if `dest` is too
  small or the year is negative (outside this fixed-width format). See
  `formatRfc3339Fraction` for fractional seconds.

- `fn formatRfc3339Fraction(...)`

  RFC3339 UTC with `digits` (0..9) fractional-second digits, truncated not
  rounded: `2026-08-22T13:04:05.123Z` for `digits == 3`. Returns bytes
  written, or null for a short `dest`, a negative year, or `digits > 9`.

- `fn fromParts(...)`

  Compose a calendar time from parts with no validation; the fields are
  stored as given. Use `tryFromParts` for untrusted input.

- `fn tryFromParts(...)`

  Compose a calendar time from parts, rejecting anything `isValid`
  rejects (`error.OutOfRange`).

- `fn isValid(...)`

  True when every field is in range and the day exists in that month and
  year (so 2026-02-29 and 2026-04-31 are invalid, 2024-02-29 is valid).

- `fn weekday(...)`

  Day of the week.

- `fn dayOfYear(...)`

  Day of the year, 1-based (1 January is 1; 31 December is 365 or 366).

- `fn isLeapYear(...)`
- `fn daysInMonth(...)`

  Number of days in this value's month.

- `fn startOfDay(...)`

  Midnight (00:00:00.000000000) of the same calendar day.

- `fn addDuration(...)`

  This time `duration` later (earlier when negative), or `null` if the
  result leaves the `i32` year range.

- `fn subDuration(...)`

  This time `duration` earlier, or `null` out of range.

- `fn durationSince(...)`

  Elapsed wall-clock span from `earlier` to this value (negative if
  `earlier` is later), or `null` when it exceeds `Duration` (about 292
  years).

- `fn addDays(...)`

  Shift by whole calendar days (time of day unchanged). `null` out of range.

- `fn addMonths(...)`

  Shift by calendar months; a day past the end of the target month is
  clamped to its last day (31 January + 1 month = 28/29 February).

- `fn addYears(...)`

  Shift by calendar years (29 February clamps to 28 in a non-leap year).

- `fn compare(...)`

  Chronological comparison: -1, 0, or 1.

- `fn eql(...)`
- `fn lessThan(...)`
- `fn lessOrEqual(...)`
- `fn greaterThan(...)`
- `fn greaterOrEqual(...)`
- `fn toOffset(...)`

  This UTC time as seen under a fixed `offset` (`null` out of range).

- `fn formatMail(...)`

  Writes an RFC 5322 Date header value ("Tue, 09 Sep 2026 12:34:56 +0000",
  31 bytes) into `dest`. Always UTC (`+0000`); use
  `OffsetDateTime.formatMail` for another offset. Returns bytes written, or
  null if `dest` is too small or the date is out of range.

- `fn format(...)`

  Format with a strftime-style `pattern` (see `formatPattern` in the
  module docs): `dt.format(buf, "%Y-%m-%d %H:%M")`. UTC; `%z` is `+0000`.


### `const UtcOffset = struct`

A fixed offset from UTC in whole seconds, east positive (`+02:00` is 7200).
There is no timezone database: an offset does not know about daylight
saving changes. `UtcOffset.local` asks the host C library for the offset in
force at one moment.


**Fields:**

- `secs`

**Methods:**

- `fn utc(...)`
- `fn fromSecs(...)`

  An offset from seconds east of UTC; `null` unless strictly inside
  (-24h, +24h).

- `fn fromHoursMinutes(...)`

  An offset from a sign and hour/minute parts (`fromHoursMinutes(true, 5,
  30)` is `-05:30`); `null` for hours > 23 or minutes > 59.

- `fn localAt(...)`

  The host's local offset at the Unix instant `unix_secs`, from the C
  library's timezone rules (TZ, /etc/localtime). Falls back to UTC when
  the host cannot say or the result is not a valid offset.

- `fn local(...)`

  The host's local offset right now according to `clock`.

- `fn asSecs(...)`
- `fn isUtc(...)`
- `fn eql(...)`
- `fn format(...)`

  Writes `+hh:mm` (or `+hhmm` when `colon` is false) into `dest`.


### `const OffsetDateTime = struct`

A calendar time together with the fixed offset it is expressed in.
`local` holds the wall-clock fields as a person in that offset would read
them; `toUtc` / `toUnixSecs` give the absolute instant.


**Fields:**

- `local`
- `offset`

**Methods:**

- `fn now(...)`

  The current time under `offset`.

- `fn fromUnixNanos(...)`

  Unix-epoch nanoseconds seen under `offset`.

- `fn toUtc(...)`

  The same instant as UTC, or `null` out of range.

- `fn toUnixSecs(...)`

  Whole Unix seconds of the absolute instant, floored.

- `fn toUnixNanos(...)`

  Unix nanoseconds of the absolute instant, or `null` outside the
  `i64`-nanosecond window.

- `fn withOffset(...)`

  Re-express the same instant under a different offset.

- `fn sameInstant(...)`

  True when both values are the same absolute instant, whatever their
  offsets.

- `fn formatRfc3339(...)`

  RFC3339 with `digits` (0..9) fractional digits and the offset spelled
  `Z` for UTC or `+hh:mm` otherwise.

- `fn formatMail(...)`

  RFC 5322 Date header value under this value's own offset.

- `fn format(...)`

  strftime-style formatting; `%z` and `%Z` report this value's offset.


## Functions

### `fn parseDuration(`text`)`

Parse a duration such as `90s`, `1.5h`, `2h45m`, `-250ms`, or `1d12h`.

Grammar: an optional sign, then one or more `<decimal><unit>` groups; units
are `ns`, `us`, `ms`, `s`, `m`, `h`, and `d` (24 hours). The bare string
`0` is also accepted. Fractions are honoured to nanosecond precision (finer
digits are truncated). Returns `Invalid` for bad shape or an unknown unit
and `OutOfRange` when the total does not fit `i64` nanoseconds.


### `fn checkedAddI64(`a, b`)`

### `fn checkedMulI64(`a, k`)`

### `fn writeDecimal(`dest, whole, frac, digits`)`

Writes `whole` and, when `digits > 0`, `.` plus `frac` zero-padded to
`digits` places with trailing zeros trimmed (no point when all zero).


### `fn floorDivI64(`a, b`)`

### `fn floorModI64(`a, b`)`

### `fn daysFromCivil(`year, month, day`)`

### `fn civilFromDays(`z_in`)`

### `fn isLeapYearI64(`year`)`

### `fn daysInMonthI64(`year, month`)`

### `fn monthOf(`month`)`

### `fn civilSecs(`dt`)`

### `fn civilSecsOf(`dt`)`

### `fn fromCivilSecs(`secs, nanos`)`

### `fn writeOffset(`dest, off_secs, colon`)`

`+hh:mm` / `+hhmm` into `dest`.


### `fn writeFraction(`dest, nanos, digits`)`

`.` plus the first `digits` of the 9-digit zero-padded `nanos`; nothing
when `digits` is 0.


### `fn writeI64(`dest, value`)`

### `fn formatRfc3339Impl(`dt, off_secs, dest, digits`)`

### `fn formatPatternImpl(`dt, off_secs, dest, pattern`)`

strftime-style formatting. Supported conversions:

| spec | meaning |
| --- | --- |
| `%Y` `%y` | year (4 digits, non-negative) / last two digits |
| `%m` `%d` `%e` | month 01-12, day 01-31, day space-padded |
| `%H` `%I` `%M` `%S` | hour 00-23, hour 01-12, minute, second |
| `%p` | `AM`/`PM` |
| `%f` `%L` | nanoseconds (9 digits) / milliseconds (3 digits) |
| `%b` `%B` `%a` `%A` | month and weekday names, abbreviated / full |
| `%j` `%u` `%w` | day of year 001-366, ISO weekday 1-7, weekday 0-6 (Sun=0) |
| `%s` | Unix seconds |
| `%z` `%Z` | `+hhmm` / `UTC` or `+hh:mm` |
| `%F` `%T` | `%Y-%m-%d` / `%H:%M:%S` |
| `%%` | a literal `%` |

An unknown conversion, a short `dest`, an invalid date, or a negative year
yields `null`.


### `fn readDigits(`text, pos, min, max`)`

Reads between `min` and `max` ASCII digits at `pos`, advancing it.


### `fn expectByte(`text, pos, byte`)`

### `fn lowerAscii(`c`)`

### `fn matchWord(`text, pos, word`)`

Case-insensitively consumes `word` at `pos`.


### `fn readMonthName(`text, pos`)`

Consumes a month name (full or three-letter) and returns 1..12.


### `fn readWeekdayName(`text, pos`)`

Consumes a weekday name (full or three-letter) and returns 0..6 (Sun=0).


### `fn weekdayFullName(`d`)`

### `fn readOffset(`text, pos`)`

Reads `Z`/`z`, `+hh:mm`, `+hhmm`, or `+hh` into seconds east of UTC.


### `fn readFraction(`text, pos`)`

Reads one-or-more fraction digits after the point, scaled to nanoseconds
(digits past the ninth are dropped).


### `fn finishParse(`local, off_secs`)`

### `fn parseRfc3339Offset(`text`)`

Parses RFC 3339 / ISO 8601 `date-time` keeping its offset:
`2026-09-09T12:34:56Z`, `2026-09-09t12:34:56.789+02:00`. The `T` and `Z`
may be lower case; fractional seconds may have any number of digits (only
the first nine are kept); an offset is `Z` or `±hh:mm`. Leap seconds
(`:60`) and years before 0000 are rejected with `OutOfRange`.


### `fn parseRfc3339(`text`)`

Parses RFC 3339 and normalises to UTC. Accepts everything
`parseRfc3339Offset` does (so `2026-09-09T14:34:56+02:00` becomes
`12:34:56` UTC) plus anything `DateTime.formatRfc3339` produces.


### `fn parseOffsetDateTime(`text, pattern`)`

Parses `text` against a strftime-style `pattern`, keeping any `%z` offset.

Conversions: `%Y` (4 digits), `%m` `%d` `%H` `%I` `%M` `%S` (1-2 digits),
`%e` (optional leading space), `%p` (AM/PM), `%f` (fraction digits,
nanoseconds), `%L` (exactly three millisecond digits), `%b` `%B` (month name, full
or three letters, any case), `%a` `%A` (weekday name, read and ignored),
`%z` (`Z`, `±hh:mm`, `±hhmm`), `%Z` (`UTC`/`GMT`/`Z` or an offset), `%F`,
`%T`, `%%`. Any other pattern byte must match literally. Fields the
pattern does not mention default to 1970-01-01 00:00:00 UTC. Returns
`Invalid` on a mismatch or leftover input and `OutOfRange` when the
fields do not form a real date (31 February, hour 24, …).


### `fn parseDateTime(`text, pattern`)`

`parseOffsetDateTime` normalised to UTC.


### `fn writeByte(`dest, byte`)`

### `fn writeZeroPadded(`dest, value, width`)`

### `fn writeBytes(`dest, src`)`

### `fn weekdayName(`day`)`

### `fn monthName(`month`)`

## Submodules

- [`std.time.clock`](/docs/api/generated/std/time/clock)
- [`std.time.epoch`](/docs/api/generated/std/time/epoch)
- [`std.time.ratelimit`](/docs/api/generated/std/time/ratelimit)
- [`std.time.stopwatch`](/docs/api/generated/std/time/stopwatch)
- [`std.time.timer`](/docs/api/generated/std/time/timer)
- [`std.time.tzdata`](/docs/api/generated/std/time/tzdata)

