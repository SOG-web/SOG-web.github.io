---
title: "std.text.unicode_normalize_data"
description: "Generated API reference for std.text.unicode_normalize_data."
sidebar:
  label: "std.text.unicode_normalize_data"
---

# API Reference: `std.text.unicode_normalize_data`

Source: `text/unicode_normalize_data.ara`

Reference generated from typed HIR by `araba doc`.

---

## Structs

### `const Decomp = struct`

| Field | Type |
| --- | --- |
| `offset` | `u32` |
| `len` | `u8` |
| `compat` | `bool` |

## Functions

### `fn lookupDecomp(cp: u32) ?Decomp`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Recursive-decomposition step for one code point: the pool slice
`decomp_pool[offset..offset + len]`, plus whether the mapping is a
compatibility (as opposed to canonical) decomposition. `null` when the
code point has no decomposition mapping (Hangul syllables decompose
algorithmically and are not table entries).


### `fn decompositionAt(index: usize) u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

One code point from the flat decomposition pool.


### `fn combiningClass(cp: u32) u8`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Canonical combining class (0 for starters), UAX #15 section 3.11 D7.


### `fn composePair(a: u32, b: u32) ?u32`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Canonical composition (NFC) of `a` followed by `b`, or `null` when the
pair does not compose (including composition exclusions). Hangul pairs
compose algorithmically and are not in this table.


## Globals

| Global | Type | Mutability |
| --- | --- | --- |
| `decomp_keys` | `[5795]u32` | `const` |
| `decomp_info` | `[5795]u32` | `const` |
| `decomp_pool` | `[8601]u32` | `const` |
| `ccc_start` | `[382]u32` | `const` |
| `ccc_end` | `[382]u32` | `const` |
| `ccc_value` | `[382]u8` | `const` |
| `comp_a` | `[941]u32` | `const` |
| `comp_b` | `[941]u32` | `const` |
| `comp_c` | `[941]u32` | `const` |

