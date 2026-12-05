---
title: Platform packages
description: Layout and naming for win32 / macos / linux / posix packages (OLA-116).
---

Settled: Ara ships **dedicated platform libraries** as packages outside the
core language and outside portable `std`.

```
language + portable std
        ↑
  posix ← linux / macos      win32
        ↑
hosted runtime (OLA-25)
```

Application code uses portable `std` / `Io`. A platform package is imported
only when the program needs the raw OS surface.

## Naming

| Import | Package dir | Shape | Issue |
|--------|-------------|-------|-------|
| `posix` | `packages/posix` | shared Unix surface (libc) | OLA-131 |
| `linux` | `packages/linux` | Linux uapi + raw syscalls on `posix` | OLA-119 |
| `macos` | `packages/macos` | Darwin/Mach/libSystem on `posix` | OLA-118 |
| `win32` | `packages/win32` | Win32 / NT | OLA-117 |

The import name is the package directory name; the logical module tree is
`<name>` for the root and `<name>.<submodule>` for each `src/<submodule>.ara`
(for example `win32.file`, `macos.mach`). Nothing is added to the language or
to `std`'s namespace by a platform package.

## MVP status

- **posix** (OLA-131): `errnoError` / `errnoValue` over libc errno via the
  C frontend's synthesized `errno` / `set_errno` accessors on `@import("errno.h")`
  (OLA-631; the former `posix_shim` C bridge is gone), the `O_*` / `POLL*` /
  `SEEK_*` / `SIG*` constants, and the fd/process calls; plus `posix.mman`,
  `posix.socket` (including the typed connection surface), and `posix.dl`.
  `posix.mman` already exposes `PROT_NONE` and
  `mprotect` on top of `mmap`/`munmap`, which is the guard-page primitive a
  checking allocator needs; the `SafeAllocator` port that uses it is OLA-1252
  (the allocation-site and bounded stack-capture capability behind it landed
  under OLA-912).
- **linux** (OLA-119, OLA-785): x86_64 `syscall0`..`syscall6`, the syscall numbers used
  by the package, and typed wrappers over the uapi headers for epoll (including
  `EpollEvent`), eventfd, timerfd (including `ItimerSpec`), signalfd, inotify,
  `io_uring` (constants, structure sizes, `io_uring_setup`/`enter`/`register`,
  plus the structured records `IoUringParams`/`IoUringSqe`/`IoUringCqe` with
  byte-image `Decode`/`Encode` accessors for the SQE/CQE/params ABI — OLA-785),
  `futex` (the `FUTEX_WAIT`/`FUTEX_WAKE`/bitset op encodings and the typed
  `futexWait`/`futexWaitTimeout`/`futexWaitNs`/`futexWake`/`futexWakeBitset`
  wrappers — OLA-785; raw `clone`/`clone3` stay unwrapped because the hosted
  runtime does not use them, only the `SYS_CLONE`/`SYS_CLONE3` numbers are
  exported), `statx` (plus field accessors), `prctl`, and pidfd. Raw returns decode
  through `errnoFromRaw`/`errnoErrorFromRaw` and the shared `posix.mapErrno`.
  **Decision (raw syscall vs libc):** the `linux` package is raw-syscall + uapi
  headers; overlapping portable calls (`mmap`, `open`/`openat`, sockets) stay on
  `posix` (libc) and portable `std` / `Io` never import Linux uapi. Architecture
  note: every number is x86_64; aarch64 uses different registers, instruction,
  and numbers. The `linux-aarch64` target is tier 2 under qemu-user (OLA-694)
  for the C ABI/hosted path, but the `linux` package itself stays unadvertised
  on that target (`platform_packages: false`) until an aarch64 syscall/uapi
  fixture runs.
  **MVP consumers:** `std.platform.kernelEventConstantsMatch` (epoll bits for
  the Io backend selector), `std.mem.brk` (Linux `brk`), and the bootstrap
  fixtures. The hosted `EventedIo` C shim (`evented_native_hosted.c`) still
  calls libc `epoll_*`/`eventfd` directly — migrating that C boundary onto
  `linux.*` is OLA-613, not a uapi dump in portable `std`.
  Bootstrap: `tests/bootstrap/linux_uapi/` (constants/layouts plus the
  structured io_uring/futex decoders over synthetic images, runs on any
  host; verified on x86_64 Linux against real headers), `tests/bootstrap/linux_syscall/`
  and `linux_runtime/` (execution, Linux-only: the syscall fixture decodes a
  real `io_uring_setup` and runs the futex wait/wake round-trip; both exit 42
  on x86_64 Linux).
- **macos** (OLA-118): `kqueue`/`kevent` (typed `Kevent` mirror), Mach time
  (`macos.mach`), `sysctl` (`macos.sysctl`), the notification center
  (`macos.notify`), `os_unfair_lock` (`macos.lock`), the pthread mutex subset
  (`macos.pthread`), Dispatch queues, semaphores, and the block-free
  `dispatch_sync_f`/`dispatch_async_f` submission path (`macos.dispatch`,
  OLA-784), and libproc/executable-path probes. A `macos.cf` boundary probe
  reaches CoreFoundation through `posix.dl`: the manifest stays
  **libSystem-only** because the C-module link path has no `-framework`
  support yet (naming a framework dependency is the open half of OLA-784),
  so CF symbols resolve via `dlopen`/`dlsym` and typed `export(.c)` function
  pointers. The typed CF-string calls work end-to-end since OLA-1560 landed
  (indirect `export(.c)` fn-pointer calls now pass scalar arguments by value,
  not by the address of their stack box), and the probe chain runs as a
  registered `test-e2e` case. Path
  encoding note: Darwin hands out UTF-8 names but stores them decomposed
  (HFS+ normalized; APFS is normalization-insensitive without being
  normalization-preserving), so a path read back may differ byte-wise from
  the bytes that were passed in — compare under Unicode normalization
  semantics, never raw bytes, and keep Ara-side strings UTF-8 (NFC or NFD,
  they are accepted as-is and flow straight to the `open`/`stat` boundary).
  Bootstrap: `tests/bootstrap/macos_pkg/` (constants), `macos_darwin/` (full
  surface plus the folded-back CFString probe chain A–G, macOS-only), and
  `ffi_indirect_probe/` (the OLA-1560 indirect-call round-trips —
  strlen/strchr/fcntl/memcmp/pow/fabs with literals and locals — wired into
  `test-e2e` as a macOS-gated case that exits 42).
- **win32** (OLA-117): the Win32/NT scope the hosted runtime expects, as typed
  wrappers over the SDK-shaped headers with `trust { ... }` at the C boundary:
  - root — `Handle` (drop-managed owning/borrowed), `createFileW`/`closeHandle`,
    the expanded `Win32Error` + `mapLastError`, `HRESULT` predicates, BMP
    UTF-8↔UTF-16, file-access/creation/share flags and seek origins;
  - `win32.file` — `ReadFile`/`WriteFile`, `SetFilePointerEx`, `GetFileSizeEx`,
    `FlushFileBuffers`, `DeleteFileW`/`MoveFileW`, borrowed std handles;
  - `win32.process` — current process/thread ids and pseudo-handles,
    `OpenProcess`, `TerminateProcess`, `GetExitCodeProcess`, `ExitProcess`;
  - `win32.sync` — `WaitForSingleObject` and the event/mutex/semaphore kernel
    objects as drop-managed resources;
  - `win32.mem` — `VirtualAlloc`/`VirtualFree`/`VirtualProtect` as the owning
    `VirtualMemory` resource, page facts, and the process heap;
  - `win32.time` — `GetTickCount64`, the performance counter, `FILETIME`
    wall-clock reads, `Sleep`, and pure FILETIME↔Unix conversions;
  - `win32.registry` — `RegOpenKeyExW`/`RegCreateKeyExW`, typed `REG_SZ` /
    `REG_DWORD`/`REG_QWORD` query/set/delete, `RegEnumValueW`/`RegEnumKeyExW`,
    `RegQueryInfoKey`, `RegCloseKey` (OLA-825);
  - `win32.environment` — the registry-free configuration path:
    `GetEnvironmentVariableW`/`SetEnvironmentVariableW`, the current directory,
    and the module file name;
  - `win32.socket` — `WSAStartup`/`WSACleanup`, an Ara `SockAddr`/`IpAddr`, the
    owning `Socket` with `bind`/`connect`/`listen`/`accept`/`send`/
    `sendAll`/`recv`/`localAddr`/`peerAddr`, plus `getaddrinfo` resolve and
    `inet_ntop`/`formatIp` text helpers (OLA-825);
  - `win32.nt` — `NTSTATUS` severity predicates, `RtlNtStatusToDosError`, and
    FormatMessage-backed NT status text (OLA-825);
  - `win32.dl` — `LoadLibraryA`/`GetProcAddress`/`FreeLibrary`.
  Root also exposes `formatMessageW`/`formatLastErrorMessage` (OLA-825).
  Bootstrap: `tests/bootstrap/win32_pkg/`.

## C shim boundary (OLA-614 / OLA-631)

Platform packages prefer **direct `.h` imports** through the C frontend.
Macro-only libc surfaces (starting with `errno`) are synthesized by that
frontend (OLA-631 / Pillar 6). Remaining C source shims are multi-step glue,
not macro bridges.

| Shim | Home | Stays C because | Exit / growth |
|------|------|-----------------|---------------|
| *(none — errno)* | `@import("errno.h")` | — | **Removed** under OLA-631: object-like lvalue macros such as libc `errno` become `errno()` / `set_errno(v)` shims generated by the C frontend (same declaration model as live header import and `araba translate-c`). |
| `win32_shim` | `packages/win32/c/` | Multi-step kernel32 / advapi32 / ws2_32 / ntdll glue plus non-Windows deterministic failure stubs so the package type-checks everywhere | **Kept** as the Windows kernel boundary. New Win32 surface grows under OLA-117 (registry / Winsock / COM and friends already follow this shim). Never move raw Windows types into portable `std`. |
| `macos_shim` | `packages/macos/c/` | Dispatch retain/release take a C union by value; `_NSGetExecutablePath` is not surfaced by the header translator | Owned by OLA-118; same host-fallback pattern as `win32_shim`. |
| *(none)* | `packages/linux/` | — | Header-only uapi + raw syscalls (OLA-119). Target shape for surfaces that need no macro or multi-step glue. |

**What moves to headers:** any libc / SDK entry that is already a real linkable
symbol, an object-like integer/string macro, or an expression/lvalue macro the
frontend synthesizes — prefer `@import("….h")` and delete the corresponding
shim helper. **What stays in the shim:** multi-step / cross-host glue that
cannot be a single header import.

**Ownership map:** OLA-117 owns `win32` growth; OLA-118 owns `macos`; OLA-119
owns `linux`; OLA-131 owns the shared `posix` surface; OLA-613 owns the broader
hosted syscall-layer port. Portable `std` must not `@import`
`windows.h`, `winsock2.h`, Linux uapi headers, or Darwin kernel headers — see
[Portable `std` must not grow raw OS uapi dumps](#portable-std-must-not-grow-raw-os-uapi-dumps).

The `c/stubs/*.h` trees under `win32` / `macos` / `linux` are **type-check
aids only**: they let non-owning hosts load the package; they are never runtime
code and must not grow implementations.

## Cross-host fallbacks and the host-fallback contract

Each C module bundles a header for every surface it exposes. On the owning OS
the header's `#if defined(__APPLE__)` / `#elif defined(__linux__)` /
`#if defined(_WIN32)` guard `include_next`s the real system header, so the
kernel/toolchain ABI stays authoritative; on every other host the guard selects
the minimal typed fallback under `c/stubs/`, which lets the `std.platform`
selector load (and type-check) an untaken package without the owning OS. The
fallback constants are kept in sync with the real headers, and
`tests/bootstrap/linux_uapi` runs on any host to pin them.

A package whose *calls* are C shims (`macos_shim`, `win32_shim`)
adds a second half to the pattern: the shim's non-owning arm is not just a
declaration, it is a **deterministic fallback** where the call would otherwise
need the owning OS. On a non-owning host, `win32`'s kernel calls fail with
`error.Failed`, `?null`, or `0` (each documented on its wrapper), so the
package links and its helpers run for real while the kernel paths are honestly
reported as unavailable. `tests/bootstrap/win32_pkg/` pins that contract on the
development host. This is a type-check/fallback guarantee, not a substitute for
running on the owning OS.

The Windows translation path (`withWindowsSysroot` in
`compiler/c_frontend/c_frontend.zig`) also writes declaration-only stubs for
POSIX headers mingw lacks but that portable `std` registers transitively — for
example `sys/mman.h`, reached through `packages/posix`'s `mman` when the POSIX
arm of `std.mem.page`'s `comptime if` is discovered on a Windows target
(OLA-680). The `win32` package's `c/stubs/windows.h` additionally declares the
memory surface (`SYSTEM_INFO`, `VirtualAlloc`, `VirtualFree`, `VirtualProtect`,
`GetSystemInfo`) so the OLA-680 header path can be host-type-checked before it
replaces the `araba_runtime_page_*` shim.

## Target support

The OLA-451 target matrix (`target-capabilities.json` → `CAPABILITIES.md`) is
the authority for which targets may compile a package: a package requested on
a target the matrix marks unsupported (for example an unpublished triple such
as `riscv64-linux-gnu`) is rejected up front with `error[A5005]` naming the
target, not silently accepted. `tests/bootstrap/linux_uapi/unsupported_target.ara`
pins that behavior. `aarch64-linux-gnu` is **preview** (tier 2, OLA-694): C
boundaries and hosted runtime are on; `platform_packages` stays off until the
linux package is validated under qemu or on native arm64.

The `windows-x86_64` row advertises `c_source_compile` and `platform_packages`
(OLA-824): `@import("win32")` cross-builds for `x86_64-windows-gnu`, and
`tests/bootstrap/win32_windows` is the Wine/native round-trip (file I/O, event
wait, `VirtualAlloc`, registry open, environment read, Winsock loopback; exit
`42`). Default `test-e2e` compiles and PE-checks that binary; run it under Wine
with `-Dwindows-win32-wine=true`. Hosted runtime stays off — the parked
`-Dwindows-app-smoke=true` case still hits further MinGW `std/fs` macro gaps
(OLA-694). Off-Windows behaviour remains the deterministic fallback pinned by
`tests/bootstrap/win32_pkg/`.

The `wasm32-wasi` row (OLA-991/OLA-1251) is **preview** (tier 2): pure-Ara
compile/link and freestanding are on, C boundaries and the hosted App runtime
stay off. `zig build test-wasm` links via `zig cc` + wasi-libc and runs under
wasmtime. `@wasmMemoryGrow` and the `WasmAllocator` arm are exercised there.

## Portable `std` must not grow raw OS uapi dumps

Portable `std` names the *capability* interfaces (`Console`, `Fs`,
`Environment`, `PageBackend`, …) and reaches the OS through the hosted
`araba_runtime_*` entry points or through a platform package selected by
`std.platform`; it does not embed a kernel ABI header. Concretely, a portable
`std.*` module must not `@import` a Linux uapi header (`linux/*.h`,
`sys/epoll.h`, `sys/io_uring.h`, …), a Darwin kernel header (`mach/*.h`,
`sys/event.h`, …), or a Windows SDK header (`windows.h`, `winsock2.h`,
`winternl.h`, …). Those live in `packages/{linux,macos,win32}`.

An audit at the OLA-116 landing found **no raw uapi import in `std/src`**. The
two places that touch OS-specific behavior are the intended boundary:

- `std/src/platform.ara` selects (via function-local `comptime if`) the
  `macos` / `linux` / `posix` / `win32` package for the target. It re-exports
  no package type and embeds no uapi constant.
- `std/src/mem/page_win32.ara` is the Windows arm of `PageBackend`. It imports
  no `windows.h` (it cannot today; the remaining compiler blocker is
  OLA-680) and calls `araba_runtime_page_*`, so the raw `VirtualAlloc` stays in
  the hosted shim rather than in `std`. This is a tracked deviation from
  "platform packages own the raw surface" — the `VirtualAlloc` surface now
  exists as `win32.mem`, and OLA-680's acceptance is to migrate the page
  backend onto it. It is not a uapi leak.

`std.fs`, `std.net`, `std.os.*`, and friends still call POSIX libc directly in
places; that is the older `libc`-at-the-capability edge documented in
`docs/design/open-decisions.mdx` ("FFI / libc Package Boundary"), not a
platform-package uapi dump.
