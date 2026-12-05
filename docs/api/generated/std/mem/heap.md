---
title: "std.mem.heap"
description: "Generated API reference for std.mem.heap."
sidebar:
  label: "std.mem.heap"
---

# API Reference: `std.mem.heap`

Source: `mem/heap.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Functions

### `fn pageAllocator(``)`

The process-wide page allocator (`std.mem.page.PageAllocator` singleton).


### `fn smpAllocator(``)`

The process-wide `SmpAllocator` (the general-purpose root).


### `fn defaultAllocator(``)`

The default general-purpose heap: an alias of `smpAllocator()`, matching
`std.mem.alloc.defaultAllocator()`.


### `fn brkAllocator(``)`

The process-wide program-break allocator (`std.mem.brk.BrkAllocator`), the
analogue of Zig's `std.heap.brk_allocator`.

It is only meaningful for a single-threaded Linux build
(`builtin.single_threaded`): the allocator assumes exclusive ownership of
the program break, and `std.mem.brk.defaultBackend()` returns the real
`brk(2)` primitive only in that configuration. On every other target or
build this returns an allocator whose requests fail with
`error.OutOfMemory` rather than silently handing out memory from another
backend.


### `fn wasmAllocator(``)`

The WebAssembly arm of `brkAllocator()`: Zig aliases
`WasmAllocator = BrkAllocator` because `memory.grow` is the wasm program
break. On a single-threaded wasm build `std.mem.brk.allocBigPages` calls
`@wasmMemoryGrow`; on any other target/build this is the same singleton and
its requests fail with `error.OutOfMemory` rather than faking an allocation.
Under `--target=wasm32-wasi` (preview) the grow arm runs;
elsewhere this is the refusing singleton.


