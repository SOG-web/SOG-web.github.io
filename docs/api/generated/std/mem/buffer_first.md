---
title: "std.mem.buffer_first"
description: "Generated API reference for std.mem.buffer_first."
sidebar:
  label: "std.mem.buffer_first"
---

# API Reference: `std.mem.buffer_first`

Source: `mem/buffer_first.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const BufferFirstAllocator = struct`

**Fields:**

- `fallback_allocator`
- `fixed_buffer_allocator`

**Methods:**

- `fn init(...)`

  Build over `buffer`, falling back to `fallback_allocator`.

- `fn allocator(...)`

  The `Allocator` interface view of this allocator.

- `fn reset(...)`

  Rewind the inline buffer; fallback allocations are unaffected.

- `fn ownsPtr(...)`

  Whether `pointer` lives in the inline buffer rather than the parent.


## Functions

### `fn rawPointer(`pointer`)`

### `fn copyPrefix(`destination, source, old_size, new_size`)`

