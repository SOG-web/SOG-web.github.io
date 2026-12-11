---
title: "posix.mman"
description: "Generated API reference for posix.mman."
sidebar:
  label: "posix.mman"
---

# API Reference: `posix.mman`

Source: `posix/src/mman.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Memory mapping over `sys/mman.h` (part of the `posix` package).

Import as `const mman = @import("posix.mman");`. Provides anonymous and
file-backed mapping, protection changes, syncing, and page locking. Platform
scope: Linux and macOS.

C boundary: `mmap`, `munmap`, `mprotect`, `msync`, `mlock`, `munlock`, and `madvise` run
through `...` and convert the raw `MAP_FAILED`/nonzero returns into
the typed `MmanError` set. Addresses are exposed as `*anyopaque`, never `[*c]`;
recover a typed view with
`@ptrSlice(@ptrCast([*]u8, addr), len)`.

Ownership: a successful `mmap` returns an address the caller owns and must
release with a length-matched `munmap`; locked pages should be unlocked with
`munlock`. Nothing is auto-released, and the module holds no state.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

```ara
const posix = @import("posix");
const mman = @import("posix.mman");

fn main() u8 {
const size: usize = 4096;
const prot = mman.PROT_READ() | mman.PROT_WRITE();
const flags = mman.MAP_ANON() | mman.MAP_PRIVATE();
const mem = mman.mmap(null, size, prot, flags, -1, 0) catch {
return 1;
};

const bytes: []u8 = @ptrSlice(@ptrCast([*]u8, mem), 8);
bytes[0] = 72;
bytes[1] = 105;
if (bytes[0] != 72 or bytes[1] != 105) {
return 2;
}

mman.mprotect(mem, size, mman.PROT_READ()) catch {
return 3;
};
mman.munmap(mem, size) catch {
return 4;
};
return 42;
}
```

---

## Functions

### `fn PROT_READ(``)`

Pages may be read.


### `fn PROT_WRITE(``)`

Pages may be written.


### `fn PROT_EXEC(``)`

Pages may be executed.


### `fn MAP_SHARED(``)`

Mapping-sharing flags for `mmap`. Combine with bitwise-or.

Changes are shared with other mappings of the same file.


### `fn MAP_PRIVATE(``)`

Changes are private (copy-on-write).


### `fn MAP_ANON(``)`

Anonymous mapping (not backed by a file; pass `fd = -1`).


### `fn MAP_HUGETLB(``)`

Back the mapping with huge pages (Linux `MAP_HUGETLB`). The length must
be a multiple of the huge-page size and the system must have huge pages
reserved, or `mmap` fails. On hosts without the macro this returns 0
(no flag), so combined flags simply lack huge backing there.


### `fn MADV_HUGEPAGE(``)`

Ask the kernel to back the range with transparent huge pages
(`MADV_HUGEPAGE`, Linux). This is a hint, not a grant: the kernel may
still serve base pages. On hosts without the macro this returns -1,
which `madvise` rejects; callers that treat the hint as best-effort can
ignore the resulting error.


### `fn mmap(`addr, length, prot, flags, fd, offset`)`

Map `length` bytes at (or near) `addr`, returning the mapping address as
a `*anyopaque` owned by the caller.

- `addr` (by value, optional): a hint; `null` lets the kernel choose.
- `length` (by value): byte length of the mapping.
- `prot`, `flags` (by value): `PROT_*` / `MAP_*` bits.
- `fd`, `offset` (by value): backing file (or `-1`/`0` for `MAP_ANON`).

Fails with `error.MapFailed` on the raw `MAP_FAILED` sentinel. Uses
`...` and exposes no `[*c]`; recover a slice with
`@ptrSlice(@ptrCast([*]u8, addr), length)`. Release with a
length-matched `munmap`.


### `fn munmap(`addr, length`)`

Unmap `length` bytes starting at `addr` (which must be a `mmap` result and
a multiple of the page size). `addr`/`length` by value. Fails with
`error.UnmapFailed` on a nonzero return.


### `fn mprotect(`addr, length, prot`)`

Change the protection of `length` bytes at `addr` to `prot` (`PROT_*`
bits). `addr`/`length`/`prot` by value. Fails with
`error.ProtectFailed` on a nonzero return.


### `fn msync(`addr, length, flags`)`

Flush the `length` bytes at `addr` back to the backing file; `flags` is
`MS_SYNC`/`MS_ASYNC`. All by value. Fails with `error.SyncFailed` on a
nonzero return.


### `fn mlock(`addr, length`)`

Lock the `length` bytes at `addr` into RAM to prevent paging. By value.
Fails with `error.LockFailed` on a nonzero return; reverse with `munlock`.


### `fn munlock(`addr, length`)`

Unlock a region previously locked with `mlock`. By value. Fails with
`error.UnlockFailed` on a nonzero return.


### `fn madvise(`addr, length, advice`)`

Advise the kernel how to treat the range at `addr` (`MADV_*` advice such
as `MADV_HUGEPAGE()`). All by value. Fails with `error.AdviseFailed` on
a nonzero return.


