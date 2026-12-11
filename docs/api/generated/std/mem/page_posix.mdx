---
title: "std.mem.page_posix"
description: "Generated API reference for std.mem.page_posix."
sidebar:
  label: "std.mem.page_posix"
---

# API Reference: `std.mem.page_posix`

Source: `mem/page_posix.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

POSIX page backend for `std.mem.page`.

This module is the POSIX arm of the documented `std.mem.page.PageBackend`
interface. It is reached only through `std.mem.page`'s compile-time
selection (`comptime if (builtin.os == .windows)` / `builtin.is_freestanding`
choose the other arms), so a freestanding or Windows build never resolves
this file and never needs `sys/mman.h`.

The mapping calls are the typed `packages/posix` wrappers (`posix.mman`),
not raw `[*c]` C calls: `mmap`/`munmap`/`mprotect` lift `MAP_FAILED` and
nonzero returns into `MmanError`, and pointers cross the boundary as
`*anyopaque`. Everything here is:

- **reserve**: anonymous, private, read/write `mmap`, zero-filled by the
kernel.
- **commit**: `mprotect` back to read/write (a no-op on a freshly reserved
mapping; used after `decommit`).
- **decommit**: `mprotect` to `PROT_NONE`, so a shrink immediately revokes
access instead of leaving stale readable bytes. The kernel may keep the
physical pages resident; `PageAllocator.rawResize` documents that the
reliable win is the released *virtual* range, not a guaranteed RSS drop.
- **release**: `munmap` of exactly the reserved length.

A failed `mprotect` is reported as `false` (the mapping stays usable); a
failed `munmap` has no caller action and is dropped.

Platform scope: Linux and macOS/BSD libc.

---

## Functions

### `fn readWrite(``)`

### `fn mapFlags(``)`

### `fn pageSize(``)`

The host's virtual-memory page size in bytes, or `FALLBACK_PAGE_SIZE` when
the host does not report one.


### `fn reserve(`length`)`

Reserve `length` bytes of page-aligned, zero-filled, read/write virtual
memory. Returns `null` when the kernel refuses the mapping (address space
exhausted, overcommit policy, or a `length` the kernel rounds to zero).

The caller owns the mapping and must release it with `release` and the same
length. No pages are touched, so a successful reserve adds virtual, not
resident, memory until the caller writes.


### `fn commit(`pointer, length`)`

Make `[pointer, pointer + length)` readable and writable.

Returns `true` on success and `false` when the kernel rejects the range;
the previous protection is unchanged on failure. `pointer` and `length`
must describe a live range from `reserve`.


### `fn decommit(`pointer, length`)`

Revoke access to `[pointer, pointer + length)` with `PROT_NONE`.

Returns `true` on success and `false` when the kernel rejects the range.
Any later touch of the range traps until `commit` restores the protection.
This is the shrink path used by `PageAllocator.rawResize`.


### `fn reserveHuge(`length`)`

Reserve `length` bytes backed by huge pages (`MAP_HUGETLB`).

`length` must already be rounded up to `HUGE_PAGE_SIZE` by the caller
(the kernel refuses shorter huge mappings). Returns `null` when the
system has no huge pages available or refuses the mapping; callers fall
back to a normal reservation. Linux only in effect: elsewhere
`MAP_HUGETLB()` is 0 and this degenerates to a normal mapping, so
callers gate on the grant themselves rather than calling this off-Linux.


### `fn adviseHugePage(`pointer, length`)`

Advise the kernel to back `[pointer, pointer + length)` with transparent
huge pages. This is a hint — success does not guarantee huge backing —
so callers must not report it as a grant. Returns `false` when the
kernel rejects the advice (unsupported range or host).


### `fn release(`pointer, length`)`

Release a mapping obtained from `reserve`.

`length` must be the same byte count passed to `reserve`. A failed
`munmap` leaves the mapping in place; there is no recovery action, so the
failure is dropped (matching `posix.mman.unmap`'s contract). `pointer` may
be null, in which case the call is a no-op.


