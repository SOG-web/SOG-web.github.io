---
title: "std.collections.hash_map"
description: "Generated API reference for std.collections.hash_map."
sidebar:
  label: "std.collections.hash_map"
---

# API Reference: `std.collections.hash_map`

Source: `collections/hash_map.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Open-addressing hash maps and set operations.

`HashMap(V)` is keyed by **owned byte-string keys** (each `put` duplicates
the key; `remove`/`deinit` free it) and is not drop-managed — call `deinit`.
`OwnedHashMap(V)` is the same map with a `drop fn`. `HashMapKV(K, V)` is
keyed by a `K` whose identity is **field-wise** — see `keyHash` for the
accepted key kinds, the compile-time rejections, and the float policy — and
offers the entry API (`getOrPut`, `getOrPutValue`, `fetchPut`,
`fetchRemove`) plus `setUnion`/`setIntersect`/`setDifference` and
`mapKeys`/`mapClone`. `StringHashSet` (owned byte-string keys, explicit
cleanup) and its drop-managed `OwnedStringHashSet` are the byte-keyed set
front-ends; the drop-managed set lives next door as
`std.collections.hash_set.HashSet(T)`. None of these are synchronized.

---

## Structs

### `const MapEntry = struct`

**Fields:**

- `key`
- `value`

### `const KeyValuePair = struct`

A key/value pair copied out of a map.


**Fields:**

- `key`
- `value`

### `const HashMapEntry = struct`

Pointers into a live map slot, returned by the entry API.


**Fields:**

- `key_ptr`
- `value_ptr`

### `const GetOrPutResult = struct`

Result of `getOrPut`: slot pointers plus whether the key already existed.


**Fields:**

- `key_ptr`
- `value_ptr`
- `found_existing`

### `const HashMap = struct`

Open-addressing hash map with owned byte-string keys.


**Fields:**

- `keys`
- `values`
- `states`
- `length`
- `capacity`
- `allocator`

**Methods:**

- `fn claimPtr(...)`
- `fn claimConstPtr(...)`
- `fn new(...)`

  Create an empty map using `allocator` for backing storage.

- `fn len(...)`
- `fn isEmpty(...)`
- `fn slotCount(...)`

  Number of slots in the table (always >= `len()`; 0 for a map that has
  never held an entry). Valid slot numbers are `0 .. slotCount()`.

- `fn nextFilledSlot(...)`

  The first filled slot at or after `from`, or `null` if there is none.
  Start a walk with `nextFilledSlot(0)` and continue with
  `nextFilledSlot(slot + 1)`.

- `fn keyAtSlot(...)`

  The key stored in `slot`, or `null` if the slot is empty, deleted, or
  out of range. Borrowed from the map.

- `fn valueAtSlot(...)`

  A borrowed pointer to the value stored in `slot`, or `null` if the
  slot is not filled.

- `fn filledSlotNear(...)`

  A filled slot chosen by `random`: start at `random % slotCount()` and
  walk forward (wrapping) to the next entry. Returns `null` only when
  the map is empty.

  Pass a fresh random 64-bit number each call (for example from
  `std.rand`). The pick is cheap, about one probe per `slotCount() /
  len()` slots, but not perfectly uniform: an entry that follows a long
  run of empty slots is chosen more often. That is the same trade-off
  Redis makes for `RANDOMKEY` and eviction sampling.

- `fn stateAt(...)`
- `fn setState(...)`
- `fn keyAt(...)`
- `fn setKey(...)`
- `fn valueAt(...)`

  Copy a value out of a slot.

  Deliberately a **copy**, not a move: a move here would leave a
  live-looking `V` behind in a slot the map still lists as `.filled`,
  so `contains` (which used to route through `get` and therefore
  *dropped* the result) and `deinit` dropped it again — a use after
  free followed by a double free for a heap-owning `V`. As a copy the
  resource case is an instantiation-time `A3022` instead, so
  `HashMap(Guard).get` does not compile and the reader is sent to
  `getPtr`/`remove`. `remove` does its own move, which is correct
  because it tombstones the slot in the same step.

- `fn setValueInit(...)`

  Write a value into a slot that holds **no live value** (a fresh
  entry or a tombstone). `@init` is the form the language defines for
  that; a plain assignment would run `drop` on the bytes already
  there, which for a resource `V` are garbage.

- `fn setValueOver(...)`

  Replace the value in a slot that **does** hold a live value.
  Assignment is correct here: it drops the old value first, which is
  exactly what replacing an entry means.

- `fn setValueMove(...)`
- `fn findSlot(...)`
- `fn grow(...)`
- `fn dupKey(...)`
- `fn put(...)`

  Insert or replace key -> value. Owns a copy of `key`.

- `fn putMove(...)`

  Insert or replace a resource value by transferring ownership.

- `fn get(...)`

  Look up `key`, copying out its value if present.

- `fn getPtr(...)`

  Borrow a stored value without copying it. Use this for resource values.

- `fn getPtrMut(...)`

  Borrow a stored value mutably without copying it.

- `fn remove(...)`

  Remove the entry for `key` and return its value. Ownership transfers
  to the caller (not dropped here), same as `ArrayList.pop`.

- `fn contains(...)`

  Whether `key` is present.

  Reads the slot **state** and never the value. The old
  implementation called `get` and discarded the result, which for a
  resource `V` ran `drop fn` on a value the map still owned — the
  caller destroyed a live entry just by asking whether it was there.

- `fn deinit(...)`

  Drop every stored value, free every duplicated key, and free backing
  storage.

- `fn ensureTotalCapacity(...)`

  Make room for `count` entries in total without further growth, so
  loading that many entries (a snapshot, a bulk `MSET`) rehashes once
  instead of repeatedly. Never shrinks.

- `fn getOrPutValue(...)`

  Borrow a mutable pointer to the value stored under `key`, inserting
  `value` first if the key is absent. This is the read-modify-write
  primitive: `INCR` is `(try map.getOrPutValue(key, 0)).* += 1`. The
  pointer is invalidated by the next `put`/`remove`/`clear`.

- `fn fetchPut(...)`

  Store `value` under `key` and return the value it replaced, or `null`
  if the key was new (`GETSET`). A copy of the old value is returned,
  so `V` must be copyable.

- `fn clear(...)`

  Remove every entry and release all storage; the map stays usable
  (it behaves like a fresh `new`). This is `deinit` under the name a
  caller reaches for when emptying a map it will keep using
  (`FLUSHALL`, resetting a cache).

- `fn clearRetainingCapacity(...)`

  Remove every entry (dropping each value and freeing each key) but
  keep the table's storage, so refilling it does not reallocate.


### `const HashMapIter = struct`

**Fields:**

- `keys`
- `values`
- `states`
- `capacity`
- `index`

**Methods:**

- `fn stateAt(...)`
- `fn keyAt(...)`
- `fn valueAt(...)`

### `const HashMapKVKeyIter = struct`

Slot-order iterator over the stored keys of a `HashMapKV`; yields `*K`.


**Fields:**

- `keys`
- `states`
- `capacity`
- `index`

**Methods:**

- `fn claimPtrK(...)`
- `fn stateAt(...)`
- `fn next(...)`

### `const HashMapKVValueIter = struct`

Slot-order iterator over the stored values of a `HashMapKV`; yields `*V`.


**Fields:**

- `values`
- `states`
- `capacity`
- `index`

**Methods:**

- `fn claimPtr(...)`
- `fn stateAt(...)`
- `fn next(...)`

### `const OwnedHashMap = struct`

**Methods:**

- `fn new(...)`

### `const HashMapKV = struct`

Open-addressing map keyed by POD `K` (hashed and compared as raw bytes).
String maps stay on `HashMap<V>`, which owns a copy of each key. Generic
trait bounds (`Hashable` + `Eq`) are not available yet; byte identity is
the substitute for integers, bools, and packed structs without padding.


**Fields:**

- `keys`
- `values`
- `states`
- `length`
- `capacity`
- `allocator`

**Methods:**

- `fn claimPtrK(...)`
- `fn claimPtr(...)`
- `fn claimConstPtr(...)`
- `fn new(...)`
- `fn len(...)`
- `fn isEmpty(...)`
- `fn stateAt(...)`
- `fn setState(...)`
- `fn keyAt(...)`
- `fn setKeyInit(...)`

  Write a key into a slot that holds **no live value** (a fresh entry
  or a tombstone). `@init` is the form the language defines for that;
  a plain assignment would run `drop` on bytes that hold nothing,
  which for a resource `K` is garbage.

- `fn valueAt(...)`

  Copy a value out of a slot. See `HashMap.valueAt` for why this is
  a copy and not a move: for a resource `V` the copy form is what
  turns `get` into an `A3022` instead of a duplicate owner.

- `fn valueAtRemove(...)`

  Move a value out of a slot **and** tombstone it. Only the removal
  paths may do this, because the bookkeeping has to change in the
  same step or the map would drop the value again.

- `fn setValueMove(...)`

  Write a value into a slot that holds **no live value**; see
  `setKeyInit`.
  Write a value into a slot by transferring ownership. Only the
  `*Move` entry points may do this: a by-value parameter of a
  drop-carrying `V` is already a duplicate owner.

- `fn setValueInit(...)`
- `fn setValueOver(...)`

  Replace the value in a slot that **does** hold a live value.
  Assignment is correct here: it drops the old value first.

- `fn keyPtrAt(...)`
- `fn valuePtrAt(...)`
- `fn keyHashOf(...)`

  Field-wise hash of `key`, from the key's own declared value rather
  than the bytes of the object holding it.

  The image walk is written out here rather than delegated to
  `keyHash` because a module-scope generic is not resolvable from
  inside another generic's method body in this compiler (OLA-1813);
  the two must be kept in step. `keyHash` carries the documentation
  and the float policy.

- `fn keysEqual(...)`

  Field-wise key comparison: the canonical images of `left_key` and
  `right_key`, byte for byte. Inlined for the same reason as
  `keyHashOf`; see `keyHash` for the accepted key kinds and the float
  policy.

- `fn findSlot(...)`
- `fn grow(...)`
- `fn put(...)`
- `fn putMove(...)`

  Insert or replace a resource value by transferring ownership.
  `put`'s by-value form cannot be used for a drop-carrying `V`: the
  parameter would already be a duplicate owner of the value.

- `fn get(...)`
- `fn getPtr(...)`

  Borrow a stored value mutably, or null when absent. Mutation does
  not change key identity.

- `fn getPtrConst(...)`

  Borrow a stored value immutably, or null when absent.

- `fn remove(...)`
- `fn contains(...)`

  Whether `key` is present. Reads the slot **state** and never the
  value: the old implementation called `get` and discarded the
  result, which for a resource `V` ran `drop fn` on a value the map
  still owned.

- `fn clear(...)`
- `fn ensureTotalCapacity(...)`

  Reserve capacity for at least `expected` entries so that
  subsequent `put`/`getOrPut` calls up to that size cannot fail.

- `fn capacity(...)`

  Current allocated capacity (number of slots).

- `fn getOrPut(...)`

  If `key` exists, return pointers to its slot with
  `found_existing` set. Otherwise allocate a new slot, store `key`,
  and return its pointers with `found_existing` false; the caller
  must initialize the value.

- `fn getOrPutValue(...)`

  Look up `key`; if absent, insert `value`. Returns pointers to the
  stored slot.

- `fn fetchPut(...)`

  Insert `key` -> `value`, returning the previous pair when the key
  was already present.

- `fn fetchRemove(...)`

  Remove `key` and return the stored pair, if any.

- `fn putNoClobber(...)`

  Insert only if `key` is absent. If it is already present this is a
  no-op, so an existing entry is never clobbered.

- `fn getEntry(...)`

  Look up `key` and return pointers to its stored key and value.

- `fn getKey(...)`

  Copy out the stored key matching `key`, if any.

- `fn getKeyPtr(...)`

  Borrow the stored key matching `key`, if any.

- `fn removeByPtr(...)`

  Remove the entry whose key lives at `key_ptr` (as returned by
  `getKeyPtr`/`getEntry`). Dropping the value is left to this call.

- `fn clearRetainingCapacity(...)`

  Alias of `clear`; drops every value and empties the map while
  keeping the allocation.

- `fn clearAndFree(...)`

  Drop every value and free the backing storage.

- `fn clone(...)`

  Copy this map into a new map using the same allocator. Keys and
  values must be copyable (POD).

- `fn keyIterator(...)`

  Iterate over stored keys in slot order; yields pointers so resource
  values are never copied. The iterator is invalidated by mutation.

- `fn valueIterator(...)`

  Iterate over stored values in slot order; yields pointers.

- `fn deinit(...)`

### `const StringHashSet = struct`

Set of byte-string keys backed by `HashMap<u8>`.

Keys are owned copies (each `insert` duplicates the key; `remove`/`deinit`
free it). This is the string-keyed counterpart of `std.collections.hash_set`
— the two are named apart on purpose: `StringHashSet` takes `[]const u8`
keys and requires an explicit `deinit` (or `OwnedStringHashSet` for a
drop-managed value), while `hash_set.HashSet(T)` takes POD `T` keys and is
drop-managed. Prefer `hash_set.HashSet(T)` for integers/bools; reach for
this type only when the key is bytes.


**Fields:**

- `map`

**Methods:**

- `fn new(...)`

  Create an empty set using `allocator` for backing storage.

- `fn len(...)`
- `fn isEmpty(...)`
- `fn insert(...)`

  Add `key`. A no-op (aside from the allocation check) if already present.

- `fn contains(...)`
- `fn remove(...)`

  Remove `key`, returning whether it was present.

- `fn deinit(...)`

  Free backing storage (and every owned key). Not automatic — call it, or
  use `OwnedStringHashSet`.


### `const OwnedStringHashSet = struct`

Drop-managed `StringHashSet`; frees itself (and its owned keys) at scope exit.


**Methods:**

- `fn new(...)`

## Functions

### `fn canonicalF64Bits(`value`)`

Canonical bit pattern of an `f64` key, under the documented float policy.

`-0.0` folds to `+0.0` because `-0.0 == 0.0` is **true** in IEEE 754: if the
comparison said "equal" and the hash said "different", a lookup would miss.
Every NaN folds to one quiet NaN, which deliberately departs from IEEE's
`NaN == NaN` being false — see the float policy on `keyHash`.


### `fn canonicalF32Bits(`value`)`

Canonical bit pattern of an `f32` key; see `canonicalF64Bits`.


### `fn keyHash(`key`)`

Hash a key **field-wise**: from the key's own declared value, never from the
bytes of the object that happens to hold it.

Raw object bytes are *not* value identity. `struct { tag: u8, id: u32 }` is
eight bytes wide and three of them are **padding**, whose contents are
undefined, so two equal keys built at different sites usually differ there:
byte identity inserted a duplicate and then missed the lookup, and `remove`
failed silently.

## Accepted key kinds

`integer`, `bool`, `enum`, `f32`, `f64`. None of these has padding, so the
value's own bytes *are* its value.

## Rejected key kinds

Everything else — `struct`, tagged `union`, `array`, `optional`, pointer,
`slice`, `str`, `cstr`, function, `raw` — is a compile-time error naming the
alternative. Pointers, slices, and strings have identity **by address**, so a
map keyed on them answers "is this the same allocation", not "is this the
same value". A struct or union key has to be walked field by field, which
needs a recursive generic helper; that helper cannot be called from inside
another generic's method body in this compiler (OLA-1813), so the walk
cannot be expressed here yet. Until it can, a **compile error is strictly
better than a silent miss**: use `HashMap(V)` / `StringHashSet` for a
byte-string key, or fold the aggregate into an integer digest and key on
that.

## Float policy

Deliberate, and written down because IEEE `==` alone is not a policy for a
container:

- `-0.0` and `+0.0` are **the same key**. `-0.0 == 0.0` is true, and the
image canonicalizes the sign of zero away, so the two answers agree.
- **Every NaN is the same key**, canonicalized to one quiet NaN. Under
IEEE `==` a NaN key could never be found again and every `insert` of it
would append another entry, so a set fed NaNs would grow without bound.
NaN-insensitive equality is the standard resolution (Java's
`Double.hashCode`, Python's frozenset of hashables).


### `fn keyEqual(`left, right`)`

Field-wise key equality, built from the same canonical image as `keyHash` so
the two cannot disagree: equal keys always hash equal, by construction.

See `keyHash` for the accepted key kinds and the float policy.


### `fn setUnion(`self, other`)`

Insert every key from `other` into `self`.


### `fn setIntersect(`self, other`)`

Keep only keys also present in `other`.


### `fn setDifference(`self, other`)`

Remove every key that appears in `other`.


### `fn mapKeys(`map, out`)`

Write map keys into `out` (borrowed views into the map). Returns count.


### `fn mapValues(`map, out`)`

Write map values into `out` (copied by value). Returns count.


### `fn mapClone(`src, allocator`)`

Clone string-keyed map entries into a new map (keys re-owned).


## Enums

### `const SlotState = enum`

- `.empty`
- `.filled`
- `.tombstone`

