---
title: "std.sync.cell"
description: "Generated API reference for std.sync.cell."
sidebar:
  label: "std.sync.cell"
---

# API Reference: `std.sync.cell`

Source: `sync/cell.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Runtime-checked exclusivity containers.

`Cell(T)` is a single-threaded plain-value cell (`!Sync`) with `get`/`set`
replacement. `RefCell(T)` adds dynamic shared/exclusive borrows with affine
guards that release on `drop`. `SyncRefCell(T)` is the mutex-backed thread-safe
variant (`Sync` when `T: Send`); overlapping borrows are serialized by the
lock rather than a borrow flag.

Lifetimes stay static: a live guard is a checked view rooted at
the container, so move/drop/realloc while borrowed is rejected with the
ordinary loan diagnostics (`A3031`/`A3032`/`A3037`). The runtime check covers
*dynamic aliasing only* — overlapping borrows — never use-after-free.

---

## Structs

### `const Cell = struct`

Single-threaded cell for plain (implicitly copyable) values. `!Sync` via
`stdSpecial` — sharing across threads requires `SyncRefCell` / `Mutex(T)`.


**Fields:**

- `value`

**Methods:**

- `fn init(...)`
- `fn get(...)`

  Copy the current value out. Prefer plain/`Copy`-shaped `T`.

- `fn set(...)`
- `fn replace(...)`
- `fn swap(...)`

### `const RefCell = struct`

Single-threaded runtime-checked exclusivity container (`!Sync`).

Borrow flag: `0` free, `>0` shared count, `-1` exclusive.


**Fields:**

- `value`
- `borrows`

**Methods:**

- `fn init(...)`
- `fn releaseShared(...)`
- `fn releaseExclusive(...)`
- `fn borrowShared(...)`

  Shared borrow. Panics (`panic` effect, inferred) if an exclusive
  borrow is live.

- `fn borrowExclusive(...)`

  Exclusive borrow. Panics (`panic` effect, inferred) if any shared
  or exclusive borrow is live.

- `fn tryBorrowShared(...)`
- `fn tryBorrowExclusive(...)`

### `const Ref = struct`

Shared borrow guard for `RefCell(T)`. Affine: drop releases the shared count.
`!Send` / `!Sync` via `stdSpecial` (thread-owning, like `MutexGuard`).


**Fields:**

- `cell`

**Methods:**

- `fn get(...)`
- `fn release(...)`

### `const RefMut = struct`

Exclusive borrow guard for `RefCell(T)`. Affine: drop clears the exclusive flag.


**Fields:**

- `cell`

**Methods:**

- `fn get(...)`
- `fn release(...)`

### `const SyncRefCell = struct`

Mutex/rwlock-backed exclusivity container. `Send`/`Sync` when `T: Send`
(payload plus `RwLock`); guards stay thread-owning (`!Send`/`!Sync`).


**Fields:**

- `lock`
- `value`

**Methods:**

- `fn init(...)`
- `fn borrowShared(...)`

  Shared borrow under the rwlock. Blocks until available.

- `fn borrowExclusive(...)`

  Exclusive borrow under the rwlock. Blocks until available.

- `fn tryBorrowShared(...)`
- `fn tryBorrowExclusive(...)`

### `const SyncRef = struct`

Shared guard for `SyncRefCell(T)` — holds the rwlock in shared mode.


**Fields:**

- `cell`

**Methods:**

- `fn get(...)`
- `fn release(...)`

### `const SyncRefMut = struct`

Exclusive guard for `SyncRefCell(T)` — holds the rwlock in write mode.


**Fields:**

- `cell`

**Methods:**

- `fn get(...)`
- `fn release(...)`

