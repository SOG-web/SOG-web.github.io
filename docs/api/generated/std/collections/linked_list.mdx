---
title: "std.collections.linked_list"
description: "Generated API reference for std.collections.linked_list."
sidebar:
  label: "std.collections.linked_list"
---

# API Reference: `std.collections.linked_list`

Source: `collections/linked_list.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Doubly linked list with one heap node per element.

`LinkedList(T)` allocates a node per `push`, frees it per `pop`/`clear`, and
carries a `drop fn`, so it frees itself at scope exit. `pop*` transfers
element ownership to the caller. It owns its nodes from the captured
`*const dyn Allocator`. Single-threaded.

---

## Structs

### `const Node = struct`

Node in a doubly-linked list.


**Fields:**

- `value`
- `prev`
- `next`

### `const LinkedList = struct`

Generic doubly-linked list with dynamic node allocation.


**Fields:**

- `head`
- `tail`
- `length`
- `allocator`

**Methods:**

- `fn claimNode(...)`

  Node addresses are manufactured as `raw *const T` (the head/tail
  links are stored as `?*anyopaque` and re-typed at the point of
  return). Raw never silently becomes checked, so a manufactured
  address handed back as a checked pointer goes through this claim —
  the OLA-932 shape. The adoption is true by construction: the list
  owns every node it links, and both ends are `some` before the claim
  is reached.

- `fn new(...)`

  Create an empty list that will allocate nodes from `allocator` (borrowed;
  must outlive the list).

- `fn len(...)`

  Number of elements currently stored.

- `fn isEmpty(...)`

  True when the list holds no elements.

- `fn pushBack(...)`

  Append `item` at the back, allocating a node. Returns `error.OutOfMemory`
  if node allocation fails.

- `fn pushFront(...)`

  Prepend `item` at the front, allocating a node. Returns
  `error.OutOfMemory` if node allocation fails.

- `fn popFront(...)`

  Remove and return the front element (freeing its node), or `null` when
  empty. Ownership transfers to the caller.

- `fn popBack(...)`

  Remove and return the back element (freeing its node), or `null` when
  empty. Ownership transfers to the caller.

- `fn peekFront(...)`

  Borrow the front element, or `null` when empty.

- `fn peekBack(...)`

  Borrow the back element, or `null` when empty.

- `fn clear(...)`

  Remove and drop every element, freeing all nodes but keeping the list
  usable.

- `fn deinit(...)`

  Drop every element and free all nodes. Also runs at scope exit via
  `drop fn`; do not call it explicitly as well.


