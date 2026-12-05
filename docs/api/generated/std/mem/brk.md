---
title: "std.mem.brk"
description: "Generated API reference for std.mem.brk."
sidebar:
  label: "std.mem.brk"
---

# API Reference: `std.mem.brk`

Source: `mem/brk.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const State = struct`

The per-allocator live state. Keeping it on the allocator (rather than in
module globals as Zig does) lets focused tests build independent instances
over an injected primitive without leaking one test's break into another.


**Fields:**

- `next_addrs`
- `frees`
- `big_frees`
- `prev_brk`

### `const BrkAllocator = struct`

Program-break allocator. Construct with `init()` for the target default or
`withBackend` to supply a primitive (tests do the latter).


**Fields:**

- `backend`
- `state_words`

**Methods:**

- `fn init(...)`

  The target/build default: the Linux break for a single-threaded Linux
  build, otherwise a refusing `error.OutOfMemory` backend.

- `fn withBackend(...)`

  An allocator over an explicitly supplied primitive. The caller owns the
  exclusive-access obligation; tests use this with a mock or with
  `linuxBackend`.

- `fn allocator(...)`

  The `Allocator` interface view of this allocator.

- `fn available(...)`

  Whether this allocator's primitive can serve the target's break: a
  single-threaded 64-bit Linux build (`brk`) or a single-threaded wasm
  build (`memory.grow`). Both are exclusive, matching Zig's
  `single_threaded` gate.


## Functions

### `fn wordBytesSupported(``)`

Word widths this port serves. wasm32-wasi is 4-byte; hosted Linux is 8.


### `fn minClass(``)`

### `fn log2Floor(`value`)`

Floor of the base-2 logarithm of a non-zero integer.


### `fn ceilPowerOfTwo(`value`)`

Smallest power of two greater than or equal to `value`, or `0` when no
`usize` power of two can represent the result (Zig's `ceilPowerOfTwo` error
case).


### `fn actualLength(`size, alignment`)`

Saturating `value + @sizeOf(usize)`, then raised to the alignment, matching
Zig's `@max(len +| @sizeOf(usize), alignment.toByteUnits())`. Ara's
`alignment` is already a byte count.


### `fn bigPagesNeeded(`byte_count`)`

Bigpages needed to hold `byte_count` plus the free-list word, with an
overflow guard that clamps to the maximum representable count.


### `fn alignForward(`value, alignment`)`

Round `value` up to a multiple of `alignment` (a nonzero power of two).


### `fn copyBytes(`destination, source, count`)`

### `fn linuxBackend(`end`)`

The real Linux program-break primitive. On any other target the `comptime
if` prunes the `linux` import and the function reports `0` (no break).


### `fn unavailableBackend(`end`)`

The "no program break here" backend: queries read `0` and every extension
is refused, so the allocator returns `error.OutOfMemory` rather than
pretending to allocate.


### `fn defaultBackend(``)`

The backend `BrkAllocator.init()` uses for the active target and build: the
real Linux break for a single-threaded Linux build (see the module
preamble). On wasm the grow path is a dedicated `@wasmMemoryGrow` branch in
`allocBigPages`, so this placeholder is never called there; on every other
combination it reports "no break" and the allocator refuses.


### `fn emptyWords(``)`

### `fn mutBrk(`self`)`

### `fn stateOf(`self`)`

### `fn allocBigPages(`self, n`)`

Allocate a fresh bigpage from the break, or recycle one from the class free
list. Returns `0` on refusal.


### `fn smallAlloc(`self, class, slot_size`)`

Carve one slot of `slot_size` out of the class's current bigpage (or a
recycled freed slot). Returns `0` when the break refuses a fresh bigpage.


### `fn allocOne(`self, size_in, alignment_in`)`

### `fn freeSized(`self, pointer, size_in, alignment_in`)`

Zig's `free(buf, alignment)`: return the block to its class free list. The
size is required; `rawFreeSized` supplies it.


### `fn resizeInPlace(`self, pointer, old_size, new_size, alignment`)`

Zig's `resize`: the request fits in place exactly when it lands in the same
size class (small) or the same power-of-two bigpage count (large).


### `fn reallocMove(`self, pointer, old_size, new_size, alignment`)`

Realloc: same-slot when `resizeInPlace` succeeds, otherwise a fresh
allocation with the preserved prefix and the old block released.


### `fn singletonSlot(``)`

### `fn allocator(``)`

The process-wide `BrkAllocator` — the Ara analogue of Zig's `brk_allocator`
global. On a target/build with no program break it returns an allocator
whose requests fail with `error.OutOfMemory`.


