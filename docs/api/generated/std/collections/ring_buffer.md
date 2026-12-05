---
title: "std.collections.ring_buffer"
description: "Generated API reference for std.collections.ring_buffer."
sidebar:
  label: "std.collections.ring_buffer"
---

# API Reference: `std.collections.ring_buffer`

Source: `collections/ring_buffer.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Fixed-capacity circular FIFO buffer.

`RingBuffer(T)` stores at most `capacity` elements. `push` refuses when full
(returns `false`), while `pushOverwrite` evicts and returns the oldest
element. It owns its buffer from the captured `*const dyn Allocator` and
carries a `drop fn`, so it frees itself at scope exit. `pop` transfers
element ownership to the caller. Single-threaded.

## Which entry point owns an element

`push` and `pushOverwrite` **copy**, so a drop-carrying `T` is `A3022` in
both: the copy check rejects the instantiation before the destination's
`drop` is emitted, so the slot — which holds no live value, being past the
live window or freed by an earlier `pop` — is never dropped into.

`pushMove` and `pushOverwriteMove` **transfer**, and their store into that
same dead slot is an `@init` (an assignment would run `drop` on the
allocator's bytes). The buffer then owns the stored element and drops it in
`clear`, `deinit`, or scope exit. `pushOverwriteMove` returns the evicted
element to the caller instead of dropping it, so that one is dropped
exactly once — by the caller — and the remaining `capacity - 1` by the
buffer.

---

## Structs

### `const RingBuffer = struct`

Fixed-capacity circular FIFO ring buffer.


**Fields:**

- `buffer`
- `capacity`
- `head`
- `tail`
- `count`
- `allocator`

**Methods:**

- `fn claimSlot(...)`

  Slot addresses are manufactured as `raw *T` (the backing store is a
  `[*]T` and the ring index is folded into the offset). Raw never
  silently becomes checked, so a manufactured address handed back as a
  checked pointer goes through this claim — the OLA-932 shape. The
  adoption is true by construction: the buffer owns the ring, and both
  accessors have already checked `self.count != 0`.

- `fn claimConstSlot(...)`

  Const counterpart of `claimSlot`.

- `fn init(...)`

  Create a ring buffer holding at most `capacity` elements, allocating the
  backing store from `allocator` (borrowed; must outlive the buffer).
  `capacity == 0` yields a usable empty buffer that stores nothing. Returns
  `error.OutOfMemory` on allocation failure.

- `fn len(...)`

  Number of elements currently stored.

- `fn capacity(...)`

  Maximum number of elements the buffer can hold.

- `fn isFull(...)`

  True when the buffer holds `capacity` elements.

- `fn isEmpty(...)`

  True when the buffer holds no elements.

- `fn push(...)`

  Append a **copy** of `item` at the back. Returns `false` without
  storing when the buffer is full (use `pushOverwrite` to evict
  instead).

  Copies, so a drop-carrying `T` is `A3022` here; use `pushMove` to
  hand one to the buffer, which then owns it and drops it in
  `clear`/`deinit`/scope exit. The store stays an assignment on
  purpose: the copy check rejects a resource `T` before any code is
  generated (see the module notes).

- `fn pushMove(...)`

  Append `item` at the back, **transferring ownership** to the
  buffer. On success the buffer owns the element and drops it in
  `clear`/`deinit`/scope exit.

  `item` is consumed unconditionally: when the buffer is full (or has
  zero capacity) nothing is stored and the buffer drops `item` rather
  than leaking it, so the caller's binding is moved out either way.
  Check `isFull()` first when the value must survive.

- `fn pushOverwrite(...)`

  Append a **copy** of `item`, evicting and returning the oldest
  element when full. Returns `null` when nothing was evicted (or the
  capacity is zero). The caller owns the returned element; it is not
  dropped here, so a resource `T` is `A3022` here.

- `fn pushOverwriteMove(...)`

  Append `item`, **transferring ownership** to the buffer, evicting
  and returning the oldest element when full. Returns `null` when
  nothing was evicted (or the capacity is zero). The caller owns the
  returned element and must drop it; the buffer owns everything else
  and drops it in `clear`/`deinit`/scope exit. Exactly one drop per
  element: the evicted one when the caller drops it, the rest when the
  buffer is cleared.

- `fn pop(...)`

  Remove and return the oldest element, or `null` when empty. Ownership
  transfers to the caller; the element is not dropped here.

- `fn peek(...)`

  Borrow the oldest element without removing it, or `null` when empty.

- `fn peekMut(...)`

  Borrow the oldest element mutably without removing it, or `null` when
  empty.

- `fn clear(...)`

  Drop every stored element and reset to empty, keeping the allocation.

- `fn deinit(...)`

  Drop all elements and free the backing allocation. Also runs at scope exit
  via `drop fn`; do not call it explicitly as well.


