---
title: "std.mem.page_win32"
description: "Generated API reference for std.mem.page_win32."
sidebar:
  label: "std.mem.page_win32"
---

# API Reference: `std.mem.page_win32`

Source: `mem/page_win32.ara`

Reference generated from typed HIR by `araba doc`.

---

Windows page backend for `std.mem.page`.

Maps virtual memory directly via Win32 (`VirtualAlloc`, `VirtualFree`, and
`GetSystemInfo` from `<windows.h>`) inside `comptime if (builtin.os == .windows)`
branches. On non-Windows hosts the functions report failure (`null`/`false`/
`FALLBACK_PAGE_SIZE`) cleanly without translating `<windows.h>`.

## Mapping notes

- `reserve` commits as it reserves (`MEM_COMMIT | MEM_RESERVE`), matching
the POSIX arm's read/write `mmap`.
- `decommit` uses `VirtualFree(MEM_DECOMMIT)`, which drops the pages and
revokes access; `commit` re-commits them.
- `release` uses `VirtualFree(ptr, 0, MEM_RELEASE)`, which ignores the size.
- `pageSize()` reads `GetSystemInfo().dwPageSize` (typically 4 KiB).

---

## Functions

### `fn asCRaw(pointer: [*]void) [*c]void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

### `fn pageSize() usize`

**Declared effects:** unannotated

**Inferred effects:** `pure`

The host page size via `GetSystemInfo`, or `FALLBACK_PAGE_SIZE` when
unavailable (also the answer on non-Windows hosts).


### `fn reserve(length: usize) ?[*]void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Reserve and commit `length` bytes of read/write virtual memory. Returns
`null` when `VirtualAlloc` fails (and always on a non-Windows host).


### `fn commit(pointer: [*]void, length: usize) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Commit `[pointer, pointer + length)` as read/write. `false` on failure.


### `fn decommit(pointer: [*]void, length: usize) bool`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Decommit `[pointer, pointer + length)`; the range becomes inaccessible
until `commit` runs again. `false` on failure.


### `fn release(pointer: [*]void, length: usize) void`

**Declared effects:** unannotated

**Inferred effects:** `pure`

Release the whole reservation that starts at `pointer`. `length` is only
checked for zero (a no-op); `VirtualFree(MEM_RELEASE)` ignores the size.


## Enums

### `const Os = enum`

- `.freestanding`
- `.other`
- `.contiki`
- `.fuchsia`
- `.hermit`
- `.managarm`
- `.haiku`
- `.hurd`
- `.illumos`
- `.linux`
- `.plan9`
- `.rtems`
- `.serenity`
- `.dragonfly`
- `.freebsd`
- `.netbsd`
- `.openbsd`
- `.driverkit`
- `.ios`
- `.maccatalyst`
- `.macos`
- `.tvos`
- `.visionos`
- `.watchos`
- `.windows`
- `.uefi`
- `.ps3`
- `.ps4`
- `.ps5`
- `.psp`
- `.vita`
- `.emscripten`
- `.wasi`
- `.amdhsa`
- `.amdpal`
- `.cuda`
- `.mesa3d`
- `.nvcl`
- `.opencl`
- `.opengl`
- `.vulkan`

### `const Arch = enum`

- `.aarch64`
- `.aarch64_be`
- `.alpha`
- `.amdgcn`
- `.arc`
- `.arceb`
- `.arm`
- `.armeb`
- `.avr`
- `.bpfeb`
- `.bpfel`
- `.csky`
- `.hexagon`
- `.hppa`
- `.hppa64`
- `.kalimba`
- `.kvx`
- `.lanai`
- `.loongarch32`
- `.loongarch64`
- `.m68k`
- `.microblaze`
- `.microblazeel`
- `.mips`
- `.mipsel`
- `.mips64`
- `.mips64el`
- `.msp430`
- `.nvptx`
- `.nvptx64`
- `.or1k`
- `.powerpc`
- `.powerpcle`
- `.powerpc64`
- `.powerpc64le`
- `.propeller`
- `.riscv32`
- `.riscv32be`
- `.riscv64`
- `.riscv64be`
- `.s390x`
- `.sh`
- `.sheb`
- `.sparc`
- `.sparc64`
- `.spirv32`
- `.spirv64`
- `.thumb`
- `.thumbeb`
- `.ve`
- `.wasm32`
- `.wasm64`
- `.x86_16`
- `.x86`
- `.x86_64`
- `.xcore`
- `.xtensa`
- `.xtensaeb`
- `.other`

### `const Abi = enum`

- `.none`
- `.gnu`
- `.gnuabin32`
- `.gnuabi64`
- `.gnueabi`
- `.gnueabihf`
- `.gnuf32`
- `.gnusf`
- `.gnux32`
- `.eabi`
- `.eabihf`
- `.ilp32`
- `.android`
- `.androideabi`
- `.musl`
- `.muslabin32`
- `.muslabi64`
- `.musleabi`
- `.musleabihf`
- `.muslf32`
- `.muslsf`
- `.muslx32`
- `.msvc`
- `.itanium`
- `.simulator`
- `.ohos`
- `.ohoseabi`
- `.other`

### `const Endian = enum`

- `.big`
- `.little`
- `.other`

### `const Mode = enum`

- `.debug`
- `.release_safe`
- `.release_fast`
- `.release_small`

