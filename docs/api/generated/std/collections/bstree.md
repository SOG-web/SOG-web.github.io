---
title: "std.collections.bstree"
description: "Generated API reference for std.collections.bstree."
sidebar:
  label: "std.collections.bstree"
---

# API Reference: `std.collections.bstree`

Source: `collections/bstree.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Ordered set of byte-string keys (binary search tree).

`BstSet` stores owned copies of its keys, so iteration and `min`/`max` are
in ascending lexicographic order. It owns a heap allocation from the
captured `*const dyn Allocator`, released with `deinit`. Nodes are not
individually exposed and the tree is not balanced (a sorted insert order
degrades to O(n) operations) — use `ArrayHashMap`/`HashSet` for O(1)-ish
lookup instead. Single-threaded.

---

## Structs

### `const Node = struct`

Internal node. Links are type-erased opaque pointers because intrusive
self-referential checked *pointers* stay rejected; DOM-style
trees use owning `[]Self` slices instead. Every dereference happens inside a
`trust` block below.


**Fields:**

- `key`
- `left`
- `right`
- `parent`

### `const BstSet = struct`

Ordered set of byte-string keys backed by a plain (unbalanced) binary
search tree.

Keys are borrowed, not copied: the caller must keep every inserted key's
bytes alive (string literals are ideal) until the key is removed or the
set is deinitialized. The tree owns its nodes and releases them in
`deinit`.

Insertion order matters: sorted input degenerates to a linked list, so
recursive operations (`clear`, `deinit`) can reach O(n) depth.


**Fields:**

- `root`
- `length`
- `allocator`

**Methods:**

- `fn new(...)`

  Create an empty set using `allocator` for node storage.

- `fn count(...)`

  Number of stored keys.

- `fn isEmpty(...)`

  True when no keys are stored.

- `fn insert(...)`

  Insert `key`. Returns false when the key is already present.

- `fn contains(...)`

  True when `key` is present.

- `fn remove(...)`

  Remove `key`. Returns false when the key is absent.

- `fn min(...)`

  Smallest key, or null when the set is empty.

- `fn max(...)`

  Largest key, or null when the set is empty.

- `fn iterator(...)`

  In-order (ascending key) iterator borrowing the stored keys.

- `fn clear(...)`

  Drop every key, keeping the set usable.

- `fn deinit(...)`

  Release every node. Safe to call twice.

- `fn rootNode(...)`
- `fn findNode(...)`
- `fn unlinkNode(...)`
- `fn replaceChild(...)`

  Point `node`'s parent (or the root) at `replacement` and re-parent
  `replacement` when it is a real node. The left/right side is decided
  by key order, which is exact because keys are unique.

- `fn allocNode(...)`
- `fn freeSingle(...)`

  Release a single node that has already been detached from the tree.

- `fn freeSubtree(...)`

  Release a node and every node below it.


### `const BstIterator = struct`

Ascending-order cursor over a `BstSet`. Owned by the caller; invalidated
by any mutation of the set.


**Fields:**

- `current`

**Methods:**

- `fn next(...)`

  Next key in ascending order, or null at the end.


## Functions

### `fn asOpaque(`node`)`

### `fn claimNode(`pointer`)`

Claim the node pointers this module manufactures from opaque links: the
tree allocates its own nodes, so the addresses it hands back are live.


### `fn decodeNode(`link`)`

### `fn compareKeys(`a, b`)`

Byte-wise lexicographic comparison: -1, 0, or 1.


### `fn leftmostNode(`link`)`

### `fn nextInOrder(`node`)`

In-order successor link, or null when `node` is the maximum.


