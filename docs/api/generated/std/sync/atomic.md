---
title: "std.sync.atomic"
description: "Generated API reference for std.sync.atomic."
sidebar:
  label: "std.sync.atomic"
---

# API Reference: `std.sync.atomic`

Source: `sync/atomic.ara`

Reference generated from typed HIR by `araba doc`.

---

C11-style atomic load/store/compare-exchange/fence.

Thin wrappers over the compiler's atomic builtins (`@atomicLoad`,
`@atomicStore`, `@cmpxchgStrong`, `@fence`, `@atomicRmw`) for every
integer width plus pointers. No C shim (`sync_atomics.c` retired). The
`MemoryOrder` argument sets the ordering. Atomic operations provide
synchronization; compiler-known `Send`/`Sync` and scoped task borrows reject
unproven cross-task transfer/sharing, but do not prove logical-race or
deadlock freedom inside `trust`/FFI.
Memory orderings matching C11 `memory_order` (consume is omitted).
Backed by LLVM atomic instructions.

---

## Functions

### `fn loadU8(ptr: *u8, order: MemoryOrder) u8`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads a `u8` from `ptr`.


### `fn storeU8(ptr: *u8, value: u8, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores a `u8` to `ptr`.


### `fn compareExchangeU8(ptr: *u8, expected: *u8, desired: u8, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges a `u8` at `ptr`.


### `fn loadU16(ptr: *u16, order: MemoryOrder) u16`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads a `u16` from `ptr`.


### `fn storeU16(ptr: *u16, value: u16, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores a `u16` to `ptr`.


### `fn compareExchangeU16(ptr: *u16, expected: *u16, desired: u16, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges a `u16` at `ptr`.


### `fn loadU32(ptr: *u32, order: MemoryOrder) u32`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads a `u32` from `ptr`.


### `fn storeU32(ptr: *u32, value: u32, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores a `u32` to `ptr`.


### `fn compareExchangeU32(ptr: *u32, expected: *u32, desired: u32, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges a `u32` at `ptr`.


### `fn loadU64(ptr: *u64, order: MemoryOrder) u64`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads a `u64` from `ptr`.


### `fn storeU64(ptr: *u64, value: u64, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores a `u64` to `ptr`.


### `fn compareExchangeU64(ptr: *u64, expected: *u64, desired: u64, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges a `u64` at `ptr`.


### `fn loadI8(ptr: *i8, order: MemoryOrder) i8`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads an `i8` from `ptr`.


### `fn storeI8(ptr: *i8, value: i8, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores an `i8` to `ptr`.


### `fn compareExchangeI8(ptr: *i8, expected: *i8, desired: i8, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges an `i8` at `ptr`.


### `fn loadI16(ptr: *i16, order: MemoryOrder) i16`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads an `i16` from `ptr`.


### `fn storeI16(ptr: *i16, value: i16, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores an `i16` to `ptr`.


### `fn compareExchangeI16(ptr: *i16, expected: *i16, desired: i16, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges an `i16` at `ptr`.


### `fn loadI32(ptr: *i32, order: MemoryOrder) i32`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads an `i32` from `ptr`.


### `fn storeI32(ptr: *i32, value: i32, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores an `i32` to `ptr`.


### `fn compareExchangeI32(ptr: *i32, expected: *i32, desired: i32, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges an `i32` at `ptr`.


### `fn loadI64(ptr: *i64, order: MemoryOrder) i64`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads an `i64` from `ptr`.


### `fn storeI64(ptr: *i64, value: i64, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores an `i64` to `ptr`.


### `fn compareExchangeI64(ptr: *i64, expected: *i64, desired: i64, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges an `i64` at `ptr`.


### `fn loadUsize(ptr: *usize, order: MemoryOrder) usize`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads a `usize` from `ptr`.


### `fn storeUsize(ptr: *usize, value: usize, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores a `usize` to `ptr`.


### `fn compareExchangeUsize(ptr: *usize, expected: *usize, desired: usize, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges a `usize` at `ptr`.


### `fn loadIsize(ptr: *isize, order: MemoryOrder) isize`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically loads an `isize` from `ptr`.


### `fn storeIsize(ptr: *isize, value: isize, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically stores an `isize` to `ptr`.


### `fn compareExchangeIsize(ptr: *isize, expected: *isize, desired: isize, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Atomically compares and exchanges an `isize` at `ptr`.


### `fn loadPtr(cell: *?*anyopaque, order: MemoryOrder) ?*anyopaque`

**Attributes:** `trust`

**Declared effects:** unannotated

**Inferred effects:** `atomic, unsafe`

Atomic load of a `*anyopaque` cell (pointer-width).


### `fn storePtr(cell: *?*anyopaque, value: ?*anyopaque, order: MemoryOrder) void`

**Attributes:** `trust`

**Declared effects:** unannotated

**Inferred effects:** `atomic, unsafe`

Atomic store to a `?*anyopaque` cell (pointer-width).


### `fn compareExchangePtr(cell: *?*anyopaque, expected: *?*anyopaque, desired: ?*anyopaque, success: MemoryOrder, failure: MemoryOrder) bool`

**Attributes:** `trust`

**Declared effects:** unannotated

**Inferred effects:** `atomic, unsafe`

Atomic strong compare-exchange on a `?*anyopaque` cell (pointer-width).


### `fn loadUsizeRaw(ptr: raw *usize, order: MemoryOrder) usize`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

### `fn storeUsizeRaw(ptr: raw *usize, value: usize, order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

### `fn casUsizeRaw(ptr: raw *usize, expected: raw *usize, desired: usize, success: MemoryOrder, failure: MemoryOrder) bool`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

### `fn fence(order: MemoryOrder) void`

**Declared effects:** unannotated

**Inferred effects:** `atomic`

Emits a hardware/compiler memory fence with `order`.


## Generic Templates

### `const TaggedPtr = struct`

**Generics:** `T`

ABA-safe tagged pointer: a raw pointer plus a generation counter in one
16-byte word, updated atomically with 128-bit CAS.

`TaggedPtr(T)` is the payload of `Value(TaggedPtr(T))`: every successful
CAS through `cmpxchgTagged`/`cmpxchgWeakTagged` installs the new pointer
with `tag + 1`, so a node that was popped, recycled, and pushed again
reads as a different value than a stale snapshot — the ABA problem cannot
corrupt a CAS retry loop. The word starts with the pointer at offset 0
and the tag in the high 8 bytes; the layout is part of the contract.

Available only where 16-byte CAS is inline (x86_64 and aarch64 with
64-bit pointers); instantiating it anywhere else is a compile-time error.
The pointer field is `raw *T` (the zero bit pattern is the null tagged
pointer) because a checked `*T` cannot be published across threads and
an optional `?raw *T` would widen the word past 16 bytes; use
`pointer()` to read it back as `?raw *T`.
Returns the tagged-pointer type for payloads of type `T`.


| Field | Type |
| --- | --- |
| `ptr` | `raw *T` |
| `tag` | `u64` |

#### `fn init(ptr: raw *T) Self`

Creates a tagged pointer with generation 0.


#### `fn empty() Self`

The null tagged pointer (generation 0).


#### `fn pointer(self: Self) raw *T`

The pointer payload, or null for the null tagged pointer.


#### `fn withPtr(self: Self, ptr: raw *T) Self`

This tagged pointer with `ptr` installed and the generation kept.


#### `fn withTag(self: Self, tag: u64) Self`

This tagged pointer with `tag` installed and the pointer kept.


#### `fn bumped(self: Self) Self`

This tagged pointer with the generation bumped by one (wrapping).


### `const Value = struct`

**Generics:** `T`

Typed lock-free atomic cell wrapping a private `raw: T` payload.

`Value(T)` satisfies both `Send` and `Sync` without caller `trust` and uses
interior mutability through `*const Self` so threads can share a reference
under `ThreadedIo`. Supported `T` are 8..64-bit integers (`u128`/`i128` on
targets with inline 16-byte CAS), `bool`, enums, `raw *U` / `raw *const U`,
and `?*anyopaque`. Integer instances also expose `fetchAdd`, `fetchSub`,
`fetchAnd`, `fetchOr`, `fetchXor`, `fetchMax`, and `fetchMin`.


#### `fn init(initial: T) Self`

Creates a new atomic cell initialized to `initial`.


#### `fn load(self: Self, order: MemoryOrder) T`

Atomically loads and returns the current value using `order`.


#### `fn store(self: Self, value: T, order: MemoryOrder) void`

Atomically stores `value` into the cell using `order`.


#### `fn swap(self: Self, value: T, order: MemoryOrder) T`

Atomically replaces the cell value with `value` and returns the previous value.


#### `fn cmpxchgStrong(self: Self, expected: T, desired: T, success_order: MemoryOrder, failure_order: MemoryOrder) bool`

Strong compare-and-exchange over the cell. Returns `true` if exchanged,
or updates `expected` with the observed value and returns `false`.


#### `fn cmpxchgWeak(self: Self, expected: T, desired: T, success_order: MemoryOrder, failure_order: MemoryOrder) bool`

Weak compare-and-exchange over the cell, allowed to fail spuriously in CAS loops.
Returns `true` if exchanged, or updates `expected` with the observed value and returns `false`.


#### `fn fetchAdd(self: Self, value: T, order: MemoryOrder) T`

Atomically adds `value` to an integer cell and returns the previous value.


#### `fn fetchSub(self: Self, value: T, order: MemoryOrder) T`

Atomically subtracts `value` from an integer cell and returns the previous value.


#### `fn fetchAnd(self: Self, value: T, order: MemoryOrder) T`

Atomically computes bitwise AND with `value` on an integer cell and returns the previous value.


#### `fn fetchOr(self: Self, value: T, order: MemoryOrder) T`

Atomically computes bitwise OR with `value` on an integer cell and returns the previous value.


#### `fn fetchXor(self: Self, value: T, order: MemoryOrder) T`

Atomically computes bitwise XOR with `value` on an integer cell and returns the previous value.


#### `fn fetchMax(self: Self, value: T, order: MemoryOrder) T`

Atomically stores the maximum of the cell and `value` (signed or unsigned according to `T`) and returns the previous value.


#### `fn fetchMin(self: Self, value: T, order: MemoryOrder) T`

Atomically stores the minimum of the cell and `value` (signed or unsigned according to `T`) and returns the previous value.


### `fn cmpxchgTagged(cell: Value(TaggedPtr(T)), expected: TaggedPtr(T), desired_ptr: raw *T, success_order: MemoryOrder, failure_order: MemoryOrder) bool`

**Generics:** `T`

Atomically compare-and-exchange a `TaggedPtr` cell to `desired_ptr`.

On success the cell holds `desired_ptr` with the tag bumped by one from
the observed generation, so every successful CAS produces a value that
differs from any snapshot taken before it — ABA-safe by construction.
On failure `expected` is updated to the observed cell value (pointer and
tag), ready for the next retry. Returns `true` if exchanged.


### `fn cmpxchgWeakTagged(cell: Value(TaggedPtr(T)), expected: TaggedPtr(T), desired_ptr: raw *T, success_order: MemoryOrder, failure_order: MemoryOrder) bool`

**Generics:** `T`

Weak variant of `cmpxchgTagged`: may fail spuriously, so retry loops must
re-read `expected` and try again. Prefer it inside CAS retry loops.


### `fn loadTyped(ptr: T, order: MemoryOrder) T`

**Generics:** `T`

Atomically loads and returns the value at `ptr` using `order`.


### `fn storeTyped(ptr: T, value: T, order: MemoryOrder) void`

**Generics:** `T`

Atomically stores `value` to `ptr` using `order`.


### `fn casTyped(ptr: T, expected: T, desired: T, success: MemoryOrder, failure: MemoryOrder) bool`

**Generics:** `T`

Atomically compares `*ptr` against `expected.*` and swaps in `desired` using strong compare-exchange.


### `fn fetchAdd(ptr: T, value: T, order: MemoryOrder) T`

**Generics:** `T`

Atomic fetch-and-add: returns the value held before the addition.

Ordering is selected at the call site with a `MemoryOrder` case. A compact
`comptime order: MemoryOrder` forwarding helper is viable once call sites
that still pass a runtime ordering (e.g. arena list cells) are migrated;
a cross-module comptime-enum instantiation bug blocked that shape for
same-module helpers until a compiler fix landed.


### `fn fetchSub(ptr: T, value: T, order: MemoryOrder) T`

**Generics:** `T`

Atomic fetch-and-subtract: returns the value held before the subtraction.


### `fn fetchAnd(ptr: T, value: T, order: MemoryOrder) T`

**Generics:** `T`

Atomic fetch-and-bitwise-and: returns the value held before the operation.


### `fn fetchOr(ptr: T, value: T, order: MemoryOrder) T`

**Generics:** `T`

Atomic fetch-and-bitwise-or: returns the value held before the operation.


### `fn fetchXor(ptr: T, value: T, order: MemoryOrder) T`

**Generics:** `T`

Atomic fetch-and-bitwise-xor: returns the value held before the operation.


### `fn exchange(ptr: T, value: T, order: MemoryOrder) T`

**Generics:** `T`

Atomic exchange: stores `value`, returns the previous value.


## Enums

### `const MemoryOrder = enum`

- `.relaxed`
- `.acquire`
- `.release`
- `.acq_rel`
- `.seq_cst`

