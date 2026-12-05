---
title: "std.collections.hash_set"
description: "Generated API reference for std.collections.hash_set."
sidebar:
  label: "std.collections.hash_set"
---

# API Reference: `std.collections.hash_set`

Source: `collections/hash_set.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Set of unique values backed by an open-addressing table.

This is the canonical `HashSet`. `HashSet(T)` hashes and compares `T`
**field-wise**, through the value's own structure, so a struct with padding
works: padding bytes are undefined and never enter the identity. The
accepted `T` kinds, the compile-time rejections, and the float policy
(`-0.0` is `+0.0`; every NaN is the same value) are documented on
`std.collections.hash_map.keyHash` — `HashSet` inherits them from
`HashMapKV(T, u8)`.

The set owns its allocation and carries a `drop fn`, so it frees itself at
scope exit; do not also call `deinit`. Byte-string keys are a different type
with a different cleanup convention and a name that says so:
`std.collections.hash_map.StringHashSet` (explicit `deinit`) or its
drop-managed `OwnedStringHashSet`. Single-threaded.

---

## Structs

### `const HashSet = struct`

Set of unique values backed by an open-addressing hash table.


**Fields:**

- `inner`

**Methods:**

- `fn new(...)`

  Create an empty set that will allocate from `allocator` (borrowed; must
  outlive the set). No allocation happens until the first `insert`.

- `fn len(...)`

  Number of unique values currently in the set.

- `fn isEmpty(...)`

  True when the set holds no values.

- `fn contains(...)`

  True when `item` is present. Borrows `self`; does not mutate or insert.

- `fn insert(...)`

  Insert `item` if absent. Returns `true` when it was newly inserted and
  `false` when it was already present. May allocate/grow; returns
  `error.OutOfMemory` on failure.

- `fn remove(...)`

  Remove `item`. Returns `true` when it was present and removed, `false`
  otherwise. Does not drop anything (the value is POD).

- `fn clear(...)`

  Remove every value, keeping the allocated table for reuse.

- `fn deinit(...)`

  Release the backing allocation. Also runs automatically at scope exit via
  `drop fn`; do not call it explicitly as well.


