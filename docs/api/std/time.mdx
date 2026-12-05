---
title: Time
description: std.time — measure elapsed time, work with durations, read and format dates, sleep, and keep tests deterministic with a fake clock.
sidebar:
  label: Time
  icon: clock
  order: 8
---

`std.time` answers four everyday questions:

1. **How long did that take?** Or: has my timeout run out yet?
2. **How long is this span of time?** `90 seconds`, `1h30m`, `250ms`.
3. **What is the date and time?** And how do I show it, store it, or read it back?
4. **How do I test code that depends on time without waiting?**

Everything here is allocation-free. Functions that produce text write into a buffer
you provide.

## When to reach for it

There are two different kinds of "now", and mixing them up is the most common time
bug. Computers keep both:

- The **monotonic clock** only ever moves forward, like a stopwatch. It has no
  connection to the calendar. Use it to measure *how long* something took or to decide
  *when to give up*.
- The **wall clock** is the date and time on the wall. A person, a network time sync,
  or a daylight-saving change can move it backward or forward at any moment. Use it to
  *show*, *store*, or *send* a date.

| You want to | Use | Why |
| --- | --- | --- |
| Measure how long code took | `Instant` and `Duration` | Monotonic: cannot jump backward |
| Wait up to 5 seconds, then give up | `Instant` and `Duration` | Same |
| Describe a length of time | `Duration` | A plain count of nanoseconds |
| Log, store, or display the date and time | `DateTime` | Wall clock, always UTC |
| Show a time in someone's offset (`+02:00`) | `OffsetDateTime` | UTC time plus a fixed offset |
| Turn a date into text, or text into a date | `DateTime.format`, `parseRfc3339`, `parseDateTime` | See Formatting and parsing |
| Test time-dependent code instantly | `FakeClock` | You move the clock by hand |
| Calendar math on raw Unix seconds | `std.time.epoch` | Whole numbers only |

:::warning[The golden rule]
Never use `DateTime` for a timeout, and never use `Instant` for a date you show to a
person or save to disk. The monotonic clock restarts from an arbitrary point every time
the program runs, so an `Instant` means nothing after a restart.
:::

## Import

```ara
const time = @import("std.time.time");
const clocks = @import("std.time.clock");
const timer = @import("std.time.timer");
const stopwatch = @import("std.time.stopwatch");
const epoch = @import("std.time.epoch");
```

| Module | What is in it |
| --- | --- |
| `std.time.time` | `Duration`, `Instant`, `DateTime`, `UtcOffset`, `OffsetDateTime`, `ParseError`, and the parse functions |
| `std.time.clock` | The `Clock` interface, `SystemClock`, `FakeClock`, `fakeClockAdvance`, `sleepNanos` |
| `std.time.timer` | `OsTimer` (blocking sleep) and `ElapsedTimer` |
| `std.time.stopwatch` | `Stopwatch` (start, stop, lap) |
| `std.time.epoch` | Calendar math on raw Unix seconds and days |

## A first example

A program receives a clock from the runtime as `app.clock`. This example uses the
three main ideas: a monotonic measurement, a readable duration, and a parsed and
re-formatted date.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn main(app: *process.App) u8 {
    // 1. Measure with the monotonic clock.
    const start = time.Instant.now(app.clock);
    // ... do some work here ...
    const took = start.elapsed(app.clock);
    if (took.isNegative()) return 1; // never happens: monotonic time can't go back

    // 2. A Duration prints as readable text.
    const timeout = time.Duration.fromMinutes(90);
    var buf: [64]u8 = [0];
    const n = timeout.format(buf[0..]) orelse return 2;
    app.console.print(buf[0..n]);
    app.console.print("\n");

    // 3. Read a date (here written in UTC+2) and print it as UTC.
    const when = time.parseRfc3339("2026-09-09T14:34:56+02:00") catch return 3;
    const m = when.format(buf[0..], "%A %d %B %Y, %H:%M UTC") orelse return 4;
    app.console.print(buf[0..m]);
    app.console.print("\n");
    return 0;
}
```

```text
1h30m0s
Wednesday 09 September 2026, 12:34 UTC
```

Three things to notice:

- Almost every function that can fail returns an *optional* (`?T`, handled with
  `orelse`) or an *error union* (`E!T`, handled with `catch`). Nothing here discards bad
  input silently.
- Text-producing functions return how many bytes they wrote, or `null` if your buffer
  was too small. Print `buf[0..n]`.
- `app.clock` is a *capability*: the program is handed a clock instead of reaching for
  a global one. That is what makes testing with a fake clock possible.

## Key types and functions

### Clocks

A `Clock` answers two questions: what the wall clock says (`nowNanos()`, nanoseconds
since 1970-01-01 00:00:00 UTC) and what the monotonic clock says (`monotonicNanos()`).
It also has `sleepNanos(nanos)` and `sleepUntil(deadline)`. Most code never calls these
directly; it passes the clock to `Instant.now(clock)` or `DateTime.now(clock)`.

| Clock | Use it for |
| --- | --- |
| `app.clock` | The real system clock, handed to your program by `runtime.process`. Use it in `main`. |
| `SystemClock {}` | The same real clock when you have no `app` (tests, small tools). |
| `FakeClock { .mono = 0, .wall = 0 }` | A clock you advance by hand with `fakeClockAdvance`. It never waits. |

Functions that need the time should take a `*const dyn Clock` parameter rather than
creating a `SystemClock` inside. The caller then decides which clock to use, and a test
can pass a `FakeClock`.

### The types

| Name | What it is | Can it fail |
| --- | --- | --- |
| `Duration` | A signed count of nanoseconds, about 292 years either way. Constructors `fromNanos`, `fromMicros`, `fromMillis`, `fromSecs`, `fromMinutes`, `fromHours`, `fromDays`, `zero`, `max`, `min`. Readers `asNanos` through `asDays`, `subsecNanos`. | Plain arithmetic traps on overflow; `checked*` returns `null`; `saturating*` clamps |
| `Instant` | A point on the monotonic clock. `now`, `elapsed`, `remaining`, `hasPassed`, `durationSince`, `plusDuration`, `minusDuration`, `saturatingPlus`, and comparisons. | `plusDuration` traps on overflow |
| `DateTime` | A UTC date and time with fields `year`, `month` (1 to 12), `day`, `hour`, `minute`, `second`, `nanos` (0 to 999,999,999). | `tryFromParts`, parsing: `ParseError` |
| `UtcOffset` | A fixed offset from UTC, strictly inside plus or minus 24 hours. `utc`, `fromSecs`, `fromHoursMinutes`, `local`, `localAt`. | `null` outside the range |
| `OffsetDateTime` | The same instant written with an offset: fields `local` and `offset`. | `null` on range errors |
| `OsTimer`, `ElapsedTimer` | Blocking sleep; a start-point timer with `read`, `lap`, `reset`. | no |
| `Stopwatch` | `new(clock)`, `start`, `stop`, `elapsed`, `lap`, `reset`, `running`. | no |
| `parseDuration`, `parseRfc3339`, `parseRfc3339Offset`, `parseDateTime`, `parseOffsetDateTime` | Text to a value. | `ParseError.Invalid` (wrong shape), `ParseError.OutOfRange` (not a real value) |

## Common patterns

### Durations

A `Duration` is a signed number of **nanoseconds** (a billionth of a second). Construct
with the unit you have and read back in the unit you want. Reading **truncates toward
zero**: it drops the remainder and does not round.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn main(app: *process.App) u8 {
    const d = time.Duration.fromMillis(2500); // 2.5 seconds

    if (d.asSecs() != 2) return 1;       // whole seconds, truncated
    if (d.asMillis() != 2500) return 2;
    if (d.asNanos() != 2500000000) return 3;
    if (d.subsecNanos() != 500000000) return 4; // the leftover half second

    // Larger units
    if (time.Duration.fromMinutes(2).asSecs() != 120) return 5;
    if (time.Duration.fromHours(1).asMinutes() != 60) return 6;
    if (time.Duration.fromDays(1).asHours() != 24) return 7;

    // Negative durations are fine, and they truncate toward zero too.
    if (time.Duration.fromMillis(-1999).asSecs() != -1) return 8;

    app.console.print("ok\n");
    return 0;
}
```

```text
ok
```

`add` and `sub` combine durations. `lessThan`, `lessOrEqual`, `greaterThan`,
`greaterOrEqual`, and `eql` compare them. `minOf` and `maxOf` pick one.

### Overflow: three ways to handle it

A 64-bit nanosecond count overflows if you multiply a huge value. The module offers
three styles so you can pick what fits:

| Style | Methods | What happens on overflow |
| --- | --- | --- |
| Plain | `add`, `sub`, `fromSecs`, and the other constructors | The program **traps**: it stops with `panic: checked arithmetic overflow`. Fine for small, trusted values. |
| Checked | `checkedAdd`, `checkedSub`, `checkedMul` | Returns `null`. Use for input you do not control. |
| Saturating | `saturatingAdd`, `saturatingSub`, `saturatingMul` | Clamps to `Duration.max()` or `Duration.min()`. Handy for "no timeout". |

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn main(app: *process.App) u8 {
    const huge = time.Duration.max();
    const one = time.Duration.fromNanos(1);

    // Checked: tells you it didn't fit.
    if (huge.checkedAdd(one) != null) return 1;

    // Saturating: stays at the ceiling instead.
    if (!huge.saturatingAdd(one).eql(time.Duration.max())) return 2;

    // Checked is also how you safely scale a user-supplied count.
    const per_item = time.Duration.fromMillis(250);
    const total = per_item.checkedMul(40) orelse return 3;
    if (total.asSecs() != 10) return 4;

    // Division can't divide by zero: you get null.
    if (per_item.div(0) != null) return 5;

    app.console.print("ok\n");
    return 0;
}
```

```text
ok
```

`negate()` and `div()` return `null` for the one case that cannot be represented
(`min()` negated, or `min() / -1`). `abs()` turns `min()` into `max()` rather than
overflowing.

### Duration as text

`format` writes a compact, readable form in the style Go uses:

| Value | Text |
| --- | --- |
| zero | `0s` |
| 1,500 nanoseconds | `1.5us` |
| 250 milliseconds | `250ms` |
| 90 seconds | `1m30s` |
| 90 minutes | `1h30m0s` |
| 2 days | `48h0m0s` |
| minus 1.5 seconds | `-1.5s` |

`parseDuration` reads text back. It accepts an optional `+` or `-`, then one or more
`<number><unit>` groups. Units are `ns`, `us`, `ms`, `s`, `m`, `h`, and `d` (a day is
exactly 24 hours). Numbers may have a fraction.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn show(app: *process.App, d: time.Duration) void {
    var buf: [40]u8 = [0];
    const n = d.format(buf[0..]) orelse return;
    app.console.print(buf[0..n]);
    app.console.print("\n");
}

fn main(app: *process.App) u8 {
    const a = time.parseDuration("1.5h") catch return 1;
    show(app, a);
    const b = time.parseDuration("2h45m") catch return 2;
    show(app, b);
    const c = time.parseDuration("-250ms") catch return 3;
    show(app, c);
    const d = time.parseDuration("1d12h") catch return 4;
    show(app, d);

    // Bad input is an error, never a silent zero.
    time.parseDuration("5") catch {
        app.console.print("rejected: a unit is required\n");
        return 0;
    };
    return 5;
}
```

```text
1h30m0s
2h45m0s
-250ms
36h0m0s
rejected: a unit is required
```

`parseDuration` fails with `error.Invalid` for the wrong shape or an unknown unit
(`"5"`, `"5x"`, `"1 h"`, `""`) and with `error.OutOfRange` when the total does not
fit (`"9999999999h"`). That makes it safe for config files and flags such as
`--timeout=30s`.

### Measure how long something took

An `Instant` is a point on the monotonic clock. It is meaningful only inside the
running program: do not print it, save it, or send it to another machine.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");
const timer = @import("std.time.timer");

fn main(app: *process.App) u8 {
    var sleeper = timer.OsTimer {};
    const start = time.Instant.now(app.clock);

    sleeper.sleep(time.Duration.fromMillis(20)); // stand-in for real work

    const took = start.elapsed(app.clock);
    if (took.lessThan(time.Duration.fromMillis(20))) return 1;
    app.console.print("took at least 20ms\n");
    return 0;
}
```

```text
took at least 20ms
```

### Give up after a deadline

A *deadline* is "the `Instant` when I stop waiting". Compute it once, then ask whether
it has passed or how much time is left:

| Method | Meaning |
| --- | --- |
| `start.plusDuration(d)` | The `Instant` `d` after `start`. Use it to build a deadline. |
| `deadline.hasPassed(clock)` | `true` once the deadline has been reached. |
| `deadline.remaining(clock)` | Time left. Never negative: zero once the deadline is past. |
| `start.elapsed(clock)` | Time since `start`. |
| `later.durationSince(earlier)` | The `Duration` between two `Instant`s. |
| `saturatingPlus(d)` | Like `plusDuration`, but clamps instead of trapping. Good for "no deadline". |

This function polls until something becomes true or time runs out. It accepts any
`Clock`, which makes it testable.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");
const clocks = @import("std.time.clock");

/// Calls `ready` until it returns true, or gives up after `limit`.
fn waitUntil(
    clock: *const dyn clocks.Clock,
    limit: time.Duration,
    ready: fn () bool,
) bool {
    const deadline = time.Instant.now(clock).plusDuration(limit);
    while (!deadline.hasPassed(clock)) {
        if (ready()) return true;
        clock.sleepNanos(1000000); // pause 1ms between checks
    }
    return false;
}

fn never() bool {
    return false;
}

fn always() bool {
    return true;
}

fn main(app: *process.App) u8 {
    const limit = time.Duration.fromMillis(30);
    if (!waitUntil(app.clock, limit, always)) return 1;
    if (waitUntil(app.clock, limit, never)) return 2;
    app.console.print("ok\n");
    return 0;
}
```

```text
ok
```

### Sleeping, timers, and stopwatches

- **Sleep.** `OsTimer {}` implements the `Timer` capability. `sleep(duration)` blocks
  the current thread for at least that long; a zero or negative duration returns at
  once. There is no event-loop timer here: this blocks.
- **ElapsedTimer.** Measures from a start point: `ElapsedTimer.start(clock)`,
  `read()` (total nanoseconds since the start), `lap()` (nanoseconds since the previous
  lap), and `reset()`. It reads the monotonic clock, so it never goes backward.
- **Stopwatch.** `Stopwatch.new(clock)`, then `start()`, `stop()`, `elapsed()`,
  `lap()`, `reset()`, and `running()`. `start()` always begins a fresh measurement,
  `stop()` freezes the total, and calling `stop()` twice is harmless.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");
const timer = @import("std.time.timer");
const stopwatch = @import("std.time.stopwatch");

fn main(app: *process.App) u8 {
    var sleeper = timer.OsTimer {};

    var elapsed = timer.ElapsedTimer.start(app.clock);
    sleeper.sleep(time.Duration.fromMillis(10));
    const first_lap = elapsed.lap();     // time for the first 10ms
    sleeper.sleep(time.Duration.fromMillis(10));
    const second_lap = elapsed.lap();    // time for the second 10ms
    if (first_lap < 10000000 or second_lap < 10000000) return 1;
    if (elapsed.read() < 20000000) return 2;

    var watch = stopwatch.Stopwatch.new(app.clock);
    watch.start();
    sleeper.sleep(time.Duration.fromMillis(10));
    watch.stop();
    const frozen = watch.elapsed();
    sleeper.sleep(time.Duration.fromMillis(10));
    if (watch.elapsed() != frozen) return 3; // stopped means frozen

    app.console.print("ok\n");
    return 0;
}
```

```text
ok
```

### Testing time-dependent code

Waiting for real time makes tests slow and flaky. Because your code takes a `Clock`, a
test can hand it a `FakeClock`, whose time moves only when you say so:
`fakeClockAdvance(&clock, nanos)` moves both its clocks forward. A `FakeClock`'s
`sleepNanos` returns at once and does **not** advance time, so a loop that sleeps and
re-checks needs the *test* to advance the clock. The program below shows that a
5-second deadline is not reached after 3 seconds and is reached after 6, in no real
time.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");
const clocks = @import("std.time.clock");

fn main(app: *process.App) u8 {
    var fake = clocks.FakeClock { .mono = 0, .wall = 0 };
    const clock: *const dyn clocks.Clock = &fake;

    const deadline = time.Instant.now(clock).plusDuration(time.Duration.fromSecs(5));

    clocks.fakeClockAdvance(&fake, 3000000000); // pretend 3 seconds passed
    if (deadline.hasPassed(clock)) return 1;
    if (deadline.remaining(clock).asSecs() != 2) return 2;

    clocks.fakeClockAdvance(&fake, 3000000000); // 3 more
    if (!deadline.hasPassed(clock)) return 3;
    if (!deadline.remaining(clock).isZero()) return 4;

    app.console.print("ok\n");
    return 0;
}
```

```text
ok
```

### Dates and times of day

`DateTime` is always **UTC**, the reference clock with no daylight saving.

| From | Use |
| --- | --- |
| The current wall clock | `DateTime.now(clock)` |
| Unix time (seconds, milliseconds, or nanoseconds since 1970-01-01 UTC) | `fromUnixSecs`, `fromUnixMillis`, `fromUnixNanos` |
| Separate numbers you trust | `fromParts(y, mo, d, h, mi, s)` (no checks) |
| Separate numbers you do not trust | `tryFromParts(y, mo, d, h, mi, s)` (checked) |
| Text | `parseRfc3339`, `parseDateTime` |

Back to numbers with `toUnixSecs`, `toUnixMillis`, and `toUnixNanos`.

`fromParts` stores exactly what you give it, so it will build "31 February" or
"month 13". Use `tryFromParts` (it returns `error.OutOfRange`) or `isValid()` for
anything from a user, file, or network. The checks are the real calendar rules,
including leap years.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn main(app: *process.App) u8 {
    // 2024 was a leap year, 2026 is not.
    const leap = time.DateTime.tryFromParts(2024, 2, 29, 0, 0, 0) catch return 1;
    if (leap.day != 29) return 2;

    time.DateTime.tryFromParts(2026, 2, 29, 0, 0, 0) catch {
        app.console.print("2026-02-29 does not exist\n");
        return 0;
    };
    return 3;
}
```

```text
2026-02-29 does not exist
```

Values the library creates for you (`now`, the `fromUnix*` functions, parsing, and
arithmetic) are always valid. Leap seconds (`:60`) cannot be represented.

Looking at a date: `weekday()` (`.sunday` to `.saturday`), `dayOfYear()` (1 for 1
January), `isLeapYear()`, `daysInMonth()`, and `startOfDay()`.

There are two kinds of "add", and they answer different questions:

- **Exact time.** `addDuration` and `subDuration` move by a fixed number of
  nanoseconds. "Add 36 hours" is always 36 hours.
- **Calendar time.** `addDays`, `addMonths`, and `addYears` move by calendar units.
  Months differ in length, so `addMonths` **clamps** to the last day of the target
  month: 31 January plus one month is 28 February (29 in a leap year).

Every one returns `null` if the result would leave the supported year range (about
plus or minus 2 billion years), so a hostile input cannot wrap around.
`durationSince(earlier)` gives the `Duration` between two dates.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn show(app: *process.App, dt: time.DateTime) void {
    var buf: [40]u8 = [0];
    const n = dt.format(buf[0..], "%F %T") orelse return;
    app.console.print(buf[0..n]);
    app.console.print("\n");
}

fn main(app: *process.App) u8 {
    const start = time.DateTime.tryFromParts(2026, 1, 31, 10, 0, 0) catch return 1;

    // Calendar arithmetic: clamps to the end of February.
    const feb = start.addMonths(1) orelse return 2;
    show(app, feb);                       // 2026-02-28 10:00:00

    // Exact arithmetic: 36 hours is 36 hours.
    const later = start.addDuration(time.Duration.fromHours(36)) orelse return 3;
    show(app, later);                     // 2026-02-01 22:00:00

    // Crossing a year boundary just works.
    const nye = time.DateTime.tryFromParts(2026, 12, 31, 23, 59, 59) catch return 4;
    const next = nye.addDuration(time.Duration.fromSecs(1)) orelse return 5;
    show(app, next);                      // 2027-01-01 00:00:00

    // How far apart are two dates?
    const gap = later.durationSince(start) orelse return 6;
    if (gap.asHours() != 36) return 7;

    // Compare chronologically.
    if (!start.lessThan(later)) return 8;
    if (start.weekday() != .saturday) return 9;
    return 0;
}
```

```text
2026-02-28 10:00:00
2026-02-01 22:00:00
2027-01-01 00:00:00
```

:::note[Range of absolute times]
`toUnixNanos` and `fromUnixNanos` use a 64-bit nanosecond count, which covers only
1677-09-21 to 2262-04-11, and `durationSince` returns `null` if the gap is more than
about 292 years. Everything else (`addDays`, `addMonths`, `toUnixSecs`, and so on)
works across the whole year range. When in doubt, use whole seconds.
:::

### Offsets and local time

UTC is the right thing to store and compare. People read local time. A **UTC offset**
is how far a place is ahead of (plus) or behind (minus) UTC: India is `+05:30`, New
York in summer is `-04:00`.

- `UtcOffset.utc()`, `fromSecs(7200)`, and `fromHoursMinutes(negative, hours, minutes)`
  build an offset. They return `null` unless it is strictly inside plus or minus 24
  hours.
- `dt.toOffset(offset)` gives an `OffsetDateTime`: the same instant, written with the
  wall-clock fields of that offset.
- `UtcOffset.local(clock)` asks the operating system for the offset in force right now
  on this machine, and `UtcOffset.localAt(unix_secs)` for any moment you pick. Both
  include daylight saving and honor the `TZ` environment variable.

An `OffsetDateTime` has `local` (the fields as a person there reads them) and `offset`.
It converts back with `toUtc()`, `toUnixSecs()`, or `toUnixNanos()`, changes viewpoint
with `withOffset(other)`, and `sameInstant(other)` tells you whether two values are the
same moment whatever their offsets.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn main(app: *process.App) u8 {
    // 11:30 PM UTC on New Year's Eve...
    const utc = time.DateTime.tryFromParts(2026, 12, 31, 23, 30, 0) catch return 1;

    // ...is already the next morning in a +02:00 place.
    const plus2 = time.UtcOffset.fromHoursMinutes(false, 2, 0) orelse return 2;
    const there = utc.toOffset(plus2) orelse return 3;

    var buf: [40]u8 = [0];
    const n = there.formatRfc3339(buf[0..], 0) orelse return 4;
    app.console.print(buf[0..n]);
    app.console.print("\n");

    // Same moment, different clock face.
    const minus8 = time.UtcOffset.fromHoursMinutes(true, 8, 0) orelse return 5;
    const west = there.withOffset(minus8) orelse return 6;
    const m = west.formatRfc3339(buf[0..], 0) orelse return 7;
    app.console.print(buf[0..m]);
    app.console.print("\n");
    if (!west.sameInstant(there)) return 8;
    return 0;
}
```

```text
2027-01-01T01:30:00+02:00
2026-12-31T15:30:00-08:00
```

:::warning[No timezone database]
An offset is a fixed number, not a zone. `UtcOffset.local` tells you what the offset is
at one moment; it does not know that it changes next spring. Names such as
`America/New_York` (the IANA timezone database) are not part of `std.time`. To show
"the local time next month", ask for `localAt` that month.
:::

### Formatting and parsing

Dates travel as text: in logs, JSON, HTTP headers, and databases. Two standard shapes
are built in, and a pattern language covers the rest.

**RFC 3339** is the standard internet timestamp: `2026-09-09T12:34:56Z`, or with
fractions and an offset, `2026-09-09T14:34:56.25+02:00`. Use it whenever you have a
choice.

| Operation | Notes |
| --- | --- |
| `dt.formatRfc3339(buf)` | Fixed 20 bytes: `2026-09-09T12:34:56Z` |
| `dt.formatRfc3339Fraction(buf, n)` | Adds `n` (0 to 9) fractional digits, truncated not rounded |
| `odt.formatRfc3339(buf, n)` | Writes `Z` for UTC, otherwise `+hh:mm` |
| `parseRfc3339(text)` | Reads any valid RFC 3339 and returns a UTC `DateTime` |
| `parseRfc3339Offset(text)` | The same, but keeps the offset as an `OffsetDateTime` |

The parser accepts a lower-case `t` and `z` and any number of fractional digits (it
keeps the first nine). It rejects non-existent dates such as `2026-02-29`, month 13,
hour 24, and a leap second.

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn main(app: *process.App) u8 {
    var buf: [48]u8 = [0];

    // Offsets are converted to UTC.
    const a = time.parseRfc3339("2026-09-09T14:34:56+02:00") catch return 1;
    const n = a.formatRfc3339(buf[0..]) orelse return 2;
    app.console.print(buf[0..n]);
    app.console.print("\n");

    // Fractions survive a round trip.
    const b = time.parseRfc3339("2026-09-09T12:34:56.123456789Z") catch return 3;
    const m = b.formatRfc3339Fraction(buf[0..], 3) orelse return 4;
    app.console.print(buf[0..m]);
    app.console.print("\n");

    // Bad input is an error, not a guess.
    time.parseRfc3339("2026-02-29T00:00:00Z") catch {
        app.console.print("rejected: 2026 is not a leap year\n");
        return 0;
    };
    return 5;
}
```

```text
2026-09-09T12:34:56Z
2026-09-09T12:34:56.123Z
rejected: 2026 is not a leap year
```

**Email and HTTP `Date` headers.** `dt.formatMail(buf)` writes the RFC 5322 form,
`Wed, 09 Sep 2026 12:34:56 +0000` (always UTC), and `odt.formatMail(buf)` uses the
value's own offset. `parseDateTime(text, mail_pattern)` reads it back.

**Patterns (strftime style).** For anything else, give `format` a pattern. Letters
after `%` are replaced; all other characters are copied.

| Spec | Meaning | Example |
| --- | --- | --- |
| `%Y` `%y` | Year (4 digits) / last two digits | `2026` / `26` |
| `%m` `%d` `%e` | Month, day, day padded with a space | `09` `09` ` 9` |
| `%H` `%I` `%M` `%S` | Hour (24h), hour (12h), minute, second | `14` `02` `34` `56` |
| `%p` | AM or PM | `PM` |
| `%f` `%L` | Nanoseconds (9 digits) / milliseconds (3 digits) | `123456789` / `123` |
| `%b` `%B` | Month name, short / long | `Sep` / `September` |
| `%a` `%A` | Weekday name, short / long | `Wed` / `Wednesday` |
| `%j` | Day of year | `252` |
| `%u` `%w` | ISO weekday 1 to 7 (Monday is 1) / weekday 0 to 6 (Sunday is 0) | `3` / `3` |
| `%s` | Unix seconds (format only) | `1788957296` |
| `%z` `%Z` | Offset `+0200` / `UTC` or `+02:00` | |
| `%F` `%T` | Same as `%Y-%m-%d` / `%H:%M:%S` | |
| `%%` | A literal percent sign | `%` |

`format` returns `null` for an unknown `%` spec, a buffer that is too small, or an
invalid date. `parseDateTime(text, pattern)` and `parseOffsetDateTime(text, pattern)`
read text with the same patterns (except `%j %u %w %s %y`). They return
`error.Invalid` if the text does not match and `error.OutOfRange` if it matches but is
not a real date. Parts the pattern leaves out default to 1970-01-01 00:00:00. Three
ready-made patterns exist: `mail_pattern`, `date_pattern` (`%Y-%m-%d`), and
`datetime_pattern` (`%Y-%m-%d %H:%M:%S`).

```ara
const process = @import("runtime.process");
const time = @import("std.time.time");

fn main(app: *process.App) u8 {
    var buf: [64]u8 = [0];
    const dt = time.DateTime.tryFromParts(2026, 9, 9, 15, 5, 0) catch return 1;

    const n = dt.format(buf[0..], "%d/%m/%Y %I:%M %p") orelse return 2;
    app.console.print(buf[0..n]);
    app.console.print("\n");

    // Read it back with the same pattern.
    const back = time.parseDateTime(buf[0..n], "%d/%m/%Y %I:%M %p") catch return 3;
    if (!back.eql(dt)) return 4;

    // Month names parse in any letter case.
    const r = time.parseDateTime("sep 9 2026", "%b %e %Y") catch return 5;
    if (r.month != 9 or r.day != 9) return 6;
    return 0;
}
```

```text
09/09/2026 03:05 PM
```

### The epoch module

`std.time.epoch` is plain calendar arithmetic on whole numbers: no clock, no text, no
allocation. It is exact for any `i64` and is what `DateTime` is built on. Reach for it
when you have raw Unix seconds or day numbers.

| Item | What it does |
| --- | --- |
| `EpochDay`, `EpochSeconds`, `DaySeconds` | Wrappers for days and seconds since 1970-01-01, with `getEpochDay`, `getDaySeconds`, `getHoursIntoDay`, and more |
| `epochSecondsToEpochDay(secs)` then `.calculateYearDay()` | Year plus day of year |
| `epochDayToYearDay`, `epochDayToDayOfWeek`, `getDayOfWeek(y, m, d)` | Calendar queries |
| `isLeapYear`, `getDaysInYear`, `getDaysInMonth` | Leap-year rules |
| `Month`, `Weekday` | Enums with `numeric()` and `name()` |
| `timestamp(clock)`, `milliTimestamp(clock)`, `nanoTimestamp(clock)` | Current Unix time in seconds, milliseconds, nanoseconds |

`YearAndDay.day` and `MonthAndDay.day_index` count from zero; the helpers `dayOfYear()`
and `dayNumber()` return the one-based numbers people use. Negative seconds are valid
and mean "before 1970".

```ara
const process = @import("runtime.process");
const epoch = @import("std.time.epoch");

fn main(app: *process.App) u8 {
    // 1970-01-01 was a Thursday.
    if (epoch.epochDayToDayOfWeek(0) != .thursday) return 1;

    // Which year and day-of-year is Unix second 1_788_957_296?
    const parts = epoch.epochSecondsToEpochDay(1788957296).calculateYearDay();
    if (parts.year != 2026) return 2;
    if (parts.dayOfYear() != 252) return 3;

    if (!epoch.isLeapYear(2000) or epoch.isLeapYear(1900)) return 4;
    app.console.print("ok\n");
    return 0;
}
```

```text
ok
```

## Pitfalls

- **Timing with `DateTime`.** If someone changes the system clock mid-measurement the
  result is wrong, or negative. Use `Instant`.
- **Saving an `Instant`.** It means nothing after a restart. Save a `DateTime` or Unix
  seconds instead.
- **Ignoring `null`.** Any method returning `?T` can fail for a reason that matters
  (buffer too small, date out of range). Use `orelse` and decide what should happen.
- **Building dates with `fromParts`.** It checks nothing. Use `tryFromParts` for input
  you do not control.
- **Multiplying large durations with plain helpers.** The plain constructors trap on
  overflow. Use `checkedMul` or `saturatingMul` on values that come from outside.
- **`addMonths` surprises.** Adding a month to the 31st clamps to the end of the next
  month; it does not roll over into the month after.
- **Sleeping in tests.** Pass a `FakeClock` and advance it instead.
- **A `FakeClock` does not move on its own.** A deadline on it passes only after
  `fakeClockAdvance`.

Not included:

| Missing | What to do instead |
| --- | --- |
| IANA timezones (`Europe/Paris`) | Store UTC. Show it with a `UtcOffset` you chose, or `UtcOffset.localAt` for the host's offset. |
| Leap seconds | `:60` is rejected. Times are Unix-style, where every day has 86,400 seconds. |
| Years before 0 in RFC 3339 text | `formatRfc3339` returns `null`; use `toUnixSecs` for such values. |
| Event-loop timers | `OsTimer.sleep` blocks the thread. Evented waits live under [Networking](/docs/api/std/net). |
| Windows host clock | The hosted Windows runtime is not yet validated; see [`CAPABILITIES.md`](https://github.com/SOG-web/araba/blob/master/CAPABILITIES.md). |

## Status

<Status id="std.core" />

The standard library is currently **preview**: names and behavior can still change
before 1.0.

## Full API

[std.time](/docs/api/generated/std/time), with the leaves
[time](/docs/api/generated/std/time/time),
[clock](/docs/api/generated/std/time/clock),
[timer](/docs/api/generated/std/time/timer),
[stopwatch](/docs/api/generated/std/time/stopwatch), and
[epoch](/docs/api/generated/std/time/epoch).
