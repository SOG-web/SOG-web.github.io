---
title: "std.collections.array_list"
description: "Generated API reference for std.collections.array_list."
sidebar:
  label: "std.collections.array_list"
---

# API Reference: `std.collections.array_list`

Source: `collections/array_list.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Growable arrays: `ArrayList(T)` with explicit cleanup and
`OwnedArrayList(T)` with automatic drop.

## Model

An `ArrayList(T)` owns a heap allocation from the `*const dyn Allocator`
captured at construction and grows geometrically. Appending copies plain
values (`append`, `appendSlice`); `appendMove` transfers a resource value
into the list. `pop`, `remove`, `swapRemove`, and `orderedRemove` transfer
ownership of the removed element back to the caller and do **not** drop it.
`clear` and `deinit` drop every stored element. `asSlice` and the `*Ptr`
accessors borrow the storage and stay valid only until the next mutation.
`OwnedArrayList(T)` is an `ArrayList(T)` with a `drop fn`, so it frees
itself at scope exit.

The list is not synchronized; guard shared use externally.

## Which entry point owns an element

Two different stores, two different rules:

- A store whose source is **already owned** — a `move` parameter, a
`move slot.*` that has just been read out, a `move` field — must be an
`@init`. An assignment there would run the destination's `drop` on
bytes that hold nothing, which for a heap owner is a use-after-free
followed by a double free. This is the `appendMove`/`insertMove`/
`*Move`-push family, and every `pop` re-fill and every sift step.
- A store that **copies** is left as an assignment on purpose: for a
drop-carrying `T` the copy check rejects the program with `A3022`
before any code is generated, so the assignment's `drop` of the
destination is never emitted. Writing those as `@init` instead would
*move* the source and silently turn a copy-only entry point into an
ownership transfer, which is why the by-value entry points below keep
`slot.* = value`.

So the by-value entry points (`append`, `appendSlice`, `insert`,
`insertAssumeCapacity`, `appendAssumeCapacity`, `appendSliceAssumeCapacity`,
`appendNTimes`, `clone`) are copy-only and reject a resource `T` with
`A3022`; the `*Move` entry points (`appendMove`, `insertMove`,
`appendMoveAssumeCapacity`, `insertMoveAssumeCapacity`) transfer. There is
no `appendSliceMove`: a `[]const T` source cannot be consumed, so the slice
entry points stay copy-only by construction.

`replaceRange` reserves the post-replacement capacity before it drops
anything, so `error.OutOfMemory` leaves the list exactly as it was.

## Example

A complete program that appends, borrows, pops, and lets an owned list drop
itself. Exit code `0`.

```ara
const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");

fn main() u8 {
var gpa = alloc.SmpAllocator {};
const allocator = &gpa;

var list = array_list.ArrayList(i32).new(allocator);
defer list.deinit();
list.append(10) catch return 1;
list.append(20) catch return 2;
if (list.len() != 2) return 3;
if (list.asSlice()[1] != 20) return 4;
const last = list.pop() orelse return 5;
if (last != 20) return 6;
list.clear();
if (!list.isEmpty()) return 7;

var owned = array_list.OwnedArrayList(u8).new(allocator);
owned.append(7) catch return 8;
return 0;
}
```

---

## Structs

### `const ArrayList = struct`

Factory for a growable array of `T` with manual lifetime management.

The returned open struct is `ArrayList(T)`; call `new` or `initCapacity`
to construct one and `deinit` to release it. `T` may be a resource type,
in which case stored resources are dropped by `clear`/`deinit`.


**Fields:**

- `items`
- `length`
- `capacity`
- `allocator`

**Methods:**

- `fn claimElem(...)`

  Element addresses are manufactured as `raw *T` (the backing store is
  a `[*]T`, and the offset arithmetic is done on the address). Raw
  never silently becomes checked, so a manufactured address that is
  handed back as a checked pointer goes through this claim — the
  OLA-932 shape. The adoption is true by construction: the list owns
  the allocation, and every caller of these accessors has already
  range-checked `index` against `self.length`.

- `fn claimConstElem(...)`

  Const counterpart of `claimElem`.

- `fn new(...)`

  Create an empty list using `allocator` for backing storage.

- `fn initCapacity(...)`

  Create an empty list pre-sized to hold `capacity` elements without
  further growth.

- `fn append(...)`

  Append a **copy** of `value`, growing storage if needed.

  Copies, so a drop-carrying `T` is `A3022` here; `appendMove`
  transfers one. The store stays an assignment on purpose: the copy
  check rejects a resource `T` before any code is generated, so the
  destination's `drop` is never emitted (see the module notes).

- `fn appendMove(...)`

  Append a resource by transferring ownership into the list.

- `fn appendSlice(...)`

  Append every element of `values`.

  Copies, so `T` must be copyable; a drop-carrying `T` is `A3022` here
  (`appendMove` per element is the ownership-transferring form).

- `fn ensureCapacity(...)`

  Grow backing storage so at least `needed` elements fit without
  reallocating again.

- `fn clear(...)`

  Drop and remove every element, keeping allocated capacity.

- `fn isEmpty(...)`

  True when the list holds no elements.

- `fn len(...)`

  Number of live elements (the `length` field). Matches the `len()`
  method every sibling container exposes.

- `fn pop(...)`

  Remove and return the last element. Ownership transfers to the
  caller (not dropped here).

- `fn getPtr(...)`

  Borrow a stored element without copying it. Use this for resource values.

- `fn getPtrMut(...)`

  Borrow a stored element mutably without copying it.

- `fn remove(...)`

  Remove and return the element at `index`, shifting later elements
  down one slot to keep order. Ownership transfers to the caller (not
  dropped here), same as `pop`.

- `fn swapRemove(...)`

  Remove and return the element at `index` in O(1) by moving the last
  element into its slot. Does not preserve order. Ownership transfers
  to the caller (not dropped here).

- `fn asSlice(...)`

  View the current elements as a slice, valid until the next mutation.

  ## Const-correctness: known hole

  This accessor takes a `*const` receiver but still hands back a
  **mutable** `[]T`, so a `*const ArrayList(T)` can be mutated through
  the view — a `[]const T` return is the correct signature, with
  `asSliceMut` for the mutable case. Narrowing it is a corpus-wide
  change, not a local one: `compiler_ara/src/lexer/scan.ara:646`
  returns `result.asSlice()` from a `[]tokens.Token` function, and
  `std/src/encoding/toml.ara:209` takes `&…asSlice()[index]` out of it,
  plus `std/src/encoding/{xml,csv}.ara`,
  `std/src/eventbus/eventbus.ara`, `std/src/readline/readline.ara`, and
  `std/src/meta/build.ara` write through the view. `asSliceMut` below
  is the destination for those, and the cutover is tracked in
  OLA-1880.

  Prefer `getPtr`/`getPtrMut` (bounds-checked, one element) or
  `getSlice` where the alias does not need to outlive the borrow.

- `fn asSliceMut(...)`

  Mutable view of the current elements, valid until the next mutation.

  The companion to `asSlice` for callers that hold a `*ArrayList(T)`
  and genuinely intend to write through the view. Elements written
  here are live values, so a plain store is correct: it drops the
  value it displaces, which is what overwriting an element means.

- `fn deinit(...)`

  Drop every element and free backing storage.

- `fn capacity(...)`

  Current allocated capacity (number of `T` slots).

- `fn insert(...)`

  Insert a **copy** of `item` at `index`, shifting the elements at and
  after `index` up one slot. `index` may equal the length (append).

  Copies, so `T` must be copyable; a drop-carrying `T` is `A3022`
  (`insertMove` transfers one).

- `fn insertMove(...)`

  Insert `item` at `index`, transferring ownership into the list, and
  shift the elements at and after `index` up one slot. `index` may
  equal the length (append). The shifted elements are `@init`-moved
  into the slot above them, and `item` is `@init`-moved into the
  vacated slot, so no live value is ever dropped by the shuffle.

- `fn insertAssumeCapacity(...)`

  Insert a copy of `item` at `index` without allocating. The caller
  must have reserved capacity for one more element.

- `fn insertMoveAssumeCapacity(...)`

  Insert `item` at `index`, transferring ownership, without
  allocating. The caller must have reserved capacity for one more
  element.

- `fn insertSlice(...)`

  Insert every element of `values` at `index`, shifting the
  elements at and after `index` up to make room.

  Copies, so `T` must be copyable; a drop-carrying `T` is `A3022`.
  The shifted region is moved with `@init` (its source is a `move`),
  so the shuffle never drops a live value.

- `fn insertSliceAssumeCapacity(...)`

  Insert every element of `values` at `index` without allocating. The
  caller must have reserved capacity for `values.len` more elements.

  The no-error form `replaceRange` needs: once the capacity for the
  post-replacement length is reserved, the window has to be rewritten
  without a second fallible allocation, or a failure between the drop
  and the insert would leave the list short.

- `fn orderedRemove(...)`

  Remove the element at `index`, shifting later elements down to
  keep order. Ownership transfers to the caller (not dropped here),
  same as `pop`.

- `fn orderedRemoveMany(...)`

  Remove every index in ascending order, keeping the remaining order.
  Duplicate indexes are removed once. Out-of-range indexes are
  ignored. Each removed element is dropped.

- `fn replaceRange(...)`

  Replace `len` elements starting at `start` with `new_items`,
  growing or shrinking the list as needed. The replaced elements are
  dropped. Returns quietly if the range is out of bounds.

  ## Failure leaves the list unchanged

  The capacity for the post-replacement length is reserved **before**
  anything is dropped. A fallible operation that removed the range
  first and then failed to grow would leave the caller with a shorter
  list and the replaced elements already destroyed (OLA-1757), so the
  `error.OutOfMemory` path here is observational: `length` and the
  live elements are exactly as they were on entry.

- `fn removeRange(...)`

  Drop and close the gap left by `len` elements at `start`.

- `fn addManyAsSlice(...)`

  Grow the length by `n` and return a slice over the new,
  uninitialized elements. `n` may be 0.

- `fn resize(...)`

  Set the length to `new_len`. Growing reserves capacity and leaves
  the new elements uninitialized; shrinking drops the removed
  elements.

- `fn shrinkAndFree(...)`

  Reduce the allocation to hold `new_len` elements (clamping
  `new_len` to the current length first) and drop any elements past
  it. If the smaller allocation cannot be obtained, the old
  allocation is kept and only the length is reduced.

- `fn shrinkRetainingCapacity(...)`

  Reduce the length to `new_len`, dropping the removed elements and
  keeping the allocation.

- `fn clearAndFree(...)`

  Drop every element and free the backing allocation.

- `fn clearRetainingCapacity(...)`

  Alias of `clear`; drops every element and keeps the allocation.

- `fn toOwnedSlice(...)`

  Hand the current elements to the caller and empty the list. The
  returned slice is allocated with the list's allocator and must be
  freed (or adopted with `fromOwnedSlice`) by the caller.

- `fn fromOwnedSlice(...)`

  Adopt `slice` as the list's backing storage. The slice must have
  been allocated with `allocator` and must not be freed separately.

- `fn clone(...)`

  Copy the list and its elements into a fresh list using the same
  allocator. Element values must be copyable (POD).

  A drop-carrying `T` is `A3022` here: two lists would own the same
  resource. The store is an assignment, so the copy check rejects the
  instantiation before the destination's `drop` is ever emitted.

- `fn ensureTotalCapacityPrecise(...)`

  Reserve room for exactly `new_capacity` elements, without
  geometric over-allocation.

- `fn ensureTotalCapacity(...)`

  Reserve capacity for at least `new_capacity` elements.

- `fn ensureUnusedCapacity(...)`

  Reserve room for `additional_count` more elements beyond the
  current length.

- `fn appendAssumeCapacity(...)`

  Append a **copy** of `value` without allocating. The caller must
  have reserved capacity for one more element.

  Copies, so a drop-carrying `T` is `A3022`
  (`appendMoveAssumeCapacity` transfers one).

- `fn appendMoveAssumeCapacity(...)`

  Append `value`, transferring ownership, without allocating. The
  caller must have reserved capacity for one more element.

- `fn appendSliceAssumeCapacity(...)`

  Append every element of `values` without allocating. The caller
  must have reserved capacity for `values.len` more elements.

  Copies, so a drop-carrying `T` is `A3022`.

- `fn appendNTimes(...)`

  Append a copy of `value` `n` times, growing storage as needed.

  Copies, so a drop-carrying `T` is `A3022` — `n` copies of one
  resource would be `n` owners.

- `fn last(...)`

  Copy the last element, or return null when the list is empty.

- `fn getLast(...)`

  Alias of `last`.

- `fn lastPtr(...)`

  Borrow the last element, or return null when the list is empty.

- `fn allocatedSlice(...)`

  View the whole allocation (live elements plus spare capacity).

- `fn unusedCapacitySlice(...)`

  View only the unused capacity after the live elements.


### `const ArrayListIter = struct`

Borrowing forward iterator over an `ArrayList(T)`.

Produced by `IntoIterator.into_iterator`; the snapshot holds the list's
data pointer and length, so mutating the list while iterating invalidates
it. `next` returns a copy of each element.


**Fields:**

- `items`
- `index`
- `length`

### `const OwnedArrayList = struct`

`ArrayList(T)` that frees its backing storage (and drops its elements) on
scope exit via `drop fn`. Construct with `new`; the drop glue already calls
`deinit`, so calling it explicitly too is redundant (though harmless —
`deinit` is idempotent).


**Methods:**

- `fn new(...)`

## Functions

### `fn hashBytes(`bytes`)`

Hash `bytes` with the library's default byte hash (`crypto.hash`).
Re-exported so list/map call sites can reach it without importing
`crypto.hash` directly. Pure; borrows `bytes`.


