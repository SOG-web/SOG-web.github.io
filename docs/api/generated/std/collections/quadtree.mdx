---
title: "std.collections.quadtree"
description: "Generated API reference for std.collections.quadtree."
sidebar:
  label: "std.collections.quadtree"
---

# API Reference: `std.collections.quadtree`

Source: `collections/quadtree.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

2-D spatial index (quadtree).

Insert points with a `usize` payload and query rectangles; `queryRect` fills
a caller slice, `queryAlloc` allocates a result with the tree's allocator.
The tree owns its nodes from the captured `*const dyn Allocator`, released
with `deinit`. Uses `f64` coordinates; single-threaded.

---

## Structs

### `const Point = struct`

A 2D point carrying an opaque caller payload.


**Fields:**

- `x`
- `y`
- `payload`

### `const Rect = struct`

Axis-aligned rectangle with `(x, y)` as its north-west corner.


**Fields:**

- `x`
- `y`
- `width`
- `height`

### `const Node = struct`

Internal quad node. `children` is a type-erased `[*]Node` holding exactly
four sub-nodes once split; intrusive self-referential checked pointers stay
rejected (DOM-style trees use owning `[]Self` slices; spatial
indexes keep opaque links). Decoded with `trust` below.


**Fields:**

- `bounds`
- `depth`
- `points`
- `children`

### `const Quadtree = struct`

Fixed-bounds 2D quadtree over `(x, y, payload)` points.

Bounds policy: the root rectangle is fixed at construction and inserts
outside it (inclusive edges) are rejected with `false`.

Leaf policy: a leaf holds at most `leaf_capacity` points; when it grows
past that and its depth is below `max_depth` it splits into four children
and redistributes its points. A point on a split line belongs to the
east/south child (`x >= mid`, `y >= mid`), so every point lives in exactly
one leaf and queries never report duplicates. Depth is capped, after which
a leaf keeps growing, so `insert` always terminates.

The tree owns every node and point list; `deinit` releases them.


**Fields:**

- `allocator`
- `bounds`
- `leaf_capacity`
- `max_depth`
- `root`
- `length`

**Methods:**

- `fn init(...)`

  Create an empty tree over the fixed rectangle. `leaf_capacity` is the
  maximum points per leaf before a split; `max_depth` caps subdivision
  (depth 0 is the root).

- `fn count(...)`

  Number of inserted points.

- `fn boundsRect(...)`

  The fixed root rectangle.

- `fn contains(...)`

  True when `(x, y)` lies inside the fixed bounds (edges inclusive).

- `fn insert(...)`

  Insert a point. Returns false when `(x, y)` is outside the fixed
  bounds; the payload is stored verbatim.

- `fn queryRect(...)`

  Copy every point inside `rect` into `out` (up to `out.len`) and return
  the number written. Use `queryCount` to size `out` first, or
  `queryAlloc` to get an exact allocation.

- `fn queryCount(...)`

  Number of points inside `rect`.

- `fn queryAlloc(...)`

  Allocate an exact slice of the points inside `rect` with the tree's
  allocator. The caller frees it with `allocator.free(Point, slice)`.

- `fn clear(...)`

  Drop every point, keeping the same fixed bounds.

- `fn deinit(...)`

  Release every node and point list. Safe to call twice.

- `fn split(...)`
- `fn freeChildren(...)`
- `fn freeSubtree(...)`

  Free a standalone node (the root or a freshly allocated child) and
  everything below it.

- `fn freeNodeContents(...)`

  Release the point list and, when split, the four-child array of
  `node` together with its descendants. Child nodes live inside that
  array allocation, so their slots are never freed individually.


## Functions

### `fn newNodeValue(`allocator, bounds, depth`)`

### `fn newNode(`allocator, bounds, depth`)`

### `fn newNodeOpaque(`allocator, bounds, depth`)`

### `fn asOpaque(`node`)`

### `fn claimNode(`pointer`)`

Claim the pointers this module manufactures from opaque links and
unbounded child arrays: the tree stores its own nodes, so the addresses it
hands back are live for the caller's use.


### `fn nodePointer(`link`)`

### `fn childrenPointer(`node`)`

### `fn childPointer(`children, index`)`

### `fn writeChild(`children, index, value`)`

Store a node value into a freshly allocated child slot. Written through
the same `claimNode` path as `childPointer` because indexing an
unbounded `[*]T` requires an asserted pointer.

The store is an `@init` because the slot is freshly allocated and holds no
live value: an assignment there would run the incoming value's `drop` on
uninitialized bytes. `Node` carries no `drop fn` today (its `points` list is
a plain `ArrayList(Point)` with a non-drop `Point`), so for the current
`Node` this is behaviour-preserving; it is written as an init so that
promoting a field to a resource cannot silently make it a drop-garbage
store. The value is **copied**, so a `Node` that grows a resource field
would be `A3022` here until a `writeChildMove` exists.


### `fn quadrantIndex(`midx, midy, x, y`)`

Quadrant index: 0 = west/north, 1 = east/north, 2 = west/south,
3 = east/south. Points on a split line go east/south.


### `fn containsPoint(`rect, x, y`)`

### `fn pointInRect(`rect, x, y`)`

### `fn rectsOverlap(`a, b`)`

### `fn collectRect(`node, rect, out, written`)`

### `fn collectCount(`node, rect, written`)`

### `fn collectAll(`node, rect, list`)`

