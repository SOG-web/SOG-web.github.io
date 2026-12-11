---
title: "std.mem.handle_pool"
description: "Generated API reference for std.mem.handle_pool."
sidebar:
  label: "std.mem.handle_pool"
---

# API Reference: `std.mem.handle_pool`

Source: `mem/handle_pool.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Generational handle pool (RFC 0025 §5): the sanctioned index path,
made safe against stale indices.

Values live in numbered slots; `insert` returns a `Handle`
(`{ index, generation }`) instead of a pointer. `get` resolves a
handle to a checked view loaned from the pool, or `null` when the
handle is stale — the slot was removed, or removed and reused under
a newer generation. `remove` drops the value and bumps the slot's
generation, so every outstanding handle to it stops resolving.

Two forms share one type: `initCapacity` allocates a fixed number
of slots up front and never reallocates (`insert` then fails with
`error.PoolFull`); `init` starts empty and grows (doubling).
`insert` is marked `@(may_reallocate)` in both forms, so a `get`
view held across any `insert` is rejected (A3037), and a view
cannot escape the pool local's scope. Elements must be real heap allocations
behind the pool's allocator; `deinit` drops every live value
exactly once and frees the slot storage.

```ara
var pool = try HandlePool(Order).initCapacity(allocator, 1 << 20);
const h = try pool.insert(move order);
if (pool.get(h)) |o| o.qty -= 10;
pool.remove(h);
```

---

## Structs

### `const Handle = struct`

A generational reference to one pool slot. Valid only while the
slot stays occupied under this generation.


**Fields:**

- `index`
- `generation`

### `const Slot = struct`

One pool slot: generation counter, occupancy, free-list link (valid
while unoccupied), and the value (valid while occupied).


**Fields:**

- `generation`
- `occupied`
- `free_next`
- `value`

### `const HandlePool = struct`

A growable or fixed-capacity pool of `T` values addressed by
generational handles. See the module docs for the loan rules.


**Fields:**

- `slots`
- `capacity`
- `high_water`
- `free_head`
- `live`
- `fixed`
- `allocator`

**Methods:**

- `fn claimElem(...)`

  Element addresses are manufactured as `raw *T` (the backing
  store is a `[*]Slot(T)`, and the offset arithmetic is done on
  the address). Raw never silently becomes checked, so a
  manufactured address handed back as `*T` goes through this
  claim — the OLA-932 shape. The adoption is true by
  construction: `get` range-checks the index and the slot's
  generation before claiming.

- `fn emptySlots(...)`
- `fn init(...)`

  Create an empty growable pool. Storage allocates on first
  insert and doubles as needed.

- `fn initCapacity(...)`

  Create a fixed-capacity pool holding at most `capacity`
  live values. Storage allocates up front; `insert` never
  reallocates and fails with `error.PoolFull` when full.

- `fn slotAt(...)`
- `fn ensureCapacity(...)`

  Grow backing storage so at least `needed` slots fit,
  initializing fresh slots (generation 0, free) and moving
  live ones `@init`-wise.

- `fn insert(...)`

  Transfers `value` into the pool and returns its handle.
  Reuses the most recently freed slot when one is available.
  Growable pools allocate as needed; fixed pools return
  `error.PoolFull` at capacity. On any error the moved-in
  `value` is dropped (never stored, never leaked) — check
  `len`/`capacity` first if that is unacceptable. Marked
  `@(may_reallocate)` in both forms: a `get` view held across
  this call is rejected while live.

- `fn claimSlotIndex(...)`
- `fn get(...)`

  The checked view of `h`'s value, loaned from the pool, or
  `null` when the handle is stale (slot removed, reused under
  a newer generation, or never issued).

- `fn remove(...)`

  Drops `h`'s value (exactly once), bumps the slot generation
  so every outstanding handle to it goes stale, and recycles
  the slot. Returns whether a live value was removed.

- `fn len(...)`

  Number of live values.

- `fn capacity(...)`

  Allocated slot capacity (for the fixed form, the maximum
  number of simultaneously live values).

- `fn isEmpty(...)`

  True when no live values remain.

- `fn deinit(...)`

  Drops every live value exactly once and frees the slot
  storage. The pool must not be used afterwards.


