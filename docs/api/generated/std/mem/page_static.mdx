---
title: "std.mem.page_static"
description: "Generated API reference for std.mem.page_static."
sidebar:
  label: "std.mem.page_static"
---

# API Reference: `std.mem.page_static`

Source: `mem/page_static.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Freestanding / unsupported-target page backend for `std.mem.page`.

This is the fallback arm of the documented `PageBackend` interface for
targets with no OS page allocator: a `--freestanding` build selects it at
compile time, so the page allocator keeps working with **no C allocator and
no syscall**, at the cost of a fixed, non-returnable pool.

## Contract and limits

- The pool is a single static array of `POOL_BYTES` (1 MiB) in `.bss`. It is
bumped only; `release` never returns bytes to it, so a long-running
freestanding program that repeatedly allocates and frees whole pages
eventually exhausts the pool and receives `error.OutOfMemory`. Programs
that choose this backend are expected to size `POOL_BYTES` or to free
rarely.
- `commit`/`decommit` always succeed: there is no protection mechanism, so
a decommitted range stays readable. `PageAllocator.rawResize`'s shrink
path therefore releases the bookkeeping range but not physical memory.
- The pool base is aligned to `STATIC_PAGE_SIZE` so the layout rules in
`std.mem.page` hold unchanged.

## Thread safety

The pool cursor is advanced with a compare-exchange loop
(`std.sync.atomic`, compiler builtins only — no C shim, so this backend
stays usable in a `--freestanding` build), so **concurrent `reserve` calls
hand out disjoint ranges**. A refused reservation changes nothing, so a
caller that is told `null` has not consumed pool bytes. `release` is still a
no-op and `resetPool` is still a test hook that discards every live
allocation at once, so neither is safe to call while another thread may
still be reserving.

The pool lives in this module, which is compiled only when a freestanding
build (or a test that asks for the static backend) pulls it in, so a hosted
program that uses the POSIX/Windows backend pays nothing for it.

---

## Functions

### `fn alignedBase(``)`

### `fn pageSize(``)`

The static pool's page size (a fixed, documented 4 KiB).


### `fn usedBytes(``)`

Bytes currently handed out. Exposed for tests and diagnostics.


### `fn remainingBytes(``)`

Bytes this backend can still hand out.


### `fn resetPool(``)`

Return the pool to its initial state. A test hook: freeing a bump pool is
impossible, so a test that reuses the static backend must reset it between
cases. Not safe to call concurrently with `reserve`.


### `fn reserve(`length`)`

Bump `length` bytes out of the static pool. Returns `null` when the pool is
exhausted. The returned range is page-aligned when `length` is a multiple of
the page size and every prior reservation was too (which is how
`PageAllocator` calls it).

The exhaustion test is `length > remaining`, **not** `start + length <
start`: `+` is a checked operation, so a `length` that cannot be
represented in `usize` (a size computed from untrusted input, say) trapped
inside the allocator instead of reporting `null`/OutOfMemory to its caller
(OLA-1750). Because `pool_offset` only ever holds a value this function has
already checked against `POOL_BYTES`, both subtractions below are in range.


### `fn commit(`pointer, length`)`

Always succeeds: the static pool has no protection mechanism.


### `fn decommit(`pointer, length`)`

Always succeeds, and (documented limitation) does not drop the range.


### `fn release(`pointer, length`)`

A no-op: a bump pool cannot reclaim. The range becomes reusable only after
`resetPool`, which discards every live allocation at once.


