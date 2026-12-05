---
title: "std.mem.arena"
description: "Generated API reference for std.mem.arena."
sidebar:
  label: "std.mem.arena"
---

# API Reference: `std.mem.arena`

Source: `mem/arena.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const State = struct`

The arena's whole mutable state: the used and free node lists.

Zig deprecated default-initializing `ArenaAllocator`; use `State.init` and
`promote` (or `ArenaAllocator.init`) instead.


**Fields:**

- `used_list`
- `free_list`

**Methods:**

- `fn init(...)`
- `fn promote(...)`

  Combine stored state with a child allocator.


### `const Node = struct`

The word directly before a node's payload. `size`'s low bit is the
resize-in-progress flag, so `size` must always be even.


**Fields:**

- `size`
- `end_index`
- `next`

### `const NodeProbe = struct`

First-node probe result: a node (when the probe did not find room in the
current node) plus that node's previous capacity (used to size a fresh
node).


**Fields:**

- `node`
- `previous_size`

### `const ArenaAllocator = struct`

Arena over a child allocator. `init`/`promote` build one. The `state` is
public so it can be stored separately from the wrapper.


**Fields:**

- `child_allocator`
- `state`

**Methods:**

- `fn init(...)`

  Build an arena over `child_allocator`.

  `min_capacity`, when nonzero, preallocates the first node so its
  payload is at least that large. The historical Ara arena took an
  explicit initial chunk size; keeping the optional argument preserves
  those call sites. Zig's `init` has no capacity argument and allocates
  lazily, which `min_capacity == 0` gives.

- `fn allocator(...)`

  The `Allocator` interface view of this arena.

- `fn deinit(...)`

  Release every node back to the child allocator. Not threadsafe.

- `fn reset(...)`

  Reset the arena, keeping/freeing capacity as `mode` directs. Returns
  `false` when a `retain_*` preheat allocation failed; the arena is still
  fully functional, future allocations may just be slower. Not
  threadsafe.

- `fn queryCapacity(...)`

  Bytes currently owned by the arena, excluding the three-word node
  headers. Not threadsafe.


## Functions

### `fn mutArena(`self`)`

### `fn maxUsize(``)`

### `fn minUsize(`lhs, rhs`)`

### `fn alignForward(`value, alignment`)`

Round `value` up to a multiple of `alignment` with wrapping arithmetic.


### `fn alignDownToTwo(`value`)`

Round `value` down to a multiple of 2 (Zig's `alignBackward(usize, v, 2)`),
keeping the node-size resize flag free.


### `fn alignedIndex(`buf_ptr, end_index, alignment`)`

Zig's `alignedIndex`: the payload offset that aligns
`@intFromPtr(buf_ptr) + end_index`, computed with wrapping arithmetic
because `end_index` may transiently exceed the buffer length.


### `fn sliceAt(`base, length`)`

### `fn nodeHeaderAddress(`node`)`

### `fn allocatedSlice(`node`)`

The node's full allocated range (header included). Plain read: the caller
owns the node.


### `fn loadBuf(`node`)`

Zig's `Node.loadBuf`: the payload, with the size read atomically (it can
only grow, so the slice is always valid).


### `fn loadEndIndex(`node`)`

### `fn nodeBits(`node`)`

### `fn nodeFromBits(`bits`)`

### `fn claimNode(`pointer`)`

### `fn loadNode(`cell, order`)`

### `fn exchangeNode(`cell, value, order`)`

### `fn cmpxchgNode(`cell, expected, desired, success, failure`)`

Zig's `@cmpxchgStrong` over a `usize` node-address cell. `expected` is a raw
address (0 = null), matching the list representation.


### `fn loadFirstNode(`arena`)`

### `fn tryPushNode(`arena, node`)`

Publish `node` as the new `used_list` head. `node.next` must already be set
to the expected old head.


### `fn stealFreeList(`arena`)`

### `fn pushFreeList(`arena, first, last`)`

### `fn beginResize(`node`)`

Zig's `Node.beginResize`: atomically set the resize flag; `null` when
another thread already owns the resize. On success the returned slice is
the whole allocation.


### `fn endResize(`node, new_size`)`

Zig's `Node.endResize`: publish the (possibly grown) size and clear the
resize flag. Nodes never shrink here.


### `fn countListCapacity(`first_node`)`

### `fn resetOne(`arena, first_node_ptr, new_capacity`)`

Free every node except the last, then shrink the last to `new_capacity`
(or drop it when the target is just the header). Returns `false` when a
preheat allocation failed.


### `fn resetArena(`arena, mode`)`

### `fn arenaDeinit(`arena`)`

Free every node back to the parent allocator. Historical free-function
spelling of `ArenaAllocator.deinit`.


### `fn freeList(`arena, first_node`)`

### `fn preheat(`arena, capacity`)`

Preallocate one node whose payload is at least `capacity` bytes and publish
it as the used-list head.


### `fn allocFromFreeList(`arena, first_node, want, alignment`)`

Take a fitting node from the stolen free list (Zig's `from_free_list`
block).


### `fn probeFirstNode(`cur_first_node, want, alignment`)`

Probe the current used-list head for room, bumping `end_index` atomically
as Zig's `first_node:` block does.


### `fn allocateFreshNode(`arena, previous_size, want, alignment`)`

Allocate a fresh (cold-path) node big enough for `want` at `alignment`,
growing by the previous node's capacity as Zig does.


### `fn allocLoop(`arena, want, alignment, new_node_slot`)`

The allocation loop, split out so the caller can run the unused-new-node
cleanup without a `defer` (Zig uses `defer` over a mutable local).

Zig uses `continue :retry` from inside nested blocks; Ara's label handling
makes a labeled continue inside a labeled value block awkward, so a
`retry_iteration` flag skips the later stages instead.


### `fn tryResizeCurrent(`arena, node, want, alignment`)`

Zig's `resize:` block: try to grow the current node in place.


### `fn arenaAllocation(`arena, size, alignment`)`

### `fn arenaResize(`arena, pointer, old_size, new_size, alignment`)`

### `fn arenaFreeSized(`arena, pointer, size, alignment`)`

### `fn copyPrefix(`destination, source, old_size, new_size`)`

### `fn arenaNew(`parent, chunk_size`)`

Historical free-function spelling of `ArenaAllocator.init`; `chunk_size`
preheats the first node when nonzero.


### `fn arenaAlloc(`arena, size, alignment`)`

Historical free-function spelling of the arena allocation path.


### `fn arenaReset(`arena`)`

Historical no-argument reset: rewind while retaining capacity (Zig's
`retain_capacity`).


