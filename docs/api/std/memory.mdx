---
title: Memory & Allocators
description: std.mem — how to get heap memory, which allocator to pick, who frees what, plus slice algorithms, byte buffers, and C bridging.
sidebar:
  label: Memory & Allocators
  icon: cpu
  order: 2
---

`std.mem` is where programs get memory they can size at run time: it defines the `Allocator` interface, the allocators the standard library ships, and the helpers for slices, byte buffers, and C pointers.

## Allocators from zero

### Stack and heap

Every running program has two places to keep values.

- The **stack** holds local variables. A function's locals appear when it is called and disappear when it returns. It is fast and automatic, but the size of everything on it must be known when you write the code.
- The **heap** is a large pool of memory you ask for while the program runs. You can ask for a size you only learn later (a file's length, a user's input), and the memory stays valid after the function that asked for it returns.

The price of the heap is that someone has to give the memory back. Forget, and the program **leaks**: it keeps growing. Give it back too early and keep using it, and you have a **use-after-free**, which corrupts data silently. Give it back twice and you have a **double free**.

### What an allocator is

An *allocator* is the object you ask for heap memory. `alloc(u32, 4)` means "give me room for four `u32` values". It returns either the memory or `error.OutOfMemory`, because the machine can run out. `free(u32, nums)` gives it back.

Many languages hide this behind a global allocator that every library calls. Àrà does not. **A function that allocates takes an allocator as a parameter.** You can read the signature and know the function touches the heap, and you choose where its memory comes from.

That choice is useful:

- Production code passes the normal process heap.
- A request handler passes an **arena** and frees everything the request allocated in one call.
- A test passes a **failing allocator** to prove the out-of-memory path works.
- A cache passes a **counting allocator** to enforce a memory limit.

The code that allocates does not change. Only the allocator you hand it does.

### Who frees what

Three rules cover almost everything.

1. **The caller owns what an allocating function returns.** If a function returns `[]u8` and takes an allocator, you free the slice with that same allocator.
2. **Free with the allocator that allocated.** Mixing allocators is a bug. A block from an arena cannot be freed through the process heap, and the reverse is just as wrong.
3. **Borrowed means "do not free".** A function that takes `[]const u8` and returns a slice into it, or hands back text from the environment, gives you a view. The memory belongs to someone else, and the view is valid only as long as its source is.

Types that own memory (`ArrayList`, `String`, `BytesBuilder`) free it when you call `deinit` or, for drop-managed types, when they go out of scope. Pair every creation with a `defer`, and cleanup happens on every path out of the function, including early `return` and `catch`.

The ownership rules at the language level (moves, drops, borrows) are in [Memory behavior](/docs/guide/memory). The heap-specific tour is [Heap memory](/docs/guide/memory/heap).

## When to reach for it

Reach for an allocator whenever the size of your data is only known at run time, or the data must outlive the function that builds it.

| You have | Use instead of the heap |
| --- | --- |
| A fixed, small number of values | Plain locals and arrays on the stack. No allocator needed. |
| A growing list or map | A collection such as `ArrayList`, which takes an allocator for you. See [Collections](/docs/api/std/collections). |
| Text that must own its bytes | `std.text.string.String`. See [Text](/docs/api/std/text). |
| Many short-lived allocations freed together | `ArenaAllocator` (below), not many separate `free` calls. |
| No operating system at all | `FixedBufferAllocator` over a static array. |

## Import

```ara
const alloc = @import("std.mem.alloc");
```

`std.mem.alloc` re-exports `Allocator`, `AllocError`, `SmpAllocator`, `ArenaAllocator`, `FixedBufferAllocator`, `FailingAllocator`, and `defaultAllocator`. Wrappers and helpers live in their own leaves, for example `@import("std.mem.counting")`, `@import("std.mem.bytes")`, and `@import("std.mem.mem")`.

## A first example

This program asks the default heap for four `u32` values, fills them in, and gives the memory back.

```ara
const alloc = @import("std.mem.alloc");

fn main() u8 {
    const allocator = alloc.defaultAllocator();

    // Ask the heap for room for four u32 values.
    const nums = allocator.alloc(u32, 4) catch return 1;
    // Hand the memory back when this function ends.
    defer allocator.free(u32, nums);

    // The memory is uninitialized: write every element before reading it.
    var i: usize = 0;
    while (i < nums.len) {
        nums[i] = 7;
        i = i + 1;
    }
    if (nums[3] != 7) return 2;
    return 0;
}
```

Read it top to bottom:

- `alloc.defaultAllocator()` returns the process-wide heap as a `*const dyn Allocator`, a pointer to anything that implements the `Allocator` interface. A `main(app: *process.App)` program gets the same heap as `app.allocator`.
- `alloc(u32, 4)` returns an error union, so `catch return 1` handles `error.OutOfMemory`.
- `defer allocator.free(u32, nums)` runs on every exit from `main`, so the memory is returned even if a later line returns early.
- New memory is **not zeroed**. Write before you read.

## The allocator interface

`Allocator` is declared in the C-free `std.mem.alloc_api` and re-exported by `std.mem.alloc`. An implementation provides three primitives: `rawAlloc`, `rawFree`, and `rawRealloc`. Everything you normally call is built on those.

| Method | What it does | Can fail | Who owns the result |
| --- | --- | --- | --- |
| `alloc(T, n)` | `n` uninitialized values of type `T` | `error.OutOfMemory` | You. Free with `free(T, slice)`. |
| `alignedAlloc(T, align, n)` | `alloc` with an explicit alignment | `error.OutOfMemory` | You. Free with `alignedFree`. |
| `free(T, slice)` | Returns a block to its allocator | no | The slice is invalid afterward. |
| `dupe(T, items)` | Copies `items` into new memory | `error.OutOfMemory` | You. |
| `dupeZ(T, items)` | `dupe` plus a zero terminator, as a `[:0]T` | `error.OutOfMemory` | You. |
| `allocSentinel(T, n)` | `n` elements plus a zero terminator | `error.OutOfMemory` | You. |
| `allocBytes(n)` | Non-generic `alloc(u8, n)`, usable through `dyn` | `error.OutOfMemory` | You. |
| `remap(T, slice, n)` | Resize, moving the block if needed; contents kept | `null` on failure, old block still valid | You. Use the returned slice, not the old one. |
| `resize(T, slice, n)` | Resize in place only | `null` if it cannot grow in place | You. |
| `allocSite` / `freeSite` | `alloc`/`free` that record the caller's address for `SafeAllocator` reports | as `alloc` | As `alloc`. |

Three details matter in practice:

- Through a `*const dyn Allocator`, always spell the element type: `a.dupe(u8, source)`.
- A request for zero elements still asks the backend for one byte, so the returned empty slice points at a real block and `free` of it is accepted.
- The element-count multiply is checked. A `count` whose byte size does not fit in a `usize` returns `error.OutOfMemory` instead of trapping.

Allocation follows signatures, not names. `std.mem.mem` never allocates. Other leaves allocate only when a function takes an allocator or is a constructor that does.

## The allocators std provides

| Allocator | Reach for it when | How memory comes back |
| --- | --- | --- |
| `SmpAllocator` (`defaultAllocator()`) | You want the normal heap. The default. | Each block, individually |
| `ArenaAllocator` | Many allocations share one lifetime (a request, a parse, a frame). | All at once, on `deinit` or `reset` |
| `FixedBufferAllocator` | You have a fixed block of bytes and no heap. | Nothing individually; `reset` reuses the buffer |
| `BufferFirstAllocator` | Most requests are small; avoid the heap for those. | As the parent |
| `CountingAllocator` | You need to measure memory or enforce a limit. | As the parent |
| `SafeAllocator` | You are hunting a memory bug in a hosted test or debug build. | As the parent, with checks |
| `FailingAllocator` | A test must prove the out-of-memory path. | Nothing: every request fails |
| `PageAllocator` | You need whole pages from the OS. It also backs the larger heaps. | Each block |
| `SlabAllocator` / `SlabAllocatorShared` | You want a size-class heap you own, not the process one. | Each block |
| `MemoryPool(Item)` | You create and destroy many same-sized objects. | Each item returns to a free list |
| `CAllocator` | You must interoperate with C `malloc`/`free`. | Each block |
| `BrkAllocator` / `WasmAllocator` | A single-threaded Linux or WebAssembly target with no other heap. | Each block |

The process-wide heap is `SmpAllocator`: a thread-safe, size-class allocator with its state shared by the whole program. Arenas, fixed buffers, pools, and the default `SafeAllocator` are single-threaded; give each thread its own, or use `SafeAllocatorShared`. `CountingAllocator` is atomic, so it is as thread-safe as its parent. `std.mem.heap` names the singletons as functions (`pageAllocator()`, `smpAllocator()`, `defaultAllocator()`, `brkAllocator()`, `wasmAllocator()`), and `smpAllocator()` is the same heap as `alloc.defaultAllocator()` and `app.allocator`.

### Arena: free everything at once

An arena hands out memory from blocks it gets from a parent allocator. Freeing an individual item does nothing. `deinit` returns every block at once, and `reset` keeps or releases the capacity so the arena can be reused.

```ara
const alloc = @import("std.mem.alloc");

fn main() u8 {
    const parent = alloc.defaultAllocator();
    var arena = alloc.ArenaAllocator.init(parent) catch return 1;
    // One call releases everything the arena handed out.
    defer arena.deinit();
    const a = arena.allocator();

    const name = a.dupe(u8, "ada") catch return 2;
    const scores = a.alloc(u32, 3) catch return 3;
    scores[0] = 90;
    scores[1] = 85;
    scores[2] = 77;

    // No per-item free: the arena keeps every block until deinit or reset.
    if (name.len != 3 or scores[1] != 85) return 4;
    return 0;
}
```

`ArenaAllocator.init(parent, min_capacity)` takes an optional preallocation size. `reset(mode)` takes `.free_all`, `.retain_capacity`, or `.retain_with_limit` (which carries a byte limit), and returns `false` if a retained allocation failed (the arena still works). The older helpers `arenaNew`, `arenaAlloc`, `arenaReset`, and `arenaDeinit` remain in `std.mem.alloc`.

### Fixed buffer: no heap at all

A `FixedBufferAllocator` hands out pieces of a byte array you give it. When the array is full, allocation fails with `error.OutOfMemory`. It never asks anyone for more.

```ara
const alloc = @import("std.mem.alloc");

fn main() u8 {
    // Backing storage on the stack: no heap involved at all.
    var backing: [128]u8 = [0];
    var fixed = alloc.fixedBufferInit(backing[0..]);
    const allocator = fixed.allocator();

    const first = allocator.allocBytes(100) catch return 1;
    if (first.len != 100) return 2;

    // Only 28 bytes are left, so this must fail rather than grow.
    _ = allocator.allocBytes(100) catch return 0;
    return 3;
}
```

Only freeing the most recent allocation reclaims space; `reset` invalidates every block at once.

### Counting memory and enforcing a limit

`CountingAllocator` wraps any allocator, keeps count, and can refuse to go past a limit. A cache or database needs to answer "how much memory am I using?" and "should I refuse this write or evict something?".

```text
   your data structures ──► CountingAllocator ──► parent allocator
                              bytesInUse / peak / limit
```

| Method | Meaning |
| --- | --- |
| `CountingAllocator.init(parent, limit)` | Wrap `parent`. `limit` is the most bytes allowed in use (`0` means no limit). |
| `bytesInUse()` / `peakBytes()` | Live bytes now / the highest ever. |
| `liveBlocks()`, `totalAllocations()`, `refusedCount()` | Block and request counters. |
| `setLimit(n)`, `limitBytes()`, `overLimit()` | Change or read the limit. Lowering it below current use frees nothing. Only growth is refused. |

With a limit set, an allocation that would pass it fails with `error.OutOfMemory` and changes nothing, so code that already handles out-of-memory handles "over the limit" for free. `bytesInUse` counts the sizes you asked for. Each block also carries a hidden 16-byte header (the interface passes only a pointer to `free`, so the size must be stored), which `overheadPerBlock()` reports.

```ara
const alloc = @import("std.mem.alloc");
const counting = @import("std.mem.counting");

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    var counted = counting.CountingAllocator.init(&gpa, 1000);
    const allocator: *const dyn alloc.Allocator = &counted;

    const a = allocator.alloc(u8, 600) catch return 1;
    if (counted.bytesInUse() != 600) return 2;

    // 600 + 600 would pass the 1000-byte limit.
    _ = allocator.alloc(u8, 600) catch {
        allocator.free(u8, a);
        if (counted.bytesInUse() != 0) return 3;
        return 0;
    };
    return 4;
}
```

### Checking for memory bugs: `SafeAllocator`

`std.mem.safe.SafeAllocator` (hosted targets only) wraps a backing allocator and checks every call. It reports frees of unknown addresses (as double frees when `retain_metadata` or `never_unmap` keeps the record attributable), length and alignment mismatches on the sized free path, and damage to header and footer canaries from over- or underflows. Freed memory is poisoned by default, `poison_alloc` fills new allocations, and optional guard pages make writes past the end fault immediately. `deinit` reports leaks and returns the count.

Reports print allocation sites, owning-thread ids, and stack frames. Violations exit by default; with `abort_on_violation = false` they are recorded for `stats()` and `lastViolation()`, so tests can inspect them. The default `SafeAllocator` is single-threaded. `SafeAllocatorShared` serializes every check with a spinlock, so quiesce other threads before `deinit`. The full option matrix is documented in `std/src/mem/safe.ara`.

## Key types and functions

The complete leaf inventory:

| Leaf | Public role | Can fail | Allocates |
| --- | --- | --- | --- |
| `std.mem.alloc_api` | C-free `AllocError` and `Allocator` interface; the canonical contract | n/a | n/a |
| `std.mem.alloc` | Aggregate: `Allocator`, `SmpAllocator`, arena, fixed-buffer, pool, `FailingAllocator` | n/a | n/a |
| `std.mem.page` | `PageAllocator`, the page backend contract | `OutOfMemory` | Whole pages from the OS |
| `std.mem.slab` | `SlabAllocator`, `SlabAllocatorShared` | `OutOfMemory` | Slabs from the page layer |
| `std.mem.smp` | The process-wide size-class heap, `stats()`, `SmpAllocator` | `OutOfMemory` | Yes: it is the heap |
| `std.mem.buffer_first` | `BufferFirstAllocator`: inline buffer, then a parent | `OutOfMemory` | Falls back to the parent |
| `std.mem.counting` | `CountingAllocator` | `OutOfMemory` | Through its parent |
| `std.mem.safe` | `SafeAllocator`, `SafeAllocatorShared` (hosted only) | `OutOfMemory` | Through its parent |
| `std.mem.pool` | `MemoryPool(Item)`: growable or fixed object pool | `OutOfMemory` | One parent block per item |
| `std.mem.c_allocator` | Hosted libc `CAllocator`; not the process-root allocator | `OutOfMemory` | libc `malloc` |
| `std.mem.arena` | `ArenaAllocator`, `State`, `ResetMode` | `OutOfMemory` | Blocks from a parent |
| `std.mem.brk` | `BrkAllocator`; `WasmAllocator` alias | `OutOfMemory` | Program break or wasm memory |
| `std.mem.heap` | Named accessors: page, SMP, default, brk, wasm | no | no |
| `std.mem.mem` | Pure slice algorithms and split/token iterators | `null` for "not found" | **Never**, except `replaceOwned` |
| `std.mem.bytes` | `BytesBuilder`, `OwnedBytes` | `OutOfMemory` | Yes; the caller owns `toOwnedSlice()` |
| `std.mem.cstr` | Slice to C pointer/string helpers, no copying | no | no |
| `std.mem.endian` | Integer and float endian I/O, `Cursor` | `null` when the buffer is too short | no |
| `std.mem.c` | `CError`, `errno`, return-code and status checks | n/a | no |

### Byte buffers

`BytesBuilder` appends bytes, integers, floats, and booleans, then either lends a view (`asSlice`, valid until the next append or `deinit`) or transfers an owned slice (`toOwnedSlice`). `OwnedBytes` is the same builder with a `drop fn`, so it cleans up when it leaves scope.

```ara
const alloc = @import("std.mem.alloc");
const bytes = @import("std.mem.bytes");
const mem = @import("std.mem.mem");

fn main() u8 {
    const allocator = alloc.defaultAllocator();
    var builder = bytes.BytesBuilder.new(allocator);
    defer builder.deinit();
    builder.appendBytes("HTTP/1.1 ") catch return 1;
    builder.appendU64(200) catch return 2;

    // Take ownership of the bytes: the caller now frees them.
    const owned = builder.toOwnedSlice() catch return 3;
    defer allocator.free(u8, owned);
    if (!mem.eql(u8, owned, "HTTP/1.1 200")) return 4;
    return 0;
}
```

### Slices and C bridging

`std.mem.mem` covers ordering (`order`, `lessThan`), equality (`eql`), searching (`find`, `findScalar`, `findAny`), trimming, prefix and suffix cuts, replacement, min and max, alignment, and the split and tokenize iterator families. `std.mem.cstr` turns slices into the raw pointer types C expects without copying, and `std.mem.c` maps `errno` to `CError`. For byte-string work at a higher level, see [Text](/docs/api/std/text).

## Common patterns

### Pass the allocator in, return an owned result

A function that builds something takes the allocator as its first parameter and documents that the caller frees the result.

```ara
const alloc = @import("std.mem.alloc");

/// Returns a new buffer holding `left` then `right`. The caller owns it and
/// frees it with the same allocator.
fn concat(allocator: *const dyn alloc.Allocator, left: []const u8, right: []const u8) alloc.AllocError![]u8 {
    const out = try allocator.alloc(u8, left.len + right.len);
    var i: usize = 0;
    while (i < left.len) {
        out[i] = left[i];
        i = i + 1;
    }
    var j: usize = 0;
    while (j < right.len) {
        out[left.len + j] = right[j];
        j = j + 1;
    }
    return out;
}

fn main() u8 {
    const allocator = alloc.defaultAllocator();
    const joined = concat(allocator, "foo", "bar") catch return 1;
    defer allocator.free(u8, joined);
    if (joined.len != 6) return 2;
    if (joined[3] != 98) return 3; // 'b'
    return 0;
}
```

### Let a collection manage its own memory

A collection holds the allocator you give it and frees through it in `deinit`.

```ara
const alloc = @import("std.mem.alloc");
const array_list = @import("std.collections.array_list");

fn main() u8 {
    var list = array_list.ArrayList(u32).new(alloc.defaultAllocator());
    defer list.deinit();
    list.append(7) catch return 1;
    list.append(9) catch return 2;
    if (list.len() != 2) return 3;
    return 0;
}
```

### Prove the out-of-memory path in a test

Production code that handles `error.OutOfMemory` is rarely exercised. Hand it a `FailingAllocator` and assert that the path ran.

```ara
const alloc = @import("std.mem.alloc");

/// Production code: copies `text` onto the heap, or reports that it could not.
fn copyName(allocator: *const dyn alloc.Allocator, text: []const u8) alloc.AllocError![]u8 {
    return allocator.dupe(u8, text);
}

fn main() u8 {
    // A test double whose every allocation fails.
    var failing = alloc.FailingAllocator.init();
    const allocator = failing.allocator();

    _ = copyName(allocator, "ada") catch {
        if (failing.alloc_attempts != 1) return 1;
        return 0;
    };
    return 2;
}
```

### Use one arena per unit of work

Create an arena at the start of a request or parse, pass `arena.allocator()` to everything, and `defer arena.deinit()`. Nothing inside needs its own `free`. Call `reset(.free_all)` between iterations of a loop that processes many items.

## Pitfalls

- **Freeing with the wrong allocator.** Memory from an arena, a fixed buffer, or a counting wrapper must go back through that same object.
- **Using a slice after `free`, `remap`, or `deinit`.** After `remap` the old slice may be dangling. Use the returned one. An arena or collection `deinit` invalidates every view into it.
- **Reading new memory.** `alloc` does not zero. Initialize before reading.
- **An allocator that dies before its allocations.** The allocator you pass in is borrowed. A `String` or collection holding a pointer to an arena that has already been `deinit`ed has a dangling allocator.
- **Borrowed accessors outliving their source.** Views such as `asSlice` stay valid only while the source storage and the captured allocator do.
- **Expecting an arena `free` to release memory.** It is a no-op. Memory comes back at `deinit` or `reset`.
- **Sharing a single-threaded allocator across threads.** Arenas, fixed buffers, pools, and `SafeAllocator` are not thread-safe. Use `SmpAllocator`, or give each thread its own.
- **A growing `realloc` in a loop on an arena or fixed buffer.** They cannot grow in place, so each growth abandons the old region until `reset`.

## Status

<Status id="std.core" />

The standard library is preview: names and behavior can still change before 1.0. `SafeAllocator` and `CAllocator` need a hosted target. `BrkAllocator` works only on a single-threaded Linux build.

## Full API

Every declaration, with signatures, is in the generated reference: [`std.mem`](/docs/api/generated/std/mem). Leaf pages include [`alloc`](/docs/api/generated/std/mem/alloc), [`arena`](/docs/api/generated/std/mem/arena), [`counting`](/docs/api/generated/std/mem/counting), [`bytes`](/docs/api/generated/std/mem/bytes), and [`safe`](/docs/api/generated/std/mem/safe).
