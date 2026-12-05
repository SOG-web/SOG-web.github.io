---
title: "std.mem.smp"
description: "Generated API reference for std.mem.smp."
sidebar:
  label: "std.mem.smp"
---

# API Reference: `std.mem.smp`

Source: `mem/smp.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const ThreadState = struct`

Per-thread metadata. The leading padding separates adjacent slots to limit
false sharing (Ara has no field-alignment attribute yet, so this is a
best-effort rather than a cache-line guarantee).


**Fields:**

- `pad`
- `lock_word`
- `next_addrs`
- `remaining`
- `frees`

### `const State = struct`

Global singleton state.


**Fields:**

- `ready`
- `cpu_count`
- `alloc_calls`
- `free_calls`
- `large_count`
- `page`
- `large_lock`
- `large_cache`
- `large_cache_bytes`
- `large_cache_count`
- `threads`

### `const Stats = struct`

Counters a leak check or benchmark can read.


**Fields:**

- `alloc_calls`
- `free_calls`
- `large_count`
- `cpu_count`
- `slab_count`
- `cached_count`
- `cached_bytes`

### `const SmpAllocator = struct`

Zero-sized handle to the singleton. See `std.mem.alloc.SmpAllocator`.


## Functions

### `fn state(``)`

### `fn readWord(`address`)`

### `fn writeWord(`address, value`)`

### `fn copyBytes(`destination, source, count`)`

### `fn minSize(`a, b`)`

### `fn traceAlloc(`pointer, size`)`

### `fn traceFree(`pointer`)`

### `fn classFor(`size`)`

Smallest class whose payload holds `size`, or `CLASS_COUNT` when `size`
needs the page path. `@clz` makes this O(1).


### `fn capacityOf(`class`)`

Payload capacity of `class`.


### `fn slotSize(`class`)`

Bytes consumed by one slot of `class`: the payload plus its class tag.


### `fn slotsPerSlab(`class`)`

Fresh slots carved from one slab for `class`.


### `fn ensureReady(``)`

Build the page backend once, safely under first-use contention.


### `fn queryHostCpuCount(``)`

### `fn getCpuCount(``)`

Logical CPU count, cached in the singleton after the first call. Falls back
to a single slot when the host cannot report a count.


### `fn tryAcquire(`t`)`

### `fn releaseThread(`t`)`

### `fn acquireThread(``)`

Acquire a metadata slot, preferring this thread's last slot. Scans the
remaining slots on contention and only spins as a last resort (which
requires every slot to be held at once).


### `fn tagSlot(`slot, class`)`

### `fn allocSmall(`class`)`

Serve a small request from `class`'s sharded freelist/bump pointer, mapping
a new slab when needed. Returns `null` only when the page backend refuses.


### `fn addrToRaw(`address`)`

### `fn lockLargeCache(`s`)`

Acquire/release the segment-cache lock. Critical sections are a few
free-list pointer updates, so a test-and-set spin is appropriate (the same
trade `std.mem.slab`'s `SpinLock` documents).


### `fn unlockLargeCache(`s`)`

### `fn takeCachedLarge(`s, bucket, need`)`

Pop a cached segment in `bucket` whose recorded payload is at least `need`,
or `0`. Caller holds the cache lock. Scans the short bucket list (bounded by
`large_cache.MAX_SEGMENTS`).


### `fn cacheLarge(`s, pointer`)`

Retain a just-freed large object in the size-bucketed cache, or release it
to the page backend when the cache is full or the segment is too large to
bucket. The cache is invisible to the alloc/free counters; the
object already left `large_count` in `smpFree`.


### `fn allocLarge(`size, alignment`)`

Map a large object (reusing a cached segment where possible) and tag it. The
tag lives in the page backend's metadata page, which `PageAllocator` does
not otherwise use. A cached segment is page-aligned, so only a request no
stricter than the page size can reuse one; the `size` guard mirrors
`PageAllocator`'s own overflow guard so a huge request reports OutOfMemory
instead of trapping in the round-up.


### `fn smpAlloc(`size, alignment`)`

Core allocation. `size == 0` is treated as a one-byte request so a
successful result is always a real, freeable pointer.


### `fn smpFree(`pointer, alignment`)`

Core free. A tag that is neither a class nor `LARGE_TAG` marks a foreign
pointer and is ignored, so it cannot corrupt the free lists.


### `fn smpResize(`pointer, old_size, new_size, alignment`)`

Core in-place resize. Shrink always succeeds; growth succeeds only while it
stays inside the block's capacity (`capacityOf(class)` for a slab slot, the
page payload for a large object).


### `fn smpRealloc(`pointer, old_size, new_size, alignment`)`

Core realloc. Preserves the first `min(old_size, new_size)` bytes: it
returns the same pointer when the block already has
room, and otherwise allocates fresh storage, copies the prefix, and frees
the old block.


### `fn stats(``)`

Snapshot of the global counters. `cached_count`/`cached_bytes` report the
reusable large segments retained by the cache; they are invisible to
`alloc_calls`/`free_calls` and, because the process root is a singleton with
no `deinit`, live until the process exits.


### `fn allocator(``)`

The `Allocator` interface view of the singleton heap.


### `fn initializeDefaultHeap(``)`

Eagerly build the page backend. The singleton's statically-zeroed state is
already valid, so this is only an optimization/ordering guarantee for
`App.startup`; allocation works without it.


