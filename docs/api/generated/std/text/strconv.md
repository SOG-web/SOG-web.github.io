---
title: "std.text.strconv"
description: "Generated API reference for std.text.strconv."
sidebar:
  label: "std.text.strconv"
---

# API Reference: `std.text.strconv`

Source: `text/strconv.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Parse and format numbers and booleans (Go `strconv` analog).

Decimal helpers on `std.str` remain for backward compatibility; prefer this
module for signed integers, alternate bases, and bool round-trips.

---

## Functions

### `fn digitValue(`c, base`)`

### `fn formatDigit(`d`)`

### `fn parseU64Base(`s, base`)`

Parse unsigned integer in `base` (2..36). Optional `0x` prefix when `base` is 0
(defaults to 16 after prefix, otherwise 10).


### `fn parseI64Base(`s, base`)`

Parse signed integer in `base` (2..36). Leading `-` allowed.


### `fn parseU64(`s`)`

### `fn parseI64(`s`)`

### `fn parseU32(`s`)`

### `fn parseI32(`s`)`

### `fn parseBool(`s`)`

### `fn formatU64Base(`dest, value, base`)`

Format unsigned `value` in `base` (2..36) into `dest`. Lowercase digits
for bases above 10. Returns bytes written or `null` if `dest` is too small.


### `fn formatU64(`dest, value`)`

### `fn formatI64(`dest, value`)`

### `fn formatBool(`dest, value`)`

### `fn appendU64(`builder, value`)`

Append decimal `value` to `builder`.


### `fn appendU64Base(`builder, value, base`)`

Append `value` formatted in `base` to `builder`.


### `fn appendI64(`builder, value`)`

Append signed decimal `value` to `builder`.


### `fn toLowerAscii(`c`)`

### `fn eqlIgnoreCase(`a, b`)`

### `fn parseFloat(`s`)`

Parse floating point number from `s`.


### `fn formatFloat(`dest, val, format, precision`)`

Format float into `dest` using format character:
- 'f': decimal notation
- 'e': lowercase scientific notation
- 'E': uppercase scientific notation
- 'g': compact format


### `fn cloneBytes(`allocator, s`)`

Quote string `s` into double quotes with standard escape sequences.


### `fn quote(`allocator, s`)`

Quote string `s` into double quotes with standard escape sequences.


### `fn unquote(`allocator, s`)`

Unquote double- or single-quoted string `s`.


