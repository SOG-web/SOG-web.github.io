---
title: "std.mem.large_cache"
description: "Generated API reference for std.mem.large_cache."
sidebar:
  label: "std.mem.large_cache"
---

# API Reference: `std.mem.large_cache`

Source: `mem/large_cache.ara`

Reference generated from typed HIR by `araba doc`.

---

## Functions

### `fn roundUp(value: usize, alignment: usize) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Round `value` up to a multiple of `alignment` (a nonzero power of two).


### `fn bucketFor(payload: usize) usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Cache bucket for a page-rounded large payload, or `BUCKETS` when the
segment is too large to cache.


### `fn cacheable(payload: usize) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Whether a payload is too large to cache at all.


