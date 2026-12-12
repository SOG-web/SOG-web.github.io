---
title: "std.sync.epoch"
description: "Generated API reference for std.sync.epoch."
sidebar:
  label: "std.sync.epoch"
---

# API Reference: `std.sync.epoch`

Source: `sync/epoch.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Epoch-based memory reclamation (RFC 0026 §4).

The low-overhead default for read-mostly lock-free structures: a reader
`pin`s the current epoch, dereferences nodes only through the guard's
checked views (`claim`), and unpins on release. A writer that unlinks a
node `retire`s it instead of freeing it; the node is destroyed only
after the global epoch has advanced twice past its retirement epoch,
which cannot happen while any thread is still pinned in an epoch that
could reach the node. One stalled reader stalls all reclamation (the
trade hazard pointers avoid) in exchange for a single atomic
load/store per pin/unpin and no scan on the read path.

Three rotating retire bags hold retired nodes, one per epoch residue
class. Retiring pushes onto the current epoch's bag; advancing the
epoch (attempted on every `retire`, `release`, and `reclaim`) is
allowed only when no slot announces an older epoch, and each advance
drains the bag retired two epochs ago. Destroy functions run outside
the bag locks and must not themselves call `retire`.

Slots live in one global table ([`MAX_THREADS`] thread rows of
[`MAX_SLOTS_PER_THREAD`] slots, claimed lazily per OS thread through a
thread-local row cache). A guard records its absolute slot index, so
releasing it is correct even if the owning task migrated between
worker threads while holding it. Guards are affine and `!Send`/`!Sync`:
never send one across a task boundary, and never hold more than
[`MAX_SLOTS_PER_THREAD`] guards at once on one thread.

The checked view is produced by a `trust fn` claim inside this module,
justified by the epoch invariant: while the guard's slot announces an
epoch, no node retired at or after that epoch can be destroyed, and
nodes retired earlier were already unreachable to a reader that pinned
before unlinking — so any node a pinned reader can reach stays alive
until it unpins. User code writes no `trust`.

Retired nodes must come from a real allocator
(`std.mem.SmpAllocator`/`PageAllocator`): `destroy` receives the raw
pointer and frees through whatever owner owns it.

---

## Structs

### `const RetiredEntry = struct`

**Fields:**

- `bits`
- `destroy`

### `const Bag = struct`

One epoch residue class's retired list (guarded by its spinlock).


**Fields:**

- `lock`
- `entries`
- `count`

### `const Guard = struct`

A live epoch pin: exclusive ownership of one announced slot. Guards
are affine and thread-affine (see the module docs); dropping a guard
unpins it.


**Fields:**

- `slot`
- `epoch`
- `claimed`
- `active`

**Methods:**

- `fn pinnedEpoch(...)`

  The epoch this guard announced at pin time.

- `fn isActive(...)`

  Whether this guard still holds its pin.

- `fn claim(...)`

  Adopts `ptr` as a checked view, valid only while this guard stays
  pinned. A released guard yields null, and a null raw pointer
  yields null. The claimed pointer is recorded in the guard first
  and the view is derived from that field load, so the view is
  loaned from the guard: `release` (or a second claim) while a
  view is still live is a compile error.

- `fn release(...)`

  Unpins: clears the slot (making this epoch passable) and attempts
  an epoch advance. Idempotent; the drop function calls it on scope
  exit.


## Functions

### `fn castDestroy(`bits`)`

Reconstitutes a destroy function pointer from its stored bits. The bits
came from `@intFromPtr` on the exact destroy function at retire time, so
the round-trip is exact; the claim is this module's, at this one site.


### `fn claimView(`g`)`

Adopts a raw pointer as a checked view. The claim is justified by the
caller (`Guard.claim`) holding a live pin for the current epoch: no
node reachable while pinned can be destroyed until two advances past
the pin's epoch, and this guard's slot still announces an epoch at or
before the node's retirement epoch only while the pin is live.
Adopts the guard's claimed raw pointer as a checked view. Taking
the guard (a checked receiver) rather than the raw pointer itself
is what ties the returned view's provenance to the guard: raw
parameters carry no provenance, so a raw-in/checked-out claim
would always summarize as owned.


### `fn lockBag(`index`)`

### `fn unlockBag(`index`)`

### `fn claimRowIndex(``)`

### `fn claimSlotIndex(``)`

### `fn drainBag(`index`)`

Destroys every entry of bag `index` (emptied under its lock first, so
destroy functions run outside every bag lock).


### `fn tryAdvance(``)`

Advances the global epoch by one when no slot announces an older
epoch, draining the bag retired two epochs ago on success.


### `fn pin(``)`

Pins the current epoch and returns its guard.

The slot is claimed, then the announce loop publishes the global
epoch with a release store and a seq-cst fence and rechecks that the
epoch did not move — from then on, advancement waits for this slot,
so no node retired at or after the announced epoch can be destroyed
while the guard lives.


### `fn currentEpoch(``)`

The current global epoch.


### `fn retire(`ptr, destroy`)`

Retires a node for destruction two epochs from now by `destroy`.

The node must already be unlinked from every structure a reader can
reach. `retire` attempts an epoch advance, appends the node to the
current epoch's bag, and attempts an advance again. `destroy` runs
outside the bag locks and must not call `retire`. Panics only if the
current bag is still full after an advance attempt (some thread is
pinned in an old epoch holding all three bags back).


### `fn reclaim(``)`

Attempts an epoch advance (draining the two-epochs-ago bag on
success). Safe to call from any thread at any time; advancement
stalls only while a guard stays pinned in an older epoch.


