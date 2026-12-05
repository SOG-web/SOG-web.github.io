---
title: "std.mem.safe"
description: "Generated API reference for std.mem.safe."
sidebar:
  label: "std.mem.safe"
---

# API Reference: `std.mem.safe`

Source: `mem/safe.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const ViolationCounts = struct`

Per-kind violation counters, exposed through `Stats`.


**Fields:**

- `invalid_free`
- `double_free`
- `length_mismatch`
- `alignment_mismatch`
- `corrupted_header`
- `corrupted_footer`
- `write_after_free`
- `leaked`

**Methods:**

- `fn total(...)`
- `fn zero(...)`

### `const Options = struct`

Feature knobs. Ara has no struct field defaults yet, so build options
from `Options.defaults()` and adjust the fields.


**Fields:**

- `check_length_on_free`
- `check_alignment_on_free`
- `guard_regions`
- `poison_alloc`
- `poison_freed`
- `retain_metadata`
- `never_unmap`
- `record_backtraces`
- `abort_on_violation`

**Methods:**

- `fn defaults(...)`

### `const AllocationInfo = struct`

A snapshot of one allocation, as returned by `lookup`.


**Fields:**

- `size`
- `alignment`
- `site`
- `free_site`
- `owner_thread`
- `freed`
- `alloc_trace`
- `free_trace`
- `guard_regions`

### `const Stats = struct`

Usage counters and violation totals, as returned by `stats`.


**Fields:**

- `alloc_calls`
- `free_calls`
- `realloc_calls`
- `live_records`
- `freed_records`
- `live_bytes`
- `held_bytes`
- `violations`
- `counts`

### `const Record = struct`

One tracked allocation. Records are bump-allocated from backing memory in
chunks and linked by `usize` addresses (Ara rejects the self-referential
`?*Record` shape — the same rule `std.mem.arena` documents for its list
cells).


**Fields:**

- `user`
- `base`
- `size`
- `alignment`
- `total`
- `guarded`
- `site`
- `free_site`
- `owner_thread`
- `freed`
- `alloc_trace`
- `free_trace`
- `next_hash`
- `next_all`

### `const SafeAllocator = struct`

The checking allocator. Mutations inside the `Allocator` impl methods go
through the interior-pointer idiom the interface receivers require
(`*const Self` in, mutable view via `@ptrCast`, as in `alloc_site_test`);
callers must keep the underlying value unique. The type is explicitly
`!Send`/`!Sync`: share the concurrent wrapper `SafeAllocatorShared`
instead.


**Fields:**

- `backing`
- `options`
- `guard_backend`
- `buckets`
- `table_len`
- `in_table`
- `first_all`
- `last_all`
- `chunk_head`
- `bump_ptr`
- `bump_end`
- `chunk_cap`
- `alloc_calls`
- `free_calls`
- `realloc_calls`
- `live_records`
- `freed_records`
- `live_bytes`
- `held_bytes`
- `counts`
- `last_violation`
- `last_report_site`

**Methods:**

- `fn init(...)`

  Wrap `backing` with `options`. Guard requests on a backend whose
  `decommit` cannot revoke access (the freestanding static pool) fail
  loudly instead of installing advisory guards.

- `fn allocator(...)`

  The `Allocator` interface view of this checking allocator.

- `fn deinit(...)`

  Release everything, logging one line per leaked block (with its
  allocation site and raw stack trace) and returning the leak count —
  the port of Zig's `SafeAllocator.deinitLog`. Held freed blocks are
  rescanned for writes after free first (`checkFreed`).

  Unlike Zig's `never_unmap` (which leaks the held ranges), every held
  mapping and backing block is returned to the OS / backing allocator
  here; see the divergences in the module header.

- `fn stats(...)`

  The current usage snapshot.

- `fn violationCount(...)`

  Total violations reported so far (sum of the per-kind counters,
  including leaked blocks reported by an earlier `deinit`).

- `fn lastViolation(...)`

  The kind of the most recent violation (meaningful only after one
  occurred).

- `fn lastReportSite(...)`

  The site address attached to the most recent violation report
  (meaningful only after one occurred). For a double free through
  `freeSite`/`rawFreeSizedSite` this is the *second* free's caller.


- `fn lookup(...)`

  Find an allocation by user pointer; the info survives the free while
  the record is retained (`retain_metadata` / `never_unmap`).

- `fn checkLive(...)`

  Verify the in-band canaries of every live non-guard allocation,
  reporting each corrupted block (the port of Zig's live-set
  `checkPoofBytes` walk). Returns the number of violations found. With
  `abort_on_violation = false` this is the in-process overflow /
  underflow detector the focused tests use.

- `fn checkFreed(...)`

  Rescan the blocks this allocator still owns after a free for bytes
  that are not the `0x55` poison — the port of Zig's `checkFreed`
  "write after free" scan. Returns the number of violating blocks.

- `fn setAbortOnViolation(...)`

  Toggle the abort-on-violation behavior at runtime (crash fixtures
  keep the default; in-process tests turn it off).


### `const SafeAllocatorShared = struct`

Concurrent checking allocator: Zig's `ThreadSafeAllocator`
composition over `SafeAllocator`.

One test-and-set `SpinLock` (matching `SlabAllocatorShared`) serializes
every live-set mutation and every `checkLive`/`checkFreed`/`deinit`/
`lookup`/`stats` walk, so poison/canary paths stay correct under
interleaving — there is no unlocked race window for torn table reads. The
single-threaded `SafeAllocator` stays lock-free; use this wrapper when
sharing a checker across threads (typically over `SmpAllocator`). Callers
must quiesce other threads before `deinit`.

TRUST: locking synchronizes the inner checker; the handle is `Send`/`Sync`
The inner `SafeAllocator` remains `!Send`/`!Sync`.


**Fields:**

- `inner`
- `lock`

**Methods:**

- `fn init(...)`
- `fn allocator(...)`

  The `Allocator` interface view — shareable across threads.

- `fn deinit(...)`

  Quiesce other threads, then release everything under the lock.

- `fn stats(...)`
- `fn violationCount(...)`
- `fn lastViolation(...)`
- `fn lastReportSite(...)`
- `fn lookup(...)`
- `fn checkLive(...)`
- `fn checkFreed(...)`
- `fn setAbortOnViolation(...)`

### `const SpinLock = struct`

Test-and-set spinlock matching `SlabAllocatorShared`.


**Fields:**

- `state`

**Methods:**

- `fn init(...)`
- `fn lock(...)`
- `fn unlock(...)`

## Functions

### `fn mutShared(`self`)`

### `fn rawPtr(`address`)`

### `fn voidPtr(`address`)`

### `fn recAt(`address`)`

### `fn readWord(`address`)`

### `fn writeWord(`address, value`)`

### `fn alignForward(`value, alignment`)`

### `fn fillBytes(`address, count, byte`)`

### `fn copyBytes(`destination, source, count`)`

### `fn stderrWrite(`message`)`

### `fn writeHex(`value`)`

### `fn writeDec(`value`)`

### `fn writeFrame(`address`)`

### `fn writeTrace(`label, capture`)`

### `fn kindName(`kind`)`

### `fn report(`self, kind, address, size, alignment, site, owner_thread, trace`)`

Report a violation: bump the counter, print one attributed line, then
exit when `abort_on_violation` is set (see the divergence note in the
module header; callers skip the operation when it is not).


### `fn emptyCapture(``)`

### `fn bucketIndex(`table_len, user`)`

### `fn findRecord(`buckets_addr, table_len, user`)`

### `fn insertRecord(`self, rec`)`

### `fn unlinkRecord(`self, rec`)`

### `fn growTable(`self`)`

### `fn allocRecord(`self`)`

Bump one record out of the chunked record arena. The new record is
appended to the allocation-order list; a failed allocation rewinds the
list through `dropRecord` (see below).


### `fn dropRecord(`self, rec`)`

Discard the most recent, never-linked record (an allocation that failed
after its record was bumped). The bump slot is reclaimed only with its
chunk; the allocation-order list is rewound so scans never visit it.


### `fn headerOk(`user, size`)`

The canary values around a user range. They are functions of the
table's `(user, size)` only — never of the in-band words themselves —
so a corrupted word cannot validate itself.


### `fn footerOk(`user, size`)`

### `fn writeHeader(`user, size`)`

### `fn writeFooter(`user, size`)`

### `fn checkMetadata(`self, user, size`)`

Verify one non-guard user range and report the first corruption side
found (header beats footer). Returns true when anything was wrong.


### `fn safeAlloc(`self, size, alignment, site`)`

Core allocation. `site` is nonzero only through the `rawAllocSite` hook.


### `fn finishFree(`self, rec, free_site`)`

Complete the free of a verified record: poison, retain or release.
`free_site` is the return address from `rawFreeSizedSite`, or
`0` when the free went through the plain sized/pointer-only path.


### `fn scanFreed(`self`)`

The port of Zig's `checkFreed`: scan every freed block this allocator
still owns (guard mode with `never_unmap` freezes the payload, so only
non-guard held blocks are scannable) for writes through dangling
pointers.


### `fn resolveForFree(`self, pointer, has_hint, hint, alignment, free_site`)`

Verify the record for `pointer` against the free request and the in-band
canaries. Returns the record, or null after reporting a violation (the
caller then skips the operation). `has_hint` distinguishes the sized
(`rawFreeSized`) path from the pointer-only one (`rawFree`).
`free_site` is the caller's return address from `rawFreeSizedSite`
or `0` on the plain free path.


### `fn safeFree(`self, pointer, has_hint, hint, alignment, free_site`)`

### `fn safeRealloc(`self, pointer, old_size, new_size, alignment`)`

### `fn releaseBlock(`self, rec`)`

Return a tracked range to its owner. Used by `deinit` for live blocks
(matching Zig, which frees them back to the parent) and for freed blocks
that `never_unmap` held.


### `fn freeTables(`self`)`

Reclaim the record chunks and the bucket array (internal metadata is not
covered by the never-unmap knob).


## Enums

### `const ViolationKind = enum`

- `.invalid_free`
- `.double_free`
- `.length_mismatch`
- `.alignment_mismatch`
- `.corrupted_header`
- `.corrupted_footer`
- `.write_after_free`
- `.leaked`

