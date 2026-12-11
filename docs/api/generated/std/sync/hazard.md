---
title: "std.sync.hazard"
description: "Generated API reference for std.sync.hazard."
sidebar:
  label: "std.sync.hazard"
---

# API Reference: `std.sync.hazard`

Source: `sync/hazard.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Hazard-pointer memory reclamation (RFC 0026 §4).

The bounded-memory counterpart to epoch reclamation: a reader publishes
each pointer it is about to dereference in a per-thread hazard slot
(`protect`), dereferences only through the returned guard's checked
view, and clears the slot when the guard dies. A writer that unlinks a
node `retire`s it instead of freeing it; `retire` scans every hazard
slot and destroys only entries no slot references, so one parked reader
blocks reclamation of the single node it protects — unrelated retired
nodes still reclaim (bounded memory under stalled readers, unlike
epochs). The scan runs whenever the retired list reaches
`RETIRE_THRESHOLD` entries, and explicitly via `reclaim`.

Slots live in one global table (type-erased pointer bits):
[`MAX_THREADS`] thread rows of [`MAX_SLOTS_PER_THREAD`] slots each,
claimed lazily per OS thread through a thread-local row cache. A guard
records its absolute slot index, so releasing it is correct even if the
owning task migrated between worker threads while holding it. Guards
are affine and `!Send`/`!Sync`: never send one across a task boundary,
and never hold more than [`MAX_SLOTS_PER_THREAD`] guards at once on one
thread (nested protects on the same thread each take a slot).

The checked view is produced by a `trust fn` claim inside this module,
justified by the publish/recheck protocol in `protect`: after the slot
is published (release store) and a seq-cst fence, the cell is reloaded;
if it still holds the same pointer (and generation, for tagged cells),
no retire scan can have missed the hazard, so the node stays alive for
as long as the slot is published. User code writes no `trust`.

Retired nodes must come from a real allocator
(`std.mem.SmpAllocator`/`PageAllocator`): `destroy` receives the raw
pointer and frees through whatever owner owns it. Destroy functions run
outside the retire lock and must not themselves call `retire`.

---

## Structs

### `const RetiredEntry = struct`

**Fields:**

- `bits`
- `destroy`

### `const Guard = struct`

A live hazard guard: exclusive ownership of one published slot and the
checked view it protects. Guards are affine and thread-affine (see the
module docs); dropping a guard releases its slot.


**Fields:**

- `slot`
- `view`
- `active`

**Methods:**

- `fn get(...)`

  The checked view of the protected node, or null when the guard
  was released or the protected pointer was null.

- `fn isActive(...)`

  Whether this guard still holds its hazard slot.

- `fn release(...)`

  Clear the hazard slot, making the protected node reclaimable.
  Idempotent; the drop function calls it on scope exit.


## Functions

### `fn castDestroy(`bits`)`

Reconstitutes a destroy function pointer from its stored bits. The bits
came from `@intFromPtr` on the exact destroy function at retire time, so
the round-trip is exact; the claim is this module's, at this one site.


### `fn lockRetire(``)`

### `fn unlockRetire(``)`

### `fn claimRowIndex(``)`

### `fn claimSlotIndex(``)`

### `fn claimView(`ptr`)`

Adopts a raw pointer as a checked view. The claim is justified by the
caller (`protect`/`protectTagged`) having published the hazard slot and
rechecked the cell under a seq-cst fence before calling this.


### `fn protect(`cell`)`

Publishes a hazard slot for the pointer currently in `cell` and returns
a guard holding a checked view of it.

The load/publish/reload loop is the hazard-pointer protocol: the slot
is published with a release store, a seq-cst fence orders the publish
before the recheck load, and the loop repeats until the cell still
holds the published pointer — from that point no retire scan can miss
the hazard while the guard is live. A null cell yields a guard whose
`get()` is null (the slot stays reserved but publishes no pointer).


### `fn protectTagged(`cell`)`

Tagged-pointer variant of `protect`: publishes the pointer half of the
tagged head and rechecks pointer *and* generation before claiming, so a
node that was popped and recycled (same address, new generation) can
never be mistaken for the protected one.


### `fn retire(`ptr, destroy`)`

Retires a node for later destruction by `destroy`.

The node must already be unlinked from every structure a reader can
reach. `retire` appends the node to the bounded retired list; when the
list reaches [`RETIRE_THRESHOLD`] entries a scan destroys every entry
no hazard slot references (entries still protected stay queued).
`destroy` runs outside the retire lock and must not call `retire`.


### `fn reclaim(``)`

Scans the retired list and destroys every entry no hazard slot
currently references. Safe to call from any thread at any time;
entries still protected stay queued for a later scan.


