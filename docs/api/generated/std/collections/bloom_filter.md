---
title: "std.collections.bloom_filter"
description: "Generated API reference for std.collections.bloom_filter."
sidebar:
  label: "std.collections.bloom_filter"
---

# API Reference: `std.collections.bloom_filter`

Source: `collections/bloom_filter.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Probabilistic set membership (Bloom filter).

A fixed-size bit array plus `hash_count` hash functions. `add` never fails;
`contains` may report false positives but never false negatives. The filter
owns a heap allocation from the captured `*const dyn Allocator` and releases
it with `deinit`. Single-threaded.

---

## Structs

### `const BloomFilter = struct`

Fixed-capacity Bloom filter over byte-string keys.

A membership query may report a false positive but never a false
negative, for as long as `add` and `contains` see the same key bytes.
Keys are hashed, not stored, so the filter never owns or copies them.

The filter owns its packed bit table and releases it in `deinit`.


**Fields:**

- `bits`
- `bit_count`
- `hash_count`
- `added`
- `allocator`

**Methods:**

- `fn init(...)`

  Create an empty filter with `bit_count` bits probed by `hash_count`
  independent hashes. `bit_count` must be non-zero; `hash_count` must be
  in `1..SALTS.len` (1..16).

- `fn initFast(...)`

  Convenience constructor for the common 16384-bit / 4-probe shape.

- `fn add(...)`

  Record `key`. Recording the same key twice sets the same bits and
  advances `count` twice.

- `fn contains(...)`

  True when `key` may be present; false is definitive. Empty filters
  always report false.

- `fn clear(...)`

  Zero every bit and reset `count`, keeping the allocation.

- `fn count(...)`

  Number of `add` calls since construction or the last `clear`.

- `fn bitCount(...)`

  Configured bit capacity.

- `fn hashCount(...)`

  Configured probe count.

- `fn setBitCount(...)`

  Current population count of the bit table.

- `fn estimatedCount(...)`

  Approximate number of distinct keys in the filter, from the standard
  `-(m / k) * ln(1 - X / m)` estimator. Returns 0 before any insert and
  0 once the filter is saturated (every bit set), where the count is
  indeterminate.

- `fn deinit(...)`

  Release the bit table. Safe to call twice.


## Functions

### `fn probeIndex(`base, probe, bit_count`)`

Derive the `probe`-th bit index in `[0, bit_count)` from a base hash.


