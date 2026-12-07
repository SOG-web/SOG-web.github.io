---
title: "@atomicRmw / @atomicLoad / @atomicStore / @cmpxchgStrong / @cmpxchgWeak / @fence"
description: Raw atomic memory operations with an explicit memory ordering.
sidebar:
  label: "@atomicRmw · @atomicLoad · @atomicStore · @cmpxchgStrong · @cmpxchgWeak · @fence"
---

<RefHeader kind="Builtin · Atomic" status="language.final-syntax" />

An *atomic* operation reads or writes a memory cell so that other threads never see a half-done result. Most programs should use the `std.atomic` / `std.sync.atomic` wrappers, which are built on these builtins.

## Syntax

```ara
@atomicRmw(pointer, .op, value, ordering)                    // -> previous value
@atomicLoad(pointer, ordering)                               // -> value
@atomicStore(pointer, value, ordering)                       // -> void
@cmpxchgStrong(pointer, expected, desired, success, failure) // -> bool
@cmpxchgWeak(pointer, expected, desired, success, failure)   // -> bool
@fence(ordering)                                             // -> void
```

## Rules

<Rules>
  <Rule n="R1">`@atomicRmw` applies `.op` to the cell behind `pointer` and returns the value the cell held before. The operations are `.xchg` (alias `.exchange`), `.add`, `.sub`, `.and`, `.nand`, `.or`, `.xor`, `.max`, `.min`, `.umax`, and `.umin`. Arithmetic and bitwise operations require an integer cell; `bool`, `enum`, pointer, and `?*anyopaque` cells support `.xchg`/`.exchange` only.</Rule>
  <Rule n="R2">The ordering is `.monotonic` (alias `.relaxed`), `.acquire`, `.release`, `.acq_rel`, or `.seq_cst`. A compile-time integer `0` to `4` in that order also works.</Rule>
  <Rule n="R3">A cell is an integer of 8 to 128 bits, `bool`, an `enum`, a pointer type, or `?*anyopaque`. `@atomicLoad` accepts a `*T` or `*const T` pointer to such a cell; `@atomicStore`, `@atomicRmw`, `@cmpxchgStrong`, and `@cmpxchgWeak` require a mutable pointer cell.</Rule>
  <Rule n="R4">`@cmpxchgStrong` compares the cell with `expected`. If equal, it stores `desired` and returns `true`. If not, it writes the observed value into `expected` (a mutable `*T`) and returns `false`. `@cmpxchgWeak` has the same signature and update rule, lowers to LLVM `cmpxchg weak`, and is allowed to fail spuriously when used inside a retry loop.</Rule>
  <Rule n="R5">`@fence(ordering)` is a memory fence for the compiler and the CPU.</Rule>
  <Rule n="R6">These are raw memory primitives. One call makes one access atomic. It does not make a value safe to share between threads. Wrap shared cells in a type that is `Send` and `Sync`.</Rule>
  <Rule n="R7">A width the target cannot do in one instruction becomes a library call (`__atomic_*`). On a freestanding target, stay within its lock-free widths.</Rule>
</Rules>

## Example: read-modify-write

<Program
  file="atomic.ara"
  code={`pub fn main() u8 {
    var cell: u64 = 0;

    const before = @atomicRmw(&cell, .add, 5, .seq_cst); // R1: returns the old value
    if (before != 0) return 1;
    if (cell != 5) return 2;

    const old = @atomicRmw(&cell, .sub, 2, .release);
    if (old != 5) return 3;

    @atomicStore(&cell, 40, .seq_cst);
    const now = @atomicLoad(&cell, .acquire);
    if (now != 40) return 4;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | The first argument is not a pointer to an atomic cell (`8..=128`-bit int, `bool`, `enum`, pointer, or `?*anyopaque`) | Pass `&cell` |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/concurrency">Concurrency</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/language-reference/concurrency-safety">Concurrency safety</RelatedLink>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/memset">@memset / @memcpy / @memmove</RelatedLink>
</Related>
