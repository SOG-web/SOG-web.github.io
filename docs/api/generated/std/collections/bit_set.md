---
title: "std.collections.bit_set"
description: "Generated API reference for std.collections.bit_set."
sidebar:
  label: "std.collections.bit_set"
---

# API Reference: `std.collections.bit_set`

Source: `collections/bit_set.ara`

Reference generated from typed HIR by `araba doc`.

---

Dense bit sets over a caller-provided `[]u64` word buffer.
View over `words` holding at least `bit_capacity` bits. Unused high bits
in the last word are ignored by `countOnes` and set operations.

---

## Structs

### `const Bitset = struct`

Dense bit sets over a caller-provided `[]u64` word buffer.
View over `words` holding at least `bit_capacity` bits. Unused high bits
in the last word are ignored by `countOnes` and set operations.


| Field | Type |
| --- | --- |
| `words` | `[]u64` |
| `bit_capacity` | `usize` |

## Functions

### `fn init(words: []u64, bit_capacity: usize) Bitset`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Borrow `words` as backing storage for a set of `bit_capacity` bits.

`words` must already be zero-initialized and long enough to hold
`bit_capacity` bits (`(bit_capacity + 63) / 64` words); the caller owns it.
Returns a `Bitset` view; no allocation.


### `fn wordIndex(index: usize) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn bitMask(index: usize) u64`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn ensureIndex(self: *const Bitset, index: usize) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn set(self: *Bitset, index: usize) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Set bit `index`. Out-of-range indexes are ignored (no trap, no growth).


### `fn clear(self: *Bitset, index: usize) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Clear bit `index`. Out-of-range indexes are ignored.


### `fn isSet(self: *const Bitset, index: usize) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

True when bit `index` is set. Out-of-range indexes return `false`.


### `fn toggle(self: *Bitset, index: usize) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Flip bit `index`. Out-of-range indexes are ignored.


### `fn countOnes(self: *const Bitset) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Number of set bits within `bit_capacity` (unused high bits in the last
word are ignored).


### `fn clearAll(self: *Bitset) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Zero every word in the backing buffer.


### `fn setAll(self: *Bitset) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Set every bit up to `bit_capacity`, leaving bits beyond it clear.


### `fn unionInPlace(self: *Bitset, other: *const Bitset) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

OR `other` into `self` in place, over the shorter of the two word spans.
Borrows both; allocates nothing.


### `fn intersectInPlace(self: *Bitset, other: *const Bitset) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

AND `other` into `self` in place. Words of `self` past `other`'s span are
zeroed, so the result never reports bits `other` could not supply.


### `fn differenceInPlace(self: *Bitset, other: *const Bitset) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Remove every bit present in `other` from `self` in place, over the shorter
of the two word spans.


### `fn collectIndices(self: *const Bitset, out: []usize) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Writes set bit indices into `out` (smallest first). Returns count written,
stopping when `out` is full.


