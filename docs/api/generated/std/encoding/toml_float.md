---
title: "std.encoding.toml_float"
description: "Generated API reference for std.encoding.toml_float."
sidebar:
  label: "std.encoding.toml_float"
---

# API Reference: `std.encoding.toml_float`

Source: `encoding/toml_float.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Exact decimal <-> binary64 conversion for the pure-Ara TOML reader.

`std.encoding.toml` must reproduce the retired tomlc17 path byte for byte,
and that path does `strtod()` followed by `snprintf("%.17g")`. The stock
`std.text.strconv` float helpers are not exact enough for that contract:
`parseFloat` accumulates rounding error for long mantissas, and
`formatFloat` never switches to exponent notation and mishandles finite
values at or above 2^64. This module instead does the conversion with
`std.math.big` so both directions round to nearest, ties to even, exactly as
a correct libc does.

Two behaviours are deliberate, because they are observable through tomlc17:

- `parse` rejects a finite literal whose correctly-rounded result is a
subnormal or an infinity (libc's `strtod` sets `ERANGE`; tomlc17 rejects
the document). Zero and normal values are accepted.
- `format` emits C `%g` with precision 17: scientific notation when the
decimal exponent is below `-4` or at least `17`, otherwise fixed, with
trailing fractional zeros stripped.

---

## Functions

### `fn i64Of(`value`)`

### `fn fromI64(`a, value`)`

### `fn powInt(`a, base, k`)`

`base^k` as a fresh `Int`. Frees the temporary base.


### `fn roundRatio(`a, num, den, base, k`)`

`round(num * base^k / den)` to the nearest integer, ties to even, as a fresh
`Int`. Neither operand is consumed.


### `fn lowU64(`value`)`

Low 64 bits of a small non-negative `Int` (every caller here has a value
below 2^54).


### `fn f64FromBits(`negative, biased, frac`)`

### `fn parseDecimal(`a, digits, e10, negative`)`

Decimal digits `d` and exponent `e10` describe `d * 10^e10`; `negative` is
the sign. `digits` must be non-empty and contain only `0`-`9`.


### `fn writeAll(`dest, text`)`

### `fn writeExponent(`dest, pos, exponent`)`

### `fn comparePower10(`a, num, den, p`)`

Compare `num/den` with `10^p`: -1 below, 0 equal, 1 above. `null` on
allocation failure.


### `fn orderValue(`order`)`

### `fn formatG17(`dest, value`)`

Render `value` exactly as C `snprintf("%.17g", value)`, including the
`nan`/`inf`/`-0` spellings and the `%g` fixed/scientific switch. Returns the
byte count, or `null` when `dest` is too small.


