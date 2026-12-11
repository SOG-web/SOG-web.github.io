---
title: Sync & Atomics
description: std.sync / std.atomic — C11 atomics and OS mutexes after thread-backed tasks.
sidebar:
  label: Sync & Atomics
  icon: lock
  order: 18
---

<div className="flex gap-2 mb-6">
  <Badge variant="success">Implemented</Badge>
  <Badge>Design</Badge>
</div>

:::note[Committed Ara 1.0 syntax]
The synchronization APIs are implemented, and the Ara examples use the
committed final 1.0 imports.
:::

**Tracking:** [OLA-411](https://linear.app/olalekan-raheem/issue/OLA-411) · [OLA-412](https://linear.app/olalekan-raheem/issue/OLA-412) · originally [OLA-114](https://linear.app/olalekan-raheem/issue/OLA-114)

Go analogs: `sync`, `sync/atomic`. Compiler-known `Send`/`Sync` and scoped task
borrows reject unproven cross-task transfer/sharing in checked code; they do not
prove logical-race or deadlock freedom inside `trust`/FFI (RFC 0006). Substrate:
LLVM atomic instructions via `@atomicLoad` / `@atomicStore` / `@cmpxchgStrong` /
`@cmpxchgWeak` / `@fence` / `@atomicRmw` (OLA-512 / OLA-613 / OLA-2513; the former
C11 `sync_atomics.c` shim is gone), plus pthread / Win32 SRWLock for mutexes,
wrapped so public Ara APIs never expose `[*c]`.

---

## Sequencing

| Phase | Prerequisite                                                                  | Deliverable                                                                | Status                                                                                         |
| ----- | ----------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| P0    | —                                                                             | Concurrency RFC + `std.concurrency` executor (`Io`, `Future`, `TaskGroup`) | Done                                                                                           |
| P1    | [OLA-382](https://linear.app/olalekan-raheem/issue/OLA-382) thread spawn/join | Real cross-task progress                                                   | Done                                                                                           |
| P2    | Memory model decision in RFC 0006                                             | `std.atomic` — `Value(T)` typed cell + load/store/CAS/fence                | **Implemented (OLA-411 / OLA-2513)**                                                           |
| P3    | Async-aware blocking policy                                                   | `std.sync` — `Mutex`, `RwLock`, `Once`, `WaitGroup`                        | **Implemented (OLA-412)** — blocking pins the OS thread; suspend-through-`Io` is a later phase |
| P4    | Channel RFC slice                                                             | `Queue` / `select` — **not** mutex substitutes                             | Queue done; language `select { }` is OLA-409                                                   |

---

## `std.atomic`

Typed atomic cells (`Value(T)`, importable via either `@import("std.atomic")` or
`@import("std.sync.atomic")`) plus thin free-function wrappers over LLVM atomics
(no C shim):

- **Typed cell (`Value(T)`)** — wraps a `private raw: T` payload and satisfies
  `Send` + `Sync` without caller `trust`; all operations take `*const Self`
  (interior mutability) so tasks can share `&counter` cleanly under `ThreadedIo`:
  - Supported `T`: integers `u8`…`u64` / `i8`…`i64` / `usize` / `isize` (plus
    16-byte `u128`/`i128` on targets with inline 16-byte CAS: `x86_64`, `aarch64`),
    `bool`, `enum`, `raw *U` / `raw *const U`, `?*anyopaque` (represented
    as a single-word atomic pointer slot, `null` ↔ `0`), and `TaggedPtr(U)`
    (below). Checked pointers
    (`*U`, `*const U`) and unsupported widths are rejected at compile time.
- **Tagged pointer (`TaggedPtr(T)`)** — `{ ptr: raw *T, tag: u64 }` in one
  16-byte word (pointer at offset 0, tag in the high half), usable as
  `Value(TaggedPtr(T))`. `cmpxchgTagged`/`cmpxchgWeakTagged` install a new
  pointer with the observed tag bumped by one, so every successful CAS
  produces a value no stale snapshot can match again (ABA-safe). Only
  available where 16-byte CAS is inline; instantiating it elsewhere is a
  compile-time error. The payload is `raw *T`: a checked pointer must not be
  published across threads, and `?raw *T` would widen the word past 16 bytes
  (the null tagged pointer is the zero raw pointer; read it back with
  `pointer()`).
  - Methods on every `Value(T)`: `init`, `load`, `store`, `swap`, `cmpxchgStrong`,
    `cmpxchgWeak`.
  - Integer-only methods (`Value(T)` where `T` is an integer): `fetchAdd`,
    `fetchSub`, `fetchAnd`, `fetchOr`, `fetchXor`, `fetchMax`, `fetchMin`.
- **Free functions** — `loadTyped`, `storeTyped`, `casTyped`, width-suffixed
  wrappers (`loadU8`…`compareExchangeIsize`), pointer wrappers, `fetchAdd`…`exchange`,
  and `fence`.
- Orderings: `relaxed`, `acquire`, `release`, `acq_rel`, `seq_cst`.

```ara
const atomic = @import("std.atomic");

const counter = atomic.Value(u64).init(0);
counter.store(1, .seq_cst);
var seen = counter.load(.acquire);
while (!counter.cmpxchgWeak(&seen, seen + 1, .acq_rel, .acquire)) {}
_ = counter.fetchAdd(1, .seq_cst);
atomic.fence(.seq_cst);
```

Compiler-known `Send`/`Sync` and scoped task borrows reject unproven
cross-task transfer/sharing in checked code. They do not prove arbitrary
happens-before relationships or logical-race freedom inside `trust`/FFI; TSan
and synchronization review remain required for those paths.

### `@atomicRmw` and lock-free widths

The `@atomicRmw(pointer, .op, value, .ordering)` builtin lowers directly to the
LLVM `atomicrmw` instruction for integer and pointer cells
([OLA-512](https://linear.app/olalekan-raheem/issue/OLA-512)). The backend selects
the instruction-set support for each target so the operation is expanded inline
and needs **no** `libatomic` / `compiler-rt` runtime, hosted or freestanding:

| Target            | Inline RMW width | How it expands                                                     |
| ----------------- | ---------------- | ------------------------------------------------------------------ |
| x86_64            | 16 bytes (`u128`)| `cmpxchg16b` retry loop (`+cx16` is enabled for the target machine) |
| aarch64           | 16 bytes (`u128`)| `ldaxp` / `stlxp` exclusive-pair loop                              |
| 1/2/4/8-byte cells| width ≤ pointer  | single `lock`ed / exclusive instruction on the targets above        |

A later target without 16-byte support would need an explicit runtime
(`libatomic`) and is not silently accepted: the RMW is never dropped.
[OLA-650](https://linear.app/olalekan-raheem/issue/OLA-650) tracks the width
contract and `tests/bootstrap/atomic_rmw_wide.ara` pins the 128-bit and
pointer-width paths.

---

## `std.sync.epoch`

Epoch-based reclamation (`@import("std.sync.epoch")`), the low-overhead
default: `pin()` announces the current epoch in a per-thread slot and
returns an affine `!Send`/`!Sync` guard; `guard.claim(T, raw)` adopts a
raw pointer as a checked view while the pin is live (a `trust fn` claim
inside std; a released guard yields null). `retire(ptr, destroyFn)` queues
the node on the current epoch's retire bag; the global epoch advances
(attempted on every retire, release, and `reclaim()`) only when no slot
announces an older epoch, and each advance destroys the bag retired two
epochs ago — so a node lives until every thread has passed two epochs
since its retirement. The cost is one stalled reader stalling all
reclamation, traded for an O(1) read path with no scans. Slots mirror
hazard's table (256 thread rows × 4 slots through a thread-local row
cache; guards record absolute slot indices, so release is correct after
task migration). Claimed views are plain checked pointers and must not
be used after `release` — the loan checker cannot yet tie them to the
guard (OLA-2799).

## `std.sync.hazard`

Hazard-pointer reclamation (`@import("std.sync.hazard")`), the bounded-memory
counterpart to epochs: `protect(&cell)` (or `protectTagged` for
`Value(TaggedPtr(T))` heads) publishes the loaded pointer in a per-thread
hazard slot, fences, reloads, and returns a `Guard(T)` holding the checked
view (a `trust fn` claim inside std; guards are affine `!Send`/`!Sync` and
release on drop). `retire(ptr, destroyFn)` queues unlinked nodes;
whenever the retired list reaches `RETIRE_THRESHOLD` (and on explicit
`reclaim()`), a scan destroys every entry no slot references — a parked
reader blocks only the node it protects, never unrelated reclamation.
Slots live in one global table (256 thread rows × 4 slots, claimed lazily
through a thread-local row cache; a guard records its absolute slot index,
so release is correct even if the task migrated threads). Retired nodes
must be real allocator blocks; destroy functions run outside the retire
lock and must not call `retire`.

---

## `std.sync`

Library types protecting their own invariants. Hosted backends: pthread mutex/rwlock/cond on POSIX; CRITICAL_SECTION / SRWLock / CONDITION_VARIABLE on Windows.

- **`Mutex`** — `mutexInit` / `mutexLock` / `mutexTryLock` / `mutexUnlock`. No poison flag: a panic while holding the lock deadlocks later lockers (Ara does not unwind across threads).
- **`RwLock`** — shared/exclusive lock and try variants.
- **`Once`** — `callOnce(fn() void)` using an atomic state word plus a mutex.
- **`WaitGroup`** — `add` / `done` / `wait`. Prefer `TaskGroup` for structured work.

### Runtime-checked exclusivity (OLA-966 / RFC 0021)

When static provenance cannot prove a safe dynamic aliasing pattern, use
`std.sync.cell` instead of `trust`:

- **`Cell(T)`** — single-threaded plain-value cell (`get`/`set`); `!Sync`.
- **`RefCell(T)`** — single-threaded shared/exclusive borrows with affine
  `Ref`/`RefMut` guards; `!Sync`. Overlap traps via `runtime.panic` (inferred
  `panic` effect) or returns `BorrowError` via `tryBorrow*`.
- **`SyncRefCell(T: Send)`** — rwlock-backed twin; `Send`/`Sync` when `T: Send`.
  Existing `Mutex(T)` / `RwLock` remain the lock primitives underneath.

Move/drop while a guard is live is rejected statically (`A3031`/`A3032`); see
[Exclusivity](/docs/language-reference/exclusivity).

Blocking while holding a lock pins the executor worker (`ThreadedIo` OS thread). Cancellation (OLA-408) does not unwind a held lock — finish the critical section, then poll `io.check_cancel()`.

```ara
const std = @import("std");

var mu = std.sync.mutexInit();
std.sync.mutexLock(&mu);
// critical section
std.sync.mutexUnlock(&mu);
```

---

## Testing

- Single-threaded `atomic_usage` (load/store/CAS/fence, including pointer cells)
- Two-thread CAS loop under `ThreadedIo` (`atomic_cas_threads`)
- Mutex / RwLock / Once / WaitGroup under `ThreadedIo` (`sync_usage`)

---

## Related

- [RFC 0006: Concurrency & I/O](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0006-concurrency-io.mdx))
- [Open Design Decisions](/docs/design/open-decisions)
- [OLA-408](https://linear.app/olalekan-raheem/issue/OLA-408) — ThreadedIo cooperative cancel
