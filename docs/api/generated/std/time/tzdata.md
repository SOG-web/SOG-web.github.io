---
title: "std.time.tzdata"
description: "Generated API reference for std.time.tzdata."
sidebar:
  label: "std.time.tzdata"
---

# API Reference: `std.time.tzdata`

Source: `time/tzdata.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

IANA timezone database support: TZif binary parsing (RFC 8536),
named-zone loading from the system zoneinfo database, and DST
transition resolution including the POSIX TZ footer rule for times
past the last recorded transition.

```ara
var zone = try tzdata.load(allocator, "America/New_York");
defer zone.deinit();
const info = zone.infoAt(unix_secs);
const local = zone.toOffsetDateTime(unix_secs);
```

`parse` copies everything it keeps (transitions, timetypes,
abbreviations, footer) into allocator-owned storage released by
`deinit`. `load` searches the usual zoneinfo directories
(`/usr/share/zoneinfo`, `/usr/share/lib/zoneinfo`,
`/etc/zoneinfo`) for a validated IANA name.

---

## Structs

### `const Timetype = struct`

One `local time type` record from a TZif block.


**Fields:**

- `offset_secs`
- `is_dst`
- `abbrev_index`

### `const Transition = struct`

One transition instant and the timetype it switches to.


**Fields:**

- `at`
- `timetype_index`

### `const ZoneInfo = struct`

Resolved zone facts for one instant.


**Fields:**

- `offset_secs`
- `is_dst`
- `abbrev`

### `const RuleDay = struct`

**Fields:**

- `kind`
- `month`
- `week`
- `weekday`
- `day`
- `tod_secs`

### `const PosixRule = struct`

**Fields:**

- `std_name`
- `std_offset`
- `dst_name`
- `dst_offset`
- `start`
- `end`

### `const Zone = struct`

A parsed timezone database file.


**Fields:**

- `allocator`
- `transitions`
- `timetypes`
- `abbrevs`
- `footer`
- `posix`

**Methods:**

- `fn deinit(...)`

  Releases all storage owned by the zone.

- `fn timetypeInfo(...)`
- `fn infoAt(...)`

  Zone facts in effect at `unix_secs`. Times before the first
  transition use the first non-DST timetype (RFC 8536 section
  3.2), or the first timetype when all are DST. Times at or after
  the last transition use the POSIX footer rule when present.

- `fn toOffsetDateTime(...)`

  The instant as a wall-clock `OffsetDateTime` in this zone.

- `fn fromLocal(...)`

  Unix seconds for a wall-clock `DateTime` read in this zone.
  During a fall-back fold the earlier (DST) occurrence wins;
  during a spring-forward gap there is no answer (`null`).


### `const Reader = struct`

**Fields:**

- `data`
- `pos`

**Methods:**

- `fn remaining(...)`
- `fn takeU8(...)`
- `fn takeSlice(...)`
- `fn takeU32(...)`
- `fn takeI32(...)`
- `fn takeI64(...)`
- `fn skip(...)`

### `const Counts = struct`

**Fields:**

- `isutcnt`
- `isstdcnt`
- `leapcnt`
- `timecnt`
- `typecnt`
- `charcnt`

### `const Header = struct`

**Fields:**

- `version`
- `counts`

## Functions

### `fn considerOffset(`zone, civil_secs, offset, seen, count, best`)`

### `fn abbrevAt(`abbrevs, index`)`

### `fn readHeader(`reader`)`

### `fn blockByteSize(`counts, legacy`)`

### `fn parse(`allocator, data`)`

Parses TZif data (any version) into an owned `Zone`.


### `fn parseBlock(`allocator, reader, counts, legacy`)`

### `fn isDigit(`c`)`

### `fn parsePosixRule(`text`)`

### `fn parseRuleName(`text, pos`)`

### `fn parsePosixOffset(`text, pos`)`

POSIX offset: `[+-]hh[:mm[:ss]]` as written (time added to local to
get UTC), returned as that signed value in seconds.


### `fn parseSmallNumber(`text, pos, max_value`)`

### `fn parseRuleDay(`text, pos`)`

### `fn parseUnsigned(`text, pos`)`

### `fn parseRuleTime(`text, pos`)`

### `fn floorMod(`a, b`)`

### `fn floorDiv(`a, b`)`

### `fn isLeap(`year`)`

### `fn daysFromCivil(`year_in, month_in, day_in`)`

### `fn civilYearOf(`days`)`

### `fn monthLength(`year, month`)`

### `fn ruleDayNumber(`year, rule`)`

Wall-clock day number (days since epoch) of a rule day in `year`.


### `fn posixInfoAt(`rule, unix_secs, zone`)`

### `fn validZoneName(`name`)`

### `fn load(`allocator, name`)`

Loads a named IANA zone (e.g. `"America/New_York"`) from the system
zoneinfo database. Names are validated (no absolute paths, no `.` or
`..` components) before any file access.


### `fn joinPath(`dest, dir, name`)`

### `fn utc(`allocator`)`

A fixed UTC zone.


## Enums

### `const RuleDayKind = enum`

- `.julian_no_leap`
- `.day_of_year`
- `.month_week_weekday`

