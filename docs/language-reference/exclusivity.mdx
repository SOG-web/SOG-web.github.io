---
title: Runtime-Checked Exclusivity
description: Runtime-checked exclusivity containers — direction, opt-in status, and the guard/lifetime contract.
sidebar:
  label: Exclusivity
  icon: lock
  order: 3
---

# Runtime-Checked Exclusivity

Ara adds explicit,
type-visible **runtime-checked exclusivity containers**. They localize residual
dynamic aliasing that the static provenance analysis cannot prove,
instead of rejecting the whole program or falling back to a raw `trust` escape.

:::note[Status: shipped, optional]
The containers live in `std.sync.cell`. They are opt-in: a type is either a
runtime-checked container or a plain value, and the check is always visible in
the type and in the operation name. Nothing about the static analysis changes —
a container is how you localize the aliasing the analyzer cannot prove, not a
way to turn the analyzer off.
:::

## Runtime-checked containers

The containers mirror the `Cell`/`RefCell` model:

- **Single-threaded:** `Cell(T)` for plain copyable values with `get`/`set`
  replacement (it is `!Sync`), and `RefCell(T)` for dynamic shared/exclusive
  borrows — `borrowShared`/`borrowExclusive` panic on conflict, the
  `tryBorrowShared`/`tryBorrowExclusive` forms return `BorrowError.AlreadyBorrowed`.
- **Thread-safe:** `SyncRefCell(T)` is the mutex-backed variant, `Sync` when
  `T: Send`; overlapping borrows are serialized by the lock rather than by a
  borrow flag. The existing `std.sync` mutex/`RwLock` wrappers remain the
  general locking surface. `Send`/`Sync` follow the contained `T`.

## Borrow guards

`borrowShared()` / `borrowExclusive()` return an affine **guard** plus a checked
view. Dropping the guard releases the borrow. While a guard is live the
container may not be moved, dropped, or reallocated (enforced statically by
the borrow/provenance analysis); overlapping dynamic borrows are checked at runtime and fail with the
declared `panic` effect or, in an explicit checked variant, an error.

```ara
const cell = @import("std.sync.cell");

const Counter = struct {
    value: cell.RefCell(u64),

    fn bump(self: *Counter) void {
        var guard = self.value.borrowExclusive(); // panics if already borrowed
        defer guard.release();
        guard.get().* += 1;
    }
};
```

## What it does not do

A runtime-checked container is **not** a use-after-free detector. Lifetimes stay
static or require an explicit owner relation; the runtime check covers
dynamic aliasing only. `trust`/raw remains for FFI and genuinely unmodeled
storage.

## Related

- [Effects and capabilities](effects)
- [Safe borrowing and memory behavior](/docs/guide/memory)
