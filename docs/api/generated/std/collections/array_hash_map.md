---
title: "std.collections.array_hash_map"
description: "Generated API reference for std.collections.array_hash_map."
sidebar:
  label: "std.collections.array_hash_map"
---

# API Reference: `std.collections.array_hash_map`

Source: `collections/array_hash_map.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Insertion-ordered hash map with owned byte-string keys.

`ArrayHashMap(V)` keeps entries in insertion order, so `iterator`, `getIndex`,
and the `orderedRemove`/`swapRemove` pair let callers iterate and remove
deterministically. Like `HashMap`, it owns a copy of each key and is **not**
drop-managed: call `deinit` (or use it through a wrapper) to release keys,
values, and backing storage. Single-threaded.

---

## Structs

### `const Entry = struct`

One insertion-ordered entry. `key` is a borrowed view: the map never
copies or frees key bytes.


**Fields:**

- `key`
- `value`

### `const ArrayHashMap = struct`

Insertion-ordered map with borrowed `[]const u8` keys.

Entries keep their insertion position: `put` on an existing key updates the
value in place, `swapRemove` fills the hole with the last entry, and
`orderedRemove` shifts later entries down. Iteration follows insertion
order (after removals, the surviving order).

Keys are borrowed, never copied or freed: the caller must keep the key
bytes alive and unchanged for as long as the entry exists. Values belong to
the map and are dropped by `swapRemove`, `orderedRemove`, `clear`,
`clearAndFree`, and `deinit`; `put` copies the value in and `putMove`
transfers ownership of a resource value.


**Fields:**

- `entries`
- `length`
- `entries_capacity`
- `indexes`
- `states`
- `table_capacity`
- `allocator`

**Methods:**

- `fn new(...)`

  Create an empty map using `allocator` for backing storage.

- `fn len(...)`
- `fn count(...)`
- `fn isEmpty(...)`
- `fn capacity(...)`

  Current entry-array capacity (number of `Entry` slots).

- `fn stateAt(...)`
- `fn setState(...)`
- `fn indexAt(...)`
- `fn setIndex(...)`
- `fn claimEntry(...)`

  Adopt a manufactured entry address as a checked pointer. The address
  is `entries + index * @sizeOf(Entry(V))` over one `rawAlloc` block
  the map owns, so the adoption is true by construction; raw never
  silently becomes checked, hence the claim.

- `fn claimEntryMut(...)`
- `fn entryPtrAt(...)`
- `fn entryMutAt(...)`
- `fn findSlot(...)`

  Hash slot of `key` when present, otherwise an insertion slot.

- `fn reindex(...)`

  Rebuild the hash index from the current entries.

- `fn growTable(...)`
- `fn ensureEntries(...)`
- `fn ensureTotalCapacity(...)`

  Reserve room for at least `expected` entries so that following
  `put` calls up to that count cannot fail.

- `fn getIndex(...)`

  Index of `key` in insertion order, or null when absent.

- `fn put(...)`

  Insert or update `key`. Updating keeps the original position.
  Returns `error.OutOfMemory` only when a new entry is needed and the
  allocation fails.

- `fn putMove(...)`

  Insert or update `key` by transferring ownership of a resource
  `value`.

- `fn get(...)`

  Copy out the value stored for `key`, if any.

  The copy is unchecked, which is how a resource `V` used to slip
  through: the `trust` block suppressed the `resource_copy` check, the
  caller dropped its bitwise duplicate at scope exit, and the map
  dropped the original on `remove`/`clear`/`deinit` — a double drop,
  and a double free for a heap owner. With the block gone the
  compiler rejects `ArrayHashMap(Guard).get` with `A3022` and the
  reader is pointed at `getPtr` (borrow) and `swapRemove` /
  `orderedRemove` (take ownership). `contains` never touches the
  value, so it works for any `V`.

- `fn getPtr(...)`

  Borrow the value stored for `key`, if any.

- `fn contains(...)`
- `fn removeEntrySwap(...)`
- `fn removeEntryOrdered(...)`
- `fn swapRemove(...)`

  Remove `key` by moving the last entry into its slot. Returns
  whether an entry was removed. Does not preserve order.

- `fn orderedRemove(...)`

  Remove `key` by shifting later entries down, preserving the order
  of the remaining entries. Returns whether an entry was removed.

- `fn clear(...)`

  Drop every value, empty the map, and keep the allocations.

- `fn clearRetainingCapacity(...)`

  Alias of `clear`.

- `fn clearAndFree(...)`

  Drop every value and free both backing allocations.

- `fn deinit(...)`

  Drop every value and free both backing allocations.

- `fn iterator(...)`

  Iterate the entries in insertion order. Yields borrowed entry
  pointers, so resource values are never copied.


### `const ArrayHashMapIter = struct`

Insertion-order iterator over an `ArrayHashMap`; yields `*const Entry(V)`.


**Fields:**

- `entries`
- `length`
- `index`

**Methods:**

- `fn claimEntry(...)`
- `fn next(...)`

## Enums

### `const SlotState = enum`

- `.empty`
- `.filled`
- `.tombstone`

