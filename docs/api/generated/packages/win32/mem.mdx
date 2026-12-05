---
title: "win32.mem"
description: "Generated API reference for win32.mem."
sidebar:
  label: "win32.mem"
---

# API Reference: `win32.mem`

Source: `win32/src/mem.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 virtual memory and the process heap (part of the `win32` package).

Import as `const mem = @import("win32.mem");`. Provides `VirtualAlloc` /
`VirtualFree` / `VirtualProtect` as the drop-managed `VirtualMemory`
resource, plus `GetSystemInfo` page facts and the process heap
(`GetProcessHeap`/`HeapAlloc`/`HeapFree`). Portable code should prefer
`std.mem`; reach for this only for raw reservations or executable pages.

Platform scope: Windows. Off Windows `VirtualMemory.reserve` and the heap
calls fail (`error.Failed`/`null`) and `pageSize()`/`allocationGranularity()`
return `0`, which is the documented fallback the host fixture pins.

C boundary: every call goes through `win32_shim`; the pointer a reservation
returns is stored as opaque private state and only exposed as an Ara slice
or `*anyopaque`. No `[*c]` appears in a public signature. Ownership:
`VirtualMemory` owns its reservation and releases it via `release()`/
`drop fn`; the heap block returned by `heapAlloc` is owned by the caller and
released with `heapFree`.

Complete runnable example (`araba main.ara out && ./out`; exit code `42` on
any host: the reservation fails off Windows, which the example accepts):

```ara
const mem = @import("win32.mem");

fn main() u8 {
if (mem.MEM_COMMIT() == 0 or mem.PAGE_READWRITE() == 0) {
return 1;
}
var region = mem.reserve(4096) catch {
return 42;
};
const bytes = region.slice();
if (bytes.len != 4096) {
return 2;
}
bytes[0] = 7;
region.release();
return 42;
}
```

---

## Structs

### `const VirtualMemory = struct`

An owning virtual-memory reservation. `reserve` returns one committed
read/write region; `slice()` views it, `protect`/`decommit` change it, and
`release()`/`drop fn` frees it. `base == null` is the released sentinel, so
`release`/`close` are idempotent.


**Fields:**

- `base`
- `length`

**Methods:**

- `fn release(...)`

  Release the whole reservation (`VirtualFree(base, 0, MEM_RELEASE)`),
  which ignores `length`. Idempotent; never fails (an error is discarded).

- `fn decommit(...)`

  Decommit the whole region, dropping the pages but keeping the address
  space reserved. Fails with the mapped `MemError`; off Windows it fails.

- `fn protect(...)`

  Change the region's protection to `protection` (`PAGE_*`). Fails with
  the mapped `MemError`; off Windows it fails.

- `fn slice(...)`

  A read/write view of the whole reservation. The view is valid until
  `release`; it is empty after release.

- `fn close(...)`

  Close the reservation. Identical to `release`, so `drop` after an
  explicit release is a no-op.


## Functions

### `fn MEM_COMMIT(``)`

`VirtualAlloc` allocation types. Combine with bitwise-or.

Commit the pages (charge them).


### `fn MEM_RESERVE(``)`

Reserve address space without committing it.


### `fn MEM_DECOMMIT(``)`

Decommit committed pages (revoke access, keep them reserved).


### `fn MEM_RELEASE(``)`

Release a reservation (the size must be `0`).


### `fn PAGE_NOACCESS(``)`

Virtual memory page protections.

No access.


### `fn PAGE_READONLY(``)`

Read-only.


### `fn PAGE_READWRITE(``)`

Read-write (the usual `reserve` protection).


### `fn PAGE_EXECUTE(``)`

Execute-only.


### `fn PAGE_EXECUTE_READ(``)`

Execute and read.


### `fn PAGE_EXECUTE_READWRITE(``)`

Execute, read, and write.


### `fn HEAP_NO_SERIALIZE(``)`

`HeapAlloc` flags.

Do not serialize access to a private heap.


### `fn HEAP_ZERO_MEMORY(``)`

Zero the new block.


### `fn pageSize(``)`

The system page size (`GetSystemInfo().dwPageSize`), or `0` off Windows.
This is the granularity `VirtualAlloc` charges; it is 4 KiB on every
supported x86_64/aarch64 Windows target.


### `fn allocationGranularity(``)`

The allocation granularity (`GetSystemInfo().dwAllocationGranularity`),
or `0` off Windows. Reservations are rounded to this (64 KiB) boundary.


### `fn isLive(`region`)`

`true` when the reservation still owns address space.


### `fn reserve(`length`)`

Reserve and commit `length` bytes of read/write virtual memory via
`VirtualAlloc(NULL, length, MEM_COMMIT | MEM_RESERVE, PAGE_READWRITE)`.

Returns an owning `VirtualMemory`; release it with `release`/`close`/`drop`.
`length == 0` fails with `error.InvalidParameter`. Off Windows the shim
always fails with `error.Failed`. Uses `...`; no `[*c]` is
exposed.


### `fn memError(``)`

### `fn processHeap(``)`

The process heap (`GetProcessHeap`), for `heapAlloc`/`heapFree`, or `null`
off Windows. The process heap needs no release.


### `fn heapAlloc(`heap, bytes, zero`)`

Allocate `bytes` from `heap` via `HeapAlloc`. `zero` adds
`HEAP_ZERO_MEMORY`. Returns the block (owned by the caller; release with
`heapFree`) or `null` on failure (always off Windows). No `[*c]` exposed.


### `fn heapFree(`heap, memory`)`

Free a block from `heapAlloc` via `HeapFree`. Returns `false` on failure
(off Windows the shim reports success and does nothing). The block must come
from the same heap.


