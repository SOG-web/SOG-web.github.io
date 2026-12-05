---
title: "std.collections.priority_queue"
description: "Generated API reference for std.collections.priority_queue."
sidebar:
  label: "std.collections.priority_queue"
---

# API Reference: `std.collections.priority_queue`

Source: `collections/priority_queue.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Priority queues: a fixed `BinaryHeap` of `u64` and a generic
`PriorityQueue(T)`.

Both own a heap allocation from the captured `*const dyn Allocator` and
carry a `drop fn`, so they free themselves at scope exit. `pop` transfers
element ownership to the caller. The generic form takes a comparator
(`fn(*const T, *const T) bool`): a named function or any captureless
closure literal (a captureless closure is an ordinary function value and
coerces directly); a closure that captures values stays a struct carrying
its captures and is rejected with `A3009`. Single-threaded.

## Which entry point owns an element

`PriorityQueue(T).push` **copies**, so a drop-carrying `T` is `A3022` there:
the copy check rejects the instantiation before the destination's `drop` is
emitted, so the fresh-capacity slot is never dropped into. `pushMove`
**transfers**, and its store into that same dead slot is an `@init`; the
queue then owns the element and drops it in `clear`, `deinit`, or scope
exit.

`pop` moves the top out to the caller (the caller drops it — the queue does
not) and re-fills the vacated top slot from the last element with `@init`:
an assignment there would drop the value it had just moved out. Both sifts
are three-way `@init` moves, so sifting a resource element never drops a
value that is still stored. Every element is therefore dropped exactly once,
by `clear`/`deinit` or by the caller of `pop`. `BinaryHeap` is fixed to
`u64` and has no drop-carrying element type.

---

## Structs

### `const BinaryHeap = struct`

Min-heap of `u64` values (priority queue).


**Fields:**

- `items`

**Methods:**

- `fn new(...)`

  Create an empty min-heap that will allocate from `allocator` (borrowed).

- `fn len(...)`

  Number of values currently in the heap.

- `fn isEmpty(...)`

  True when the heap holds no values.

- `fn push(...)`

  Insert `value`, maintaining the min-heap order. Grows as needed; returns
  `error.OutOfMemory` on failure.

- `fn peek(...)`

  Return the smallest value without removing it, or `null` when empty.

- `fn pop(...)`

  Remove and return the smallest value, or `null` when empty.

- `fn deinit(...)`

  Free the backing allocation. Also runs at scope exit via `drop fn`; do not
  call it explicitly as well.


### `const PriorityQueue = struct`

Generic priority queue ordered by custom comparator.
`compare(a, b)` returns true if `a` has higher priority than `b` (e.g. `a.* < b.*` for min-heap).


**Fields:**

- `items`
- `length`
- `capacity`
- `allocator`
- `compare`

**Methods:**

- `fn asChecked(...)`

  Table slots are manufactured as `raw *T`; claim before the
  public comparator which still takes checked `*const T`.

- `fn new(...)`

  Create an empty queue ordered by `compare`.

  `compare(a, b)` must return `true` when `a` should come out before `b`
  (e.g. `fn less(a: *const T, b: *const T) bool { return a.* < b.*; }` for a
  min-queue). Any function value works here: a named function or a
  captureless closure literal coerce to `fn(*const T, *const T) bool`
  directly; a closure that captures values stays a struct carrying its
  captures and is rejected with `A3009`. Borrows `allocator`.

- `fn len(...)`

  Number of values currently in the queue.

- `fn isEmpty(...)`

  True when the queue holds no values.

- `fn capacity(...)`

  Number of element slots currently allocated.

- `fn ensureCapacity(...)`

  Grow so at least `needed` elements fit without another reallocation.
  Preserves the heap order; may move storage.

- `fn push(...)`

  Insert a **copy** of `value`, sifting it up to its priority position.
  Grows as needed.

  Copies, so a drop-carrying `T` is `A3022` here; use `pushMove` to
  hand one to the queue. The store stays an assignment on purpose: the
  copy check rejects a resource `T` before any code is generated (see
  the module notes). The sift that follows is a three-way `@init`
  move, so it never drops the value it just moved out.

- `fn pushMove(...)`

  Insert `value`, **transferring ownership** to the queue, sifting it
  up to its priority position. Grows as needed. On success the queue
  owns the element and drops it in `clear`, `deinit`, or scope exit.

  `value` is consumed unconditionally: on `error.OutOfMemory` from the
  growth the queue drops it rather than leaking it.

- `fn peek(...)`

  Borrow the highest-priority element, or `null` when empty. Valid until the
  next mutation.

- `fn pop(...)`

  Remove and return the highest-priority element, or `null` when empty.
  Ownership transfers to the caller.

  The top slot is moved out and is therefore dead, so the last element
  is `@init`-moved into it. An assignment there would drop the value
  that had just been moved out of it, which for a resource is a
  double free.

- `fn siftUp(...)`

  Three-way move that never drops a live value: after
  `tmp = move cur_slot.*` the `cur` slot is dead, so the parent is
  `@init`-moved into it; after that the parent slot is dead, so `tmp`
  is `@init`-moved into it. Plain assignments dropped the value each
  slot had just given up (OLA-1757).

- `fn siftDown(...)`
- `fn clear(...)`

  Drop every element, keeping the allocation.

- `fn deinit(...)`

  Drop all elements and free the backing allocation. Also runs at scope exit
  via `drop fn`; do not call it explicitly as well.


## Functions

### `fn siftDownHeap(`self, start`)`

