---
title: "std.mem.page"
description: "Generated API reference for std.mem.page."
sidebar:
  label: "std.mem.page"
---

# API Reference: `std.mem.page`

Source: `mem/page.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

OS page allocation: `PageAllocator`.

`PageAllocator` is the bottom of the Ara-native allocator tower.
It serves whole pages straight from the operating system and implements the
`std.mem.Allocator` interface, so it can be used directly or as the backing
store for the size-class heap in `std.mem.slab`.

## OS page interface

Everything OS-specific sits behind `PageBackend`, a value that carries the
page size plus four operations:

| operation  | POSIX (`mem.page_posix`)            | Windows (`mem.page_win32`)          | Freestanding (`mem.page_static`) |
| ---------- | ----------------------------------- | ----------------------------------- | -------------------------------- |
| `reserve`  | anonymous private `mmap`            | `VirtualAlloc(MEM_COMMIT\|MEM_RESERVE)` | bump from a static pool      |
| `commit`   | `mprotect(PROT_READ\|PROT_WRITE)`   | `VirtualAlloc(MEM_COMMIT)`          | always succeeds                  |
| `decommit` | `mprotect(PROT_NONE)`               | `VirtualFree(MEM_DECOMMIT)`         | always succeeds                  |
| `release`  | `munmap`                            | `VirtualFree(MEM_RELEASE)`          | no-op                            |

`PageAllocator.init()` wires the backend that `@import("builtin")` selects
at compile time: POSIX hosts use the typed `packages/posix` wrappers,
Windows hosts use the `VirtualAlloc` path, and a `--freestanding` build
uses the static bump pool — never a C allocator. `withBackend` constructs a
page allocator over any backend value, which is how the static pool is
exercised on a hosted machine.

## Allocation layout and metadata

`Allocator.rawFree` receives only the pointer and the alignment, so the
allocator must recover an allocation's length from the pointer alone. Every
allocation reserves `effective_alignment + roundUp(size, page_size)` bytes
and keeps four words in the page immediately before the returned payload:

```text
base                                  aligned - page_size       aligned
+---------------------+---------------+-------------------------+
|  alignment slack    |  header page  |  payload                |
+---------------------+---------------+-------------------------+
^ mapped, page-aligned  ^ mapping      ^ returned pointer
base, total,
payload, magic
```

`base` is the mapping `reserve` returned, `aligned` is the page-aligned
payload address that also satisfies the requested alignment, and the header
page records the mapping base (so `release` can unmap the whole range even
when alignment slack places the header past the base), the total mapping
length, the usable payload length, and a magic word that rejects a pointer
this allocator did not produce.

The cost is one metadata page per allocation. For a page allocator whose
main caller is the size-class heap's large-object path (objects above
8 KiB) that is a few percent, but it is the price of an `Allocator` free
path that carries no size. A side table of live ranges would remove it and
add locking; that is deliberately out of scope here.

## Resize contract

`rawResize` shrinks in place by `decommit`ting whole trailing pages and
recording the smaller payload; growth reports `false` so `Allocator.remap`
relocates. `rawRealloc` first tries the in-place shrink and otherwise
allocates fresh storage, copies the preserved prefix, and releases the old
block, exactly as the realloc contract requires.

## Relationship to Zig's `std.heap.PageAllocator`

`zig/lib/std/heap/PageAllocator.zig` and `zig/lib/std/mem/Allocator.zig` are
the reference: the reserve/commit/decommit/release split, page-aligned
payload layout, alignment rounding, and free-by-pointer design all follow
them. Deliberate divergences, each with its reason:

- **Growth.** Zig's POSIX backend grows in place with `mremap` (where the
target has it); the page backend contract here is a shrink-only
`rawResize`, so growth reports `false` and `rawRealloc` relocates via
allocate/copy/release — the same fallback Zig's `reallocAdvanced` uses
after a refused `rawRemap`.
- **`size == 0`.** Zig's `Allocator.allocBytesAligned` returns an aligned
non-dereferenceable sentinel pointer for a zero-byte request and never
calls the backend. Ara's `Allocator.alignedAlloc` calls `rawAlloc(0, ...)`,
so a zero-byte request here allocates a real one-byte block. Callers get
a freeable pointer either way.
- **Hints and slack.** Zig keeps an atomic `addr_hint` and unmaps the
alignment slack it over-reserved. This implementation keeps the whole
mapping and takes no hint; the slack is nonzero only for alignments above
the page size (the common case reserves exactly one metadata page), so the
address-space cost is bounded and free stays a single `release`.
- **Overflow.** Zig guards `n >= maxInt(usize) - page_size`; the same guard
here returns `error.OutOfMemory` rather than trapping in checked
arithmetic (Ara's default mode). `PageAllocator` also pays one metadata
page per mapping, where Zig's `free` receives the length and needs none.
- **Freestanding.** Zig requires `std.options.page_size_min/max` and ships no
default pool for a freestanding target; `--freestanding` here selects the
static bump pool in `mem.page_static`. Zig's
`BrkAllocator` covers single-threaded Linux via `sbrk`, which no
freestanding Ara target exposes.

`PAGE_SIZE_MIN`/`PAGE_SIZE_MAX` name the supported page-size range
(`std.heap.page_size_min`/`page_size_max` in the reference); a backend that
reports outside it or a non-power-of-two value is a backend bug, which the
focused tests check on the host.

## Complete example

```ara
const page = @import("std.mem.page");
const alloc = @import("std.mem.alloc");

fn main() u8 {
var pages = page.PageAllocator.init();
const a: *const dyn alloc.Allocator = pages.allocator();
const buffer = a.allocBytes(pages.pageSize() * 2) catch return 1;
defer a.free(u8, buffer);
buffer[0] = 7;
if (buffer[0] != 7) return 2;
return 42;
}
```

---

## Structs

### `const PageBackend = struct`

The documented OS page interface. A backend is a plain value so it can be
copied, stored in the allocator, and swapped in tests.


**Fields:**

- `page_size`
- `reserve`
- `release`
- `commit`
- `decommit`

### `const PageAllocator = struct`

Whole-page allocator over the OS page interface.

Single-threaded by itself: the kernel serializes mappings, but the
allocator holds no shared mutable state and each call is independent, so a
second thread calling `rawAlloc`/`rawFree` on the same value is safe as
long as the `PageAllocator` value itself is not being mutated (it has no
mutable fields). The size-class heap adds its own lock on top.


**Fields:**

- `backend`

**Methods:**

- `fn init(...)`

  The target's default backend (POSIX `mmap`, Windows `VirtualAlloc`, or
  the freestanding static pool).

- `fn withBackend(...)`

  A page allocator over an explicitly supplied backend. Tests use this
  with `std.mem.page_static` to exercise the fallback on a hosted host.

- `fn pageSize(...)`

  The page size this allocator rounds to.

- `fn usableSize(...)`

  Usable payload bytes of a live allocation (rounded to the page size),
  or `0` when `pointer` was not produced by this allocator. Exposed so
  the size-class heap and tests can ask how much room a block really has.

- `fn allocator(...)`

  The `Allocator` interface view of this page allocator.


### `const HugeRegion = struct`

A reserved region that may be backed by huge pages.

`ptr`/`length` describe the mapping to hand to `releaseHuge` (length is
the mapped, rounded-up length). `huge` is true only when the kernel
granted huge backing (`MAP_HUGETLB` on Linux); the transparent-huge-page
advice on the fallback path is a hint, not a grant, and reports false.


**Fields:**

- `ptr`
- `length`
- `huge`

## Functions

### `fn defaultBackend(``)`

Build the backend for the compilation target.

Only the selected branch is analyzed: a freestanding build never resolves
`mem.page_posix`/`mem.page_win32` (and so never needs `sys/mman.h` or
`windows.h`), and a POSIX build never resolves the Windows one. This is
private and reached only through `init`, which is what keeps the OS-arm
imports lazy for a freestanding build: a `pub` function is
analyzed even when unused, which would materialize both arms.


### `fn alignForward(`value, alignment`)`

Round `value` up to a multiple of `alignment` (a nonzero power of two).


### `fn nextPowerOfTwo(`value`)`

Smallest power of two greater than or equal to `value`. Uses `@clz`,
so the selection is a handful of instructions instead of a loop.

Returns `0` when no `usize` power of two can represent the result (only for
values above 2^63); callers treat that as "cannot map".


### `fn writeWord(`base, index, value`)`

### `fn readWord(`base, index`)`

### `fn copyBytes(`destination, source, count`)`

### `fn pageAlloc(`page, size, alignment`)`

### `fn pageFree(`page, pointer`)`

### `fn pageResize(`page, pointer, old_size, new_size, alignment`)`

### `fn pageRealloc(`page, pointer, old_size, new_size, alignment`)`

### `fn allocator(``)`

The process-wide `PageAllocator` singleton over the target's default
backend — the Ara analogue of Zig's `std.heap.page_allocator`.

The value lives in a static, word-aligned slot and is filled on first use
because the POSIX/Windows page size is a runtime query and Ara's top-level
`var` initializer must be a compile-time constant (a `PageBackend` carrying
function pointers cannot be one). `PageAllocator` has no mutable state, so
a concurrent first call writes the same value.


### `fn singletonSlot(``)`

### `fn reserveHuge(`length`)`

Reserve `length` bytes, requesting huge-page backing where available.

On Linux this first tries `MAP_HUGETLB` at the 2 MiB huge-page size
(`huge = true` on success); if the system has no huge pages reserved it
falls back to a normal reservation of the page-rounded length plus a
best-effort `MADV_HUGEPAGE` hint (`huge = false` — a hint is not a
grant). Other hosts always take the normal path with `huge = false`.
Returns `null` only when the OS refuses the underlying reservation
(or `length` is 0). Release with `releaseHuge`.


### `fn releaseHuge(`region`)`

Release a region from `reserveHuge` (length must match the region's).


### `fn prefault(`pointer, length`)`

Fault in every base page of `[pointer, pointer + length)` now, one byte
per page, so first-touch costs move off the hot path.

Each touched byte is loaded and stored back through relaxed atomics
(the same value), which the optimizer cannot elide; on huge-page-backed
regions the first touch of each huge page faults the whole huge page,
and the remaining touches are already resident. `pointer` must describe
a live, writable range of `length` bytes.


