---
title: "std.collections.deque"
description: "Generated API reference for std.collections.deque."
sidebar:
  label: "std.collections.deque"
---

# API Reference: `std.collections.deque`

Source: `collections/deque.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Double-ended queue backed by a resized circular buffer.

`Deque(T)` gives amortized O(1) `pushFront`/`pushBack` and
`popFront`/`popBack`, with `peek*`/`get*` borrowing elements. It owns a heap
allocation from the captured `*const dyn Allocator` and carries a `drop fn`,
so it frees itself at scope exit. `pop*` transfers element ownership to the
caller. Single-threaded.

## Which entry point owns an element

`pushBack`/`pushFront` **copy**, so a drop-carrying `T` is `A3022` in both:
the copy check rejects the instantiation before the destination's `drop` is
emitted, so the slot — inside spare capacity or freed by an earlier
`pop*` — is never dropped into.

`pushBackMove`/`pushFrontMove` **transfer**, and their store into that same
dead slot is an `@init`. The deque then owns the stored element and drops it
in `clear`, `deinit`, or scope exit. `popFront`/`popBack` move the element
out to the caller and leave the slot dead; the deque's own `ensureCapacity`
re-homes live elements with `@init` when it grows, so a reallocation after a
pop never drops anything.

---

## Structs

### `const Deque = struct`

Double-ended queue backed by a dynamically resized circular buffer.
Provides O(1) push and pop at both ends.


**Fields:**

- `buffer`
- `capacity`
- `head`
- `tail`
- `length`
- `allocator`

**Methods:**

- `fn claimSlot(...)`

  Slot addresses are manufactured as `raw *T` (the backing store is a
  `[*]T` and the ring index is folded into the offset). Raw never
  silently becomes checked, so a manufactured address handed back as a
  checked pointer goes through this claim — the OLA-932 shape. The
  adoption is true by construction: the deque owns the ring, and each
  accessor has already range-checked against `self.length` /
  `self.count`.

- `fn claimConstSlot(...)`

  Const counterpart of `claimSlot`.

- `fn new(...)`

  Create an empty deque that will allocate from `allocator` (borrowed; must
  outlive the deque). No allocation until the first push.

- `fn initCapacity(...)`

  Create an empty deque pre-sized to hold `cap` elements without further
  growth. Returns `error.OutOfMemory` on allocation failure.

- `fn len(...)`

  Number of elements currently stored.

- `fn capacity(...)`

  Number of element slots currently allocated.

- `fn isEmpty(...)`

  True when the deque holds no elements.

- `fn ensureCapacity(...)`

  Grow (geometrically) so at least `needed` elements fit without another
  reallocation. Existing elements are preserved; may move storage.

- `fn pushBack(...)`

  Append a **copy** of `item` at the back (amortized O(1)); grows if
  needed.

  Copies, so a drop-carrying `T` is `A3022` here; use `pushBackMove`
  to hand one to the deque. The store stays an assignment on purpose:
  the copy check rejects a resource `T` before any code is generated
  (see the module notes).

- `fn pushBackMove(...)`

  Append `item` at the back, **transferring ownership** to the deque
  (amortized O(1)); grows if needed. On success the deque owns the
  element and drops it in `clear`, `deinit`, or scope exit.

  `item` is consumed unconditionally: on `error.OutOfMemory` from the
  growth the deque drops it rather than leaking it, so the caller's
  binding is moved out either way.

- `fn pushFront(...)`

  Prepend a **copy** of `item` at the front (amortized O(1)); grows if
  needed. Copies, so a drop-carrying `T` is `A3022`;
  `pushFrontMove` transfers one.

- `fn pushFrontMove(...)`

  Prepend `item` at the front, **transferring ownership** to the deque
  (amortized O(1)); grows if needed. On success the deque owns the
  element and drops it in `clear`, `deinit`, or scope exit.

  `item` is consumed unconditionally: on `error.OutOfMemory` from the
  growth the deque drops it rather than leaking it.

- `fn popFront(...)`

  Remove and return the front element, or `null` when empty. Ownership
  transfers to the caller.

- `fn popBack(...)`

  Remove and return the back element, or `null` when empty. Ownership
  transfers to the caller.

- `fn peekFront(...)`

  Borrow the front element, or `null` when empty. Valid until the next
  mutation.

- `fn peekBack(...)`

  Borrow the back element, or `null` when empty. Valid until the next
  mutation.

- `fn get(...)`

  Borrow element `index` counting from the front (0-based), or `null` when
  out of range. Valid until the next mutation.

- `fn getMut(...)`

  Borrow element `index` mutably, or `null` when out of range. Valid until
  the next mutation.

- `fn clear(...)`

  Drop every element and reset to empty, keeping the allocation.

- `fn deinit(...)`

  Drop all elements and free the backing allocation. Also runs at scope exit
  via `drop fn`; do not call it explicitly as well.


