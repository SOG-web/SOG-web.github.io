---
title: "std.datatypes.heap"
description: "Generated API reference for std.datatypes.heap."
sidebar:
  label: "std.datatypes.heap"
---

# API Reference: `std.datatypes.heap`

Source: `datatypes/heap.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Generic binary heap ordered by a caller comparator.

`Heap(T)` is a priority queue; the comparator is a function value
(`fn(*const T, *const T) bool`) — a named function or any captureless
closure literal coerce directly (a closure that captures values stays a
struct carrying its captures and is rejected with `A3009`). Ready-made
comparators and aliases ship for `i64` and `[]const u8` (`lessI64`,
`greaterString`, `MinHeapI64`, ...). The
heap owns a heap allocation from the captured `*const dyn Allocator` and
drops elements and storage in `deinit`. Single-threaded.

## Which entry point owns an element

The elements live in an `ArrayList(T)`, so `deinit` (and the `drop fn` at
scope exit) drops **every element still stored** — a drop-carrying `T` is
supported, not assumed away.

`push` **copies** (it reaches `ArrayList.append`), so a drop-carrying `T` is
`A3022` there: the copy check rejects the instantiation before the
destination's `drop` is emitted, so the slot past the live region is never
dropped into. `pushMove` **transfers** and is `@init`-based.

`pop` moves the top out to the caller, who must drop it; the heap re-fills
the vacated top slot from the last element with `@init`, and both sifts are
three-way `@init` moves, so sifting never drops a value that is still
stored. Every pushed element is therefore dropped exactly once — by `pop`'s
caller or by `deinit`.

---

## Structs

### `const Heap = struct`

Binary heap over `T`, ordered by a runtime comparator.

`compare(a, b)` must return true when `a` belongs closer to the top than
`b` (a strict partial order; ties stay put). Passing the comparator at
construction keeps the type usable without compile-time function values,
which the bootstrap compiler does not accept yet (see the module notes in
`MinHeapI64` / `MaxHeapI64` / `MinHeapString` for ready-made orderings).


**Fields:**

- `items`
- `compare`

**Methods:**

- `fn claimPtr(...)`
- `fn new(...)`

  Create an empty heap using `allocator` for backing storage.

- `fn count(...)`

  Number of stored elements.

- `fn len(...)`

  Alias of `count`.

- `fn isEmpty(...)`

  True when the heap stores no elements.

- `fn peek(...)`

  Borrow the top element, or null when empty. Valid until the next
  mutation.

- `fn push(...)`

  Insert a **copy** of `value`, keeping the heap order.

  Copies (it reaches `ArrayList.append`), so a drop-carrying `T` is
  `A3022` here and `pushMove` is the ownership-transferring form.

- `fn pushMove(...)`

  Insert `value`, **transferring ownership** to the heap, keeping the
  heap order. On success the heap owns the element and drops it in
  `deinit` or scope exit.

  `value` is consumed unconditionally: on `error.OutOfMemory` from the
  growth the heap drops it rather than leaking it.

- `fn pop(...)`

  Remove and return the top element, or null when empty. Ownership
  transfers to the caller, which must drop it.

  The top slot is moved out and is therefore dead, so the last element
  is `@init`-moved into it; an assignment there would drop the value
  that had just been moved out of it.

- `fn clear(...)`

  Remove every element, keeping the allocation.

- `fn deinit(...)`

  Release the backing storage. Safe to call twice.

- `fn slot(...)`

  Addresses are derived from the backing buffer instead of slice
  views so the borrow checker stays satisfied while elements move.

- `fn siftUp(...)`
- `fn siftDown(...)`

### `const MinHeapI64 = struct`

Min-heap of `i64` values. The bootstrap compiler rejects compile-time
function values (`Heap(i64, lessI64)` reports A3009), so the generic
`Heap` takes its comparator at construction and these concrete variants
bind a ready-made ordering. The same runtime comparator is reachable
directly through `Heap(i64).new(allocator, lessI64)`.


**Methods:**

- `fn new(...)`

### `const MaxHeapI64 = struct`

Max-heap of `i64` values.


**Methods:**

- `fn new(...)`

### `const MinHeapString = struct`

Min-heap of borrowed byte-string keys. Keys are compared lexicographically
and never copied; the caller keeps them alive for the heap's lifetime.


**Methods:**

- `fn new(...)`

### `const MaxHeapString = struct`

Max-heap of borrowed byte-string keys.


**Methods:**

- `fn new(...)`

## Functions

### `fn lessI64(`a, b`)`

Strictly-less ordering for `i64` (min-heap top).


### `fn greaterI64(`a, b`)`

Strictly-greater ordering for `i64` (max-heap top).


### `fn lessString(`a, b`)`

Lexicographic ordering for byte slices (min-heap top).


### `fn greaterString(`a, b`)`

Reverse lexicographic ordering for byte slices (max-heap top).


### `fn sliceLess(`a, b`)`

