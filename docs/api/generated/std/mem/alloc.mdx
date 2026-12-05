---
title: "std.mem.alloc"
description: "Generated API reference for std.mem.alloc."
sidebar:
  label: "std.mem.alloc"
---

# API Reference: `std.mem.alloc`

Source: `mem/alloc.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const FailingAllocator = struct`

Allocator whose every request fails with `error.OutOfMemory`, recording
how many requests it refused so tests can assert that an OOM path was
actually exercised. Interior-mutable, so it is usable as
`*const dyn Allocator`:

```ara
var failing = alloc.FailingAllocator.init();
const a: *const dyn alloc.Allocator = &failing;
_ = a.allocBytes(16) catch {};
if (failing.alloc_attempts != 1) { return 1; }
```


**Fields:**

- `alloc_attempts`
- `realloc_attempts`
- `resize_attempts`
- `free_count`
- `bytes_requested`

**Methods:**

- `fn init(...)`
- `fn allocator(...)`

### `const FixedBufferAllocator = struct`

Bump allocator over a caller-provided buffer — the Ara port of Zig's
`std.heap.FixedBufferAllocator`.

`alloc` aligns and bumps; `free`/`rawFreeSized` reclaim the buffer tail
only when the block is the most recent allocation (a mid-buffer free is a
no-op); `resize` grows/shrinks in place under the same rule; `remap`
relocates when it cannot. `reset` rewinds to the start. Usable as
`*const dyn Allocator` via interior mutability.


**Fields:**

- `buffer`
- `end_index`

**Methods:**

- `fn init(...)`
- `fn allocator(...)`
- `fn reset(...)`

  Rewind to the start of the buffer, invalidating every prior allocation.

- `fn ownsPtr(...)`

  Whether `pointer` lies inside this allocator's buffer.

- `fn ownsSlice(...)`

  Whether every byte of `slice` lies inside this allocator's buffer.

- `fn isLastAllocation(...)`

  Whether `slice` is the most recent allocation. False negatives are
  possible when the last allocation was alignment-adjusted.


### `const U64Pool = struct`

Fixed-slot pool of `u64` values, now a thin wrapper over the ported object
pool (`std.mem.pool.MemoryPool(u64)`). Kept as a named surface for
existing callers and the `poolNew`/`poolAlloc`/`poolFree`/`poolDeinit`
free-function spelling.


**Fields:**

- `inner`

**Methods:**

- `fn init(...)`
- `fn alloc(...)`
- `fn free(...)`
- `fn deinit(...)`

## Functions

### `fn copyBytes(`destination, source, count`)`

Copy `count` bytes from `source` to `destination`. Overlap is not
handled; callers use it to preserve a prefix while relocating an
allocation, where the two regions are always disjoint.


### `fn mutFailing(`self`)`

### `fn defaultAllocator(``)`

The `Allocator` interface view of the process-wide `SmpAllocator`
singleton. `runtime.process.App.startup` installs this as the ambient heap.


### `fn arenaNew(`parent, chunk_size`)`

Historical free-function spelling of `ArenaAllocator.init`; `chunk_size`
preheats the first node when nonzero.


### `fn arenaAlloc(`arena, size, alignment`)`

Historical free-function spelling of the arena allocation path.


### `fn arenaReset(`arena`)`

Historical no-argument arena reset: rewind while retaining capacity.


### `fn arenaDeinit(`arena`)`

Historical free-function spelling of `ArenaAllocator.deinit`.


### `fn mutFba(`self`)`

### `fn fixedBufferInit(`buffer`)`

### `fn poolNew(`parent, capacity`)`

### `fn poolAlloc(`pool`)`

### `fn poolFree(`pool, slot`)`

### `fn poolDeinit(`pool`)`

