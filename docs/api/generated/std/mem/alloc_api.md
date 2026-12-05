---
title: "std.mem.alloc_api"
description: "Generated API reference for std.mem.alloc_api."
sidebar:
  label: "std.mem.alloc_api"
---

# API Reference: `std.mem.alloc_api`

Source: `mem/alloc_api.ara`

Reference generated from typed HIR by `araba doc`.

---

## Interfaces

### `const Allocator = interface`

**Methods:**

- `fn rawAlloc(dyn Allocator, *const usize, *const usize) AllocError![*]void`
- `fn rawFree(dyn Allocator, [*]void, *const usize) void`
- `fn rawRealloc(dyn Allocator, [*]void, *const usize, *const usize, *const usize) AllocError![*]void`
- `fn rawFreeSized(dyn Allocator, [*]void, *const usize, *const usize) void`
- `fn rawAllocSite(dyn Allocator, *const usize, *const usize, *const usize) AllocError![*]void`
- `fn rawFreeSizedSite(dyn Allocator, [*]void, *const usize, *const usize, *const usize) void`
- `fn allocBytes(dyn Allocator, *const usize) AllocError![]u8`
- `fn rawResize(dyn Allocator, [*]void, *const usize, *const usize, *const usize) bool`

## Functions

### `fn mulSize(count: usize, size: usize) ?usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Checked element-count multiply for the generic helpers: `count * size`
or `null` when the product is not representable in a `usize`.

Ara's default arithmetic is checked, so an unchecked `count * @sizeOf(T)`
on a hostile/huge `new_len` traps before any allocator sees it. Dividing
first keeps the multiply itself in range, so `remap`/`resize`/`alignedAlloc`
can report failure (`null`/`error.OutOfMemory`) the way Zig's
`math.mul(usize, ...) catch` does. `count == 0` is the exact zero
case and stays valid even for a zero `size` (never occurs: `@sizeOf` is at
least 1).


## Error Sets

### `const AllocError = error`

- `OutOfMemory`

