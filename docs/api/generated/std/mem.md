---
title: "std.mem"
description: "Generated API reference for std.mem."
sidebar:
  label: "std.mem"
---

# API Reference: `std.mem`

Source: `mem/mod.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Memory, buffer, and C-interop primitives.

This is the aggregate entry point for `std.mem`; it re-exports the concrete
modules so callers can reach them either as `std.mem.alloc.SmpAllocator` or by
importing a module directly (`@import("mem.alloc")`).

## Submodules

- `mem.mem` — zero-allocation generic slice/buffer algorithms and the
split/tokenize iterators.
- `mem.alloc` — the `Allocator` interface and its implementations
(`SmpAllocator`, arena, fixed-buffer, pool).
- `mem.bytes` — owned `BytesBuilder`/`OwnedBytes`.
- `mem.cstr` — slice `<->` C string/pointer conversions.
- `mem.endian` — little/big-endian integer load/store plus `Cursor`.
- `mem.c` — lifting C return codes and `errno` into Ara errors.

## Example

A complete program that uses `std.mem.mem` and `std.mem.alloc` through
this aggregate. Exit code `0`.

```ara
const alloc = @import("std.mem.alloc");
const mem = @import("std.mem.mem");

fn main() u8 {
if (mem.trim("  ").len != 0) return 1;
var gpa = alloc.SmpAllocator {};
const slice = gpa.alloc(u8, 4) catch return 2;
defer gpa.free(u8, slice);
return 0;
}
```

---

## Submodules

- [`std.mem.alloc`](/docs/api/generated/std/mem/alloc)
- [`std.mem.alloc_api`](/docs/api/generated/std/mem/alloc_api)
- [`std.mem.arena`](/docs/api/generated/std/mem/arena)
- [`std.mem.brk`](/docs/api/generated/std/mem/brk)
- [`std.mem.buffer_first`](/docs/api/generated/std/mem/buffer_first)
- [`std.mem.bytes`](/docs/api/generated/std/mem/bytes)
- [`std.mem.c`](/docs/api/generated/std/mem/c)
- [`std.mem.c_allocator`](/docs/api/generated/std/mem/c_allocator)
- [`std.mem.counting`](/docs/api/generated/std/mem/counting)
- [`std.mem.cstr`](/docs/api/generated/std/mem/cstr)
- [`std.mem.endian`](/docs/api/generated/std/mem/endian)
- [`std.mem.heap`](/docs/api/generated/std/mem/heap)
- [`std.mem.large_cache`](/docs/api/generated/std/mem/large_cache)
- [`std.mem.mem`](/docs/api/generated/std/mem/mem)
- [`std.mem.page`](/docs/api/generated/std/mem/page)
- [`std.mem.page_posix`](/docs/api/generated/std/mem/page_posix)
- [`std.mem.page_static`](/docs/api/generated/std/mem/page_static)
- [`std.mem.page_win32`](/docs/api/generated/std/mem/page_win32)
- [`std.mem.pool`](/docs/api/generated/std/mem/pool)
- [`std.mem.safe`](/docs/api/generated/std/mem/safe)
- [`std.mem.slab`](/docs/api/generated/std/mem/slab)
- [`std.mem.smp`](/docs/api/generated/std/mem/smp)
- [`std.mem.trace`](/docs/api/generated/std/mem/trace)

