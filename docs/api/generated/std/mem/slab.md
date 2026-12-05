---
title: "std.mem.slab"
description: "Generated API reference for std.mem.slab."
sidebar:
  label: "std.mem.slab"
---

# API Reference: `std.mem.slab`

Source: `mem/slab.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Explicit (non-singleton) size-class heap over `PageAllocator`.

This is the single-threaded `SlabAllocator` and the mutex-guarded
`SlabAllocatorShared`. The process-wide root is now
`std.mem.smp.SmpAllocator` (the port of Zig's `std.heap.SmpAllocator`);
these types remain as the explicit heap a caller can construct
and `deinit`, and are what the focused allocator fixtures drive.

`SlabAllocator` implements `std.mem.Allocator` on top of
`std.mem.page.PageAllocator`. It is the "size-class/slab heap" design:

- **Table-driven size classes.** `CLASS_CAPACITIES`/`CLASS_SLOT_BYTES` are
the class tables; class selection is `@clz`-based (`classFor`), so it is a
handful of instructions rather than a loop over the table.
- **Per-class free lists.** Each class has a singly linked free list threaded
through the free slots themselves. A `newSlab` carves a 64 KiB slab into
fixed slots and pushes them onto the class list; an allocation pops one.
- **16-byte per-allocation header.** `Allocator.rawFree` receives no size,
so every payload has a header word immediately before it holding the size
class (`0` marks a large object). Always returning 16-byte-aligned
payloads means the header is 16-byte-aligned too, so it can be read with a
normal word load.
- **Aligned allocation.** Alignment is folded into the size class
(`classFor(@max(size, alignment))`), so a class whose capacity is at least
the requested alignment is chosen and its payloads are *capacity-aligned*:
the payload of every slot begins one full `CLASS_CAPACITIES[class]` after
the slot base, and each slab is mapped aligned to its class capacity. A
32-byte 64-byte-aligned request is therefore one slab slot, not a page
mapping. Alignments up to `MAX_SLAB_ALIGNMENT` (`MAX_SMALL_OBJECT`, 8 KiB)
are served from slabs; stricter alignments (up to the page backend's
arbitrary power-of-two support) take the page path.
- **Large-object path.** Objects above `MAX_SMALL_OBJECT` (8 KiB) or whose
alignment exceeds `MAX_SLAB_ALIGNMENT` are mapped as whole pages from
`PageAllocator` and kept on a doubly linked list so `deinit` can release
them.
- **Realloc/resize.** `rawRealloc` keeps the same address when
the request still fits the current class (or page payload) and otherwise
allocates fresh storage, copies `min(old_size, new_size)` bytes, and
releases the old block. `rawResize` succeeds in place for shrink and for
growth within the block's capacity, and reports `false` otherwise so
`Allocator.remap` relocates.
- **`--trace-alloc`.** Every caller-visible `rawAlloc`/`rawFree` emits the
same `araba-trace alloc`/`araba-trace free` lines `SmpAllocator` does, via
the shared `std.mem.trace` helper, so the existing trace tooling keeps working.

## Threading

`SlabAllocator` is single-threaded: it has mutable free lists and calls it
out as `trust`-free only because the compiler does not yet express
`Send`/`Sync`. `SlabAllocatorShared` wraps the same core in a
small `@atomicRmw` spinlock and is the process-wide root the runtime
installs. It is deliberately lock-per-operation, not lock-free.

## Free-list reclamation

A freed slot returns to its class free list; slabs are never returned to the
OS while the heap is alive. `deinit` releases every slab, every live large
object, and every cached large segment at once. That is the standard trade
for a slab heap: steady-state reuse without unmapping churn, explicit
teardown for tests. Slabs are never returned early. A freed large object is
retained in a bounded, size-bucketed segment cache instead of
being unmapped immediately, so a repeated large alloc/free reuses the same
mapping; `deinit` releases the cache, and the cache is invisible to the
`alloc_calls`/`free_calls` counters.

## Relationship to Zig's `std.heap` reference

The size-class/free-list design mirrors `zig/lib/std/heap/SmpAllocator.zig`:
`@clz`-based class selection, per-class free lists threaded through the free
slots, one slab per class, and objects above the largest class mapped
directly. One divergence is forced by Ara's interface, and the alignment
model is Zig's fold carried over with a fixed tag region:

- **No size on free.** Zig's `Allocator.free` passes the allocation's length,
so `SmpAllocator` derives the class from it. Ara's
`rawFree(pointer, alignment)` carries no size,
so every payload carries a 16-byte class tag immediately before it. That
raises the minimum slot from Zig's 8 bytes to 32 and is why the first
`CLASS_CAPACITIES` entry is 16.
- **Alignment.** Zig folds `max(len, alignment)` into the class index, so
`SmpAllocator` serves alignments up to `slab_len`. The same fold is used
here (`classFor(@max(size, alignment))`), with the class's capacity as a
fixed tag region so payloads stay capacity-aligned and the free path can
still recover the class from the tag alone (the `alignForward` step the
tag offset would otherwise need collapses because the offset is exactly
`CLASS_CAPACITIES[class]`). A strict alignment on a small object is one
slab slot, not a page mapping, up to `MAX_SLAB_ALIGNMENT`.

Zig's `BrkAllocator` (`sbrk`) and `memory_pool.zig` have no counterpart here
on purpose: `std.mem.page_static` replaces the former (a freestanding target
has no syscall), and `std.mem.alloc.U64Pool` already covers the fixed-slot
pool.

## Complete example

```ara
const slab = @import("std.mem.slab");
const alloc = @import("std.mem.alloc");

fn main() u8 {
var heap = slab.SlabAllocator.init();
defer heap.deinit();
const a: *const dyn alloc.Allocator = heap.allocator();
const first = a.alloc(u64, 4) catch return 1;
defer a.free(u64, first);
const second = a.alloc(u64, 40 * 1024) catch return 2; // page path
defer a.free(u64, second);
return 42;
}
```

---

## Structs

### `const SlabStats = struct`

Counters a leak check can assert on. `alloc_calls == free_calls` and
`large_count == 0` together mean every caller-visible allocation was
returned (slabs stay mapped by design; `slab_count` reports them, and
`cached_count`/`cached_bytes` report the reusable large segments,
which are invisible to the alloc/free counters and released by `deinit`).


**Fields:**

- `slab_count`
- `large_count`
- `alloc_calls`
- `free_calls`
- `bytes_requested`
- `cached_count`
- `cached_bytes`

### `const SlabAllocator = struct`

Single-threaded size-class heap. See the module doc for the design and
threading contract.


**Fields:**

- `page`
- `heads`
- `slabs`
- `large_head`
- `large_cache`
- `large_cache_bytes`
- `large_cache_count`
- `slab_count`
- `large_count`
- `alloc_calls`
- `free_calls`
- `bytes_requested`

**Methods:**

- `fn init(...)`

  A heap over the target's default page backend.

- `fn withPage(...)`

  A heap over an explicitly supplied page allocator. Tests use this with
  the static page backend.

- `fn allocator(...)`

  The `Allocator` interface view of this heap.

- `fn deinit(...)`

  Release every slab and large object to the page backend.

- `fn stats(...)`

  A consistent snapshot of the counters.

- `fn pageSize(...)`

  Page size this heap's backend rounds to.


### `const SpinLock = struct`

A small test-and-set spinlock built on `@atomicRmw`.

`lock` acquires with an acquire exchange and spins until it observes a free
word; `unlock` releases with a release exchange. The critical sections in
`SlabAllocatorShared` are a few free-list pointer updates, so spinning is
appropriate; a blocking mutex would need `std.sync.Mutex`, which itself
allocates through C `malloc` and would put a C allocator on the heap's own
path.


**Fields:**

- `state`

**Methods:**

- `fn init(...)`
- `fn lock(...)`
- `fn unlock(...)`
- `fn tryLock(...)`

  Attempt to acquire without spinning. Returns whether the lock was taken.


### `const SlabAllocatorShared = struct`

Mutex-guarded shared-root size-class heap.

This is the variant the runtime installs as the ambient allocator
(`runtime.process.App.startup`). Every `Allocator` operation takes the
`SpinLock`, runs the same core as `SlabAllocator`, and releases it; tracing
happens outside the critical section so a slow `stderr` write cannot stall
other threads.

Thread safety here is a documented `trust` claim rather than a checked one:
the compiler does not yet enforce `Send`/`Sync`, so a
program that shares the heap across threads does so on the strength of this
doc and the focused two-thread test.


**Fields:**

- `inner`
- `lock`

**Methods:**

- `fn init(...)`
- `fn withPage(...)`

  A shared heap over an explicitly supplied page allocator (tests).

- `fn allocator(...)`
- `fn deinit(...)`

  Release every slab and large object. Takes the lock, so it must not be
  called from inside another operation on this heap.

- `fn stats(...)`

  Counters, read under the lock.

- `fn pageSize(...)`

## Functions

### `fn mutSlab(`self`)`

### `fn mutSlabShared(`self`)`

### `fn readWord(`address`)`

### `fn writeWord(`address, value`)`

### `fn copyBytes(`destination, source, count`)`

### `fn minSize(`a, b`)`

### `fn traceAlloc(`pointer, size`)`

### `fn traceFree(`pointer`)`

### `fn classFor(`size`)`

Select the smallest class whose payload holds `size`, or `CLASS_COUNT` when
`size` needs the page path. `@clz` makes this O(1).

`CLASS_CAPACITIES[index] == 16 << index`, so the class is
`ceil(log2(size)) - 4` clamped to `[0, CLASS_COUNT]`.


### `fn capacityOf(`class`)`

Payload capacity of `class`.


### `fn slotAddress(`base, class, index`)`

Address of the tag/free-list node for slot `index`: the payload of the slot
starts one `CLASS_CAPACITIES[class]` after the slot base and the 16-byte tag
sits immediately before the payload. Slot bases are `index *
CLASS_SLOT_BYTES[class]` past the slab base (which is mapped aligned to the
class capacity), so every payload is capacity-aligned.


### `fn slotsPerSlab(`class`)`

Number of slots a slab holds for `class`.


### `fn pushFree(`heap, class, slot`)`

### `fn popFree(`heap, class`)`

### `fn newSlab(`heap, class`)`

Map and carve one new slab for `class`. Returns `false` when the page
backend is out of memory.

The slab is mapped aligned to the class capacity so every slot (and so
every payload, which sits one capacity further in) is capacity-aligned; that
is what lets the same class serve every alignment up to its capacity without
a per-request tag offset. The slab-list link lives in the page
backend's metadata page so payload slot 0 can start at the slab base.


### `fn allocSmall(`heap, class`)`

### `fn linkLarge(`heap, address`)`

### `fn unlinkLarge(`heap, address`)`

### `fn addrToRaw(`address`)`

### `fn cacheLarge(`heap, address`)`

Retain a just-freed large object in the size-bucketed cache, or release it
to the page backend when the cache is full or the segment is too large to
bucket. Counters are untouched: the object already left
`large_count` in `unlinkLarge`, and the cache is invisible to
`alloc_calls`/`free_calls`.


### `fn takeCachedLarge(`heap, bucket, need`)`

Pop a cached segment in `bucket` whose recorded payload is at least `need`,
or `0` when the bucket has no fit. Scans the short bucket list (bounded by
`large_cache.MAX_SEGMENTS`).


### `fn allocLarge(`heap, size, alignment`)`

### `fn slabAllocRaw(`heap, size, alignment`)`

Core allocation. `size == 0` is treated as a one-byte request so a
successful result is always a real, freeable pointer.

Alignment is folded into the class index (`classFor(@max(wanted, align_to))`),
so a small object with a strict alignment is served from a slab whose
capacity (and therefore payload alignment) covers it, up to
`MAX_SLAB_ALIGNMENT`; only larger objects or stricter alignments take the
page path.


### `fn slabFreeRaw(`heap, pointer`)`

Core free. A pointer whose tag word is neither a class nor `LARGE_TAG` is
ignored, so a foreign pointer cannot corrupt the free lists.


### `fn slabResizeRaw(`heap, pointer, old_size, new_size, alignment`)`

Core in-place resize. Shrink always succeeds; growth succeeds only while it
stays inside the block's capacity (`capacityOf(class)` for a slab slot, the
page payload for a large object).


### `fn slabReallocRaw(`heap, pointer, old_size, new_size, alignment`)`

Core realloc. Preserves the first `min(old_size, new_size)` bytes: it
returns the same pointer when the block already has
room, and otherwise allocates fresh storage, copies the prefix, and frees
the old block.


### `fn slabDeinit(`heap`)`

Release every slab, every live large object, and every cached large segment
to the page backend. The heap is empty afterwards and can be reused.


### `fn statsOf(`heap`)`

