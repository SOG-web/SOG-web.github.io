---
title: "std.mem.counting"
description: "Generated API reference for std.mem.counting."
sidebar:
  label: "std.mem.counting"
---

# API Reference: `std.mem.counting`

Source: `mem/counting.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

An allocator wrapper that knows how many bytes are in use, and can refuse to
go past a limit.

A cache or database has to answer "how much memory am I using?" and, past a
configured ceiling (Redis `maxmemory`), "should I refuse this write or evict
something?". `CountingAllocator` answers both. Wrap any allocator, hand the
wrapper to your data structures instead, and read the counters.

```text
your data structures ──► CountingAllocator ──► parent allocator
bytes_in_use / peak / limit
```

## What is counted

`bytesInUse` is the sum of the sizes your code asked for in blocks that are
still live. It does not include the allocator's own bookkeeping: each block
carries a small hidden header (16 bytes, or the block's alignment if larger)
so the size can be recovered when the block is freed, because the allocator
interface passes only a pointer to `rawFree`. `overheadPerBlock` reports it,
and `liveBlocks * overheadPerBlock` is the total hidden cost.

## Limits

With a non-zero limit, an allocation (or a growing `realloc`) that would push
`bytesInUse` past the limit fails with `error.OutOfMemory` and changes
nothing, exactly like running out of real memory. Code that already handles
`OutOfMemory` therefore handles "over the limit" for free. A limit of `0`
means unlimited (count only).

## Threads

The counters are atomic, so one wrapper may be shared by several threads if
the parent allocator is itself thread-safe (`SmpAllocator` is).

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

---

## Structs

### `const CountingAllocator = struct`

Counts live bytes and enforces an optional limit. See the module docs.


**Fields:**

- `parent`
- `limit`
- `used`
- `peak`
- `blocks`
- `total_allocs`
- `refused`

**Methods:**

- `fn init(...)`

  Wrap `parent`. `limit` is the maximum `bytesInUse`; `0` means no limit.

- `fn bytesInUse(...)`

  Bytes currently allocated through this wrapper (see "What is counted").

- `fn peakBytes(...)`

  The highest `bytesInUse` ever reached.

- `fn liveBlocks(...)`

  Blocks currently allocated.

- `fn totalAllocations(...)`

  Allocations ever made (successful ones only).

- `fn refusedCount(...)`

  Requests refused because they would pass the limit.

- `fn limitBytes(...)`

  The limit in force (`0` = unlimited).

- `fn setLimit(...)`

  Change the limit. Does not free anything: if usage is already above the
  new limit, only further growth is refused, which is how a server notices
  "over maxmemory" and decides to evict. Takes `*const Self` (the counters
  are interior-mutable) so it can be called while allocations made through
  this wrapper are still alive, e.g. a runtime `CONFIG SET maxmemory`.

- `fn overLimit(...)`

  True when a limit is set and current usage is above it.

- `fn overheadPerBlock(...)`

  Hidden bytes added to each block at the default alignment.

- `fn reserve(...)`

  Reserve `delta` more bytes against the limit; false if it would not fit.

- `fn release(...)`

## Functions

### `fn headerSize(`alignment`)`

### `fn readSize(`user`)`

### `fn writeSize(`user, size`)`

### `fn mutSelf(`self`)`

