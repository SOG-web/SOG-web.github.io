---
title: "std.collections.pool"
description: "Generated API reference for std.collections.pool."
sidebar:
  label: "std.collections.pool"
---

# API Reference: `std.collections.pool`

Source: `collections/pool.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Fixed-capacity object pool with an intrusive free list.

`Pool(T)` allocates storage for `capacity` values of `T` in one block.
`acquire` hands out a pointer to a free slot and `release` returns it. The
free list is threaded through the slots themselves: while a slot is free,
the last `@sizeOf(usize)` bytes of that slot hold the encoded index of the
next free slot. The link sits after the value bytes, so the free list never
disturbs a slot's value and pool state needs no per-slot allocation and no
auxiliary index array.

Ownership contract:

- Every handle returned by `acquire` must come back to `release` exactly
once, and only to the pool that produced it. `release` **enforces**
this: it checks that the handle addresses a slot base of *this* pool
and that the slot is currently checked out, and aborts with a named
message otherwise. A foreign pointer, an interior pointer such as
`&obj.field`, and a second release of the same handle are all rejected
instead of writing a free-list link past the end of the slab, into a
live neighbour, or onto an already-free slot.
- `release` does not run a destructor and does not reset the value. Drop
or deinitialize any resources held by `T` *before* releasing; the value
stays in the slot and is still there on the next `acquire`. Use
`acquireInit` to install a value in a slot that does not have one.
- `deinit` frees the single backing allocation. It aborts if any handle is
still checked out, because it cannot drop those `T`s and would leave
the caller holding pointers into freed storage. It does not run `T`
destructors. `deinit` is idempotent, and `drop fn` calls it, so
`deinit` followed by `drop` is safe.

`T` should be a plain-data type. Slots are zero-filled while the pool is
created, and an optional `create_fn` then runs once per slot to install an
initial value; neither step runs `T` initializers automatically.

Not thread-safe: `acquire`, `release`, and `deinit` are not synchronized.

---

## Structs

### `const Pool = struct`

**Fields:**

- `base`
- `slot_size`
- `slot_align`
- `capacity`
- `free_head`
- `in_use`
- `allocator`

**Methods:**

- `fn new(...)`

  Create a pool with room for `capacity` values, using `allocator`
  for the single backing allocation.

  Every slot is zero-filled, then `create_fn` (when given) is called
  once per slot with a pointer to its value. `create_fn` writes only
  the value bytes, so its result survives release and re-acquire.
  `capacity` may be zero: such a pool always returns `null` from
  `acquire` and owns no storage.

- `fn acquire(...)`

  Take a free slot, or `null` when every slot is in use.

  The returned pointer is a **borrowed view into pool storage**, not
  an owned `T`: the bytes it addresses may hold the previous
  occupant's value (or the zero fill from `new`) until the caller
  writes its own. Assigning to a drop type would run `drop` on those
  bytes, so use `acquireInit` to place a value in a fresh slot.
  The slot's link word is tagged as checked out, which is what lets
  `release` reject a foreign or repeated handle.

- `fn acquireInit(...)`

  Take a free slot and initialize it with `value`, transferring
  ownership.

  This is the correct entry point for a resource `T`: it writes the
  slot with `@init`, which is the form the language defines for
  storage that holds no live value, instead of an assignment that
  would run `drop` on the zero fill `new` left there.

  Returns `null` when every slot is in use, and `value` is then
  dropped by the parameter's own scope exit: the call site already
  moved it, and an explicit `drop` of a function parameter is
  rejected (`A3023`), so handing it back is not an option. A caller
  that must keep the value on exhaustion should check `isFull` first
  and use `acquire` + `initSlot`.

- `fn initSlot(...)`

  Place `value` in a slot returned by `acquire`, using the form the
  language defines for storage that holds no live value.

  `acquireInit` in two steps, for a caller that has already
  established the pool is not full and therefore keeps ownership of
  `value` until the slot exists. `handle` is validated exactly as
  `release` validates it, so a stale or foreign slot is rejected here
  too instead of writing into arbitrary storage.

- `fn release(...)`

  Return a handle obtained from `acquire` to the free list. The
  handle is invalid after this call; the slot's value bytes are left
  untouched.

  Aborts rather than corrupting the free list when `handle` is not a
  live handle of this pool: a pointer outside the slab, an interior
  pointer that is not a slot base, and a handle that has already been
  released are each rejected. The check is unconditional (not gated
  on debug assertions) because the alternative is heap corruption
  from fully checked code.

- `fn count(...)`

  Slots currently checked out.

- `fn freeCount(...)`

  Slots available to `acquire`.

- `fn capacity(...)`

  Total number of slots.

- `fn isEmpty(...)`
- `fn isFull(...)`
- `fn deinit(...)`

  Free the backing allocation. Every handle must already be
  released; `deinit` aborts if any is still checked out, because it
  cannot drop those `T`s and the storage it frees is what the
  outstanding handles point into. Idempotent.

- `fn slotAddress(...)`
- `fn slotIndexOf(...)`

  Slot index for a handle, or an abort when `handle` is not a slot
  base of this pool.

  The three rejections are the three ways the old arithmetic
  `(address - base) / slot_size` silently did damage:

  - `address < base` made the subtraction underflow, so the index
  was enormous and `writeLink` landed arbitrarily far past the
  slab;
  - `address - base >= capacity * slot_size` produced an index at
  or past `capacity`, writing the link one slot past the end of
  the allocation;
  - a misaligned interior pointer (for example `&obj.field`)
  rounded *down* to the containing slot, so the link was written
  into the middle of a live neighbouring object.

  All three are checked before any division, so a rejected handle
  never reaches `writeLink`.

- `fn slotAt(...)`

  Pointer to the slot's value, at the start of the slot.

  The address is manufactured (`base + index * slot_size` over one
  `rawAlloc` block), so it is a `raw` place until the claim below
  adopts it. That claim is the OLA-932 shape: raw never silently
  becomes checked, and the pool *is* the owner of the block the
  handle points into, so the adoption is true by construction.

- `fn claimSlot(...)`
- `fn rawSlot(...)`

  Bounds-checked view of one whole slot, used to zero slots while the
  pool is created.

- `fn linkAddress(...)`

  Address of the free-list link: the last `usize` of the slot, after
  the value bytes.

- `fn readLink(...)`
- `fn writeLink(...)`

## Functions

### `fn roundUp(`value, alignment`)`

