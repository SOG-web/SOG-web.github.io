---
title: "std.meta.semver"
description: "Generated API reference for std.meta.semver."
sidebar:
  label: "std.meta.semver"
---

# API Reference: `std.meta.semver`

Source: `meta/semver.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

SemVer 2.0.0 parsing, precedence, and range satisfaction.

`parse`/`tryParse` build a `Version` from text; `compare`/`lessThan`/`eql`
implement precedence (build metadata is ignored, as the spec requires).
`parseRange`/`satisfies` cover `^`, `~`, `>=`/`>`/`<=`/`<`/`=`, `*`, and
comma combinators. Everything is allocation-free and borrows its input.

## Example

A complete program that orders a prerelease before a release. Exit code `0`.

```ara
const semver = @import("std.meta.semver");

fn main() u8 {
const a = semver.parse("1.2.3-alpha.1") catch return 1;
const b = semver.parse("1.2.3") catch return 2;
if (!semver.lessThan(a, b)) return 3;
return 0;
}
```

---

## Structs

### `const Version = struct`

A parsed Semantic Versioning 2.0.0 (https://semver.org) version. Build
metadata is retained but never affects comparisons; `pre_release` and
`build` are empty slices when absent.


**Fields:**

- `major`
- `minor`
- `patch`
- `pre_release`
- `build`

### `const Comparator = struct`

**Fields:**

- `op`
- `version`

### `const Range = struct`

Requirement range with a small fixed comparator list (no allocator).
`Range.text` must outlive the range: pre-release slices point into it.


**Fields:**

- `text`
- `comps`
- `len`

### `const Partial = struct`

**Fields:**

- `major`
- `minor`
- `patch`
- `has_minor`
- `has_patch`
- `pre`

## Functions

### `fn parse(`text`)`

Parse `major.minor.patch[-pre.release][+build.meta]`.


### `fn parseNumericComponent(`text`)`

`major`/`minor`/`patch`: no leading zeros (except a lone `"0"`), digits only.


### `fn validIdentifiers(`s, reject_leading_zero`)`

Dot-separated identifiers, each non-empty and `[0-9A-Za-z-]` only.
`reject_leading_zero` applies SemVer's pre-release rule (all-numeric
identifiers may not have a leading zero); build metadata has no such rule.


### `fn validIdentifier(`identifier, reject_leading_zero`)`

### `fn compare(`a, b`)`

SemVer precedence: -1 if `a` < `b`, 0 if equal, 1 if `a` > `b`. Build
metadata is ignored, matching the spec.


### `fn eql(`a, b`)`

### `fn lessThan(`a, b`)`

### `fn greaterThan(`a, b`)`

### `fn comparePreRelease(`a, b`)`

### `fn isNumericIdentifier(`s`)`

### `fn compareIdentifier(`a, b`)`

Numeric identifiers compare numerically and always precede alphanumeric
ones; alphanumeric identifiers compare as ASCII byte strings.


### `fn compareBytes(`a, b`)`

### `fn tryParse(`text`)`

Parse that returns `null` instead of `error.Invalid`.


### `fn trimRangePart(`s`)`

### `fn partialLower(`p`)`

### `fn caretUpper(`p`)`

### `fn parsePartial(`text`)`

### `fn emptyComparator(``)`

### `fn pushComp(`range, op, version`)`

### `fn addPart(`range, part`)`

### `fn parseRange(`text`)`

Parse `^`, `~`, `>=`/`>`/`<=`/`<`/`=`, `*`, and comma-separated combinators.
A bare version uses caret semantics on the precision given (`1.2` ≈ `^1.2`).


### `fn satisfies(`version, range`)`

True when `version` meets every comparator. A prerelease only satisfies a
range that names a prerelease on the same major.minor.patch trio (so
`^1.2.0` does not admit `1.3.0-beta`, while `>=1.3.0-alpha` does).


## Enums

### `const CmpOp = enum`

- `.eq`
- `.lt`
- `.lte`
- `.gt`
- `.gte`

