---
title: C-standard / libc boundary
description: Which araba_runtime entry points stay C, which become syscalls/headers, and which platform package owns each (POSIX and Windows).
---

`@import("araba_runtime")` and all `std/c/shims/` C wrappers have been completely
retired: every runtime and stdlib capability now lives in pure Ara over LLVM
builtins or direct `@import("….h")` headers selected at comptime via
`@import("builtin")`, and the compiler's own `--trace-alloc` / `main() E!T`
hooks emit directly as LLVM IR helpers. This page records the completed
migration inventory.

## Decision summary

| Class | Meaning | Status |
| --- | --- | --- |
| **Builtin / LLVM IR** | Compiler intrinsic or emitted LLVM IR preamble; no C shim | Done for atomics, `--trace-alloc` drop hooks, and `main() E!T` error reporting |
| **Libc / OS header** | Direct `@import("….h")` from portable or platform Ara | Used across all `std` and `runtime` modules |
| **Syscall / platform package** | `packages/{posix,linux,macos,win32}` and `comptime if (builtin.os == .windows)` | Active across threads, sockets, evented I/O, processes, DWARF/unwind, and signals |
| **Keep-C shim** | `std/c/shims/*` and `araba_runtime` | **Retired.** Zero files remain in `std/c/shims/` or `std/c/include/`. |

Errno is **not** in this table: `@import("errno.h")` synthesizes `errno` /
`set_errno`; `posix_shim.c` is gone.

## Atomics (done)

| Former C | Status |
| --- | --- |
| `araba_atomic_load` / `store` / `cas` / `fence` | **Removed.** `std.sync.atomic` uses `@atomicLoad`, `@atomicStore`, `@cmpxchgStrong`, `@fence`, and `@atomicRmw`. `sync_atomics.c` is deleted. |

POSIX and Windows share the same LLVM lowering; there is no per-OS atomic shim.

## Process, env, stdio, fd I/O

| Entry | Keep-C today | Future owner |
| --- | --- | --- |
| `araba_runtime_environ` | Direct `dlfcn.h` (`dlsym("environ")`) / `<stdlib.h>` `_environ()` | **Removed.** `std.os.environment` accesses `environ` directly per target. |
| `araba_runtime_getenv` / `exit` | Direct `<stdlib.h>` | **Removed.** `runtime.process`, `std.io.stdio_raw`, `std.testing`, and `std.mem.safe` call libc directly. |
| `araba_runtime_stdout` / `stderr` / `fwrite` | Direct `<stdio.h>` / Windows `<io.h>` `_write` | **Removed.** Owned by shared `std.io.stdio_raw`. |
| `araba_runtime_fd_read` / `fd_write` / `fd_close` | Thin POSIX | `posix` (`read`/`write`/`close`); Windows: `win32.file` |
| `araba_runtime_getcwd` | Thin | `posix` / `win32` |
| `araba_runtime_process_spawn_ex` | Direct `posix_spawnp` / `CreateProcessW` | **Removed.** `std.os.process_spawn` calls `spawn.h` / `windows.h` directly. |

## Threads, cancel, identity

| Entry | Keep-C today | Future owner |
| --- | --- | --- |
| `araba_runtime_thread_spawn` / `join` | `pthread` vs `_beginthreadex` | `posix` pthread + `win32` thread; comptime split |
| `araba_runtime_thread_request_cancel` / `check_cancel` | TLS cancel flag | Same packages; keep cooperative contract |
| `araba_runtime_thread_id` | `pthread_self` / `GetCurrentThreadId` | Platform packages |

## Entropy, syslog, trace

| Entry | Keep-C today | Future owner |
| --- | --- | --- |
| `araba_runtime_random_seed_u64` / `fill_entropy` | Direct `getrandom` / `arc4random_buf` / `BCryptGenRandom` | **Removed.** `std.crypto.crypto` and `runtime.process` call OS APIs directly. |
| `araba_runtime_openlog` / `closelog` / `syslog` | Direct `syslog.h` | **Removed.** Owned directly by `std.log`. |
| `araba_runtime_trace_alloc*` / `trace_alloc_enabled` | Pure Ara (`std.mem.trace`) + LLVM IR (`abi.zig`) | **Removed.** `std.mem.trace` uses `builtin.trace_alloc` + `getenv` + `std.io.stdio_raw`; `--trace-alloc` drop hooks and `main() E!T` reporting emit directly in LLVM IR (`hosted.c` / `hosted_win32.c` / `araba_runtime.h` deleted). |

## Sockets, DNS, UV facade

| Entry | Keep-C today | Future owner |
| --- | --- | --- |
| `araba_runtime_tcp_*` / `udp_*` / `unix_*` | Direct BSD sockets / Winsock2 | **Removed.** Owned by `std.net.socket` and `std.net.evented`. |
| `araba_runtime_socket_set_*` / `socket_read_result` / ports / peer | Same | **Removed.** Owned by `std.net.socket`. |
| `araba_runtime_dns_resolve_first` | Direct `netdb.h` / `std.net.dns` | **Removed.** Owned by `std.net.socket` and `std.net.dns`. |
| `araba_uv_*` | Pure Ara (`std.net.uv`) | **Removed.** `std.net.uv` drives non-blocking sockets and `poll`/`WSAPoll` directly (`polled_io_hosted.c` and `evented_native_hosted.c` deleted). |

## Evented runqueue, threads, async mutex, worker pool, MPMC queue

| Entry | Keep-C today | Future owner |
| --- | --- | --- |
| `araba_runtime_thread_*` | Pure Ara (`pthread.h` / `CreateThread`) | **Removed.** `runtime.async.thread` manages host threads, atomic TLS cancellation, and task tracing directly. |
| `araba_evented_*` (runqueue/poller/cancel/sleep) | Pure Ara (`EventedIo` + `std.os.poller`) | **Removed.** `evented_native_hosted.c` and `polled_io_hosted.c` deleted; `EventedIo` uses `std.os.fd`, `linux` epoll, `poll.h`, and Win32 IOCP directly. |
| `araba_async_mutex_*` | Pure Ara (`std.sync.concurrency.AsyncMutex`) | **Removed.** Executor-aware parking lives directly in `std.sync.concurrency`. |
| `araba_worker_pool_*` | Pure Ara (`std.sync.concurrency.WorkerPool`) | **Removed.** Uses `runtime.async.thread` and OS mutex/condvar directly. |
| `araba_queue_*` | Pure Ara (`std.sync.concurrency.Queue`) | **Removed.** Bounded ring & rendezvous MPMC channel implemented directly in `std.sync.concurrency`. |

## Signals

| Entry | Keep-C today | Future owner |
| --- | --- | --- |
| `araba_runtime_signal_catch_*` / `take_*` / `ignore_pipe` | Direct `signal.h` / `windows.h` | **Removed.** `std.os.signal` calls platform signal APIs directly. |

## Errno mapping (hosted)

| Entry | Status |
| --- | --- |
| `araba_runtime_errno` / `set_errno` / `errno_kind` | **Removed.** `std.mem.c` and `std.os.fd` map platform error numbers directly in Ara. |

## Backtrace, exe path, host facts, C allocator, pages

| Entry | Keep-C today | Future owner |
| --- | --- | --- |
| `araba_runtime_backtrace` / `backtrace_print` / `symbolize` | Direct `execinfo.h` + `std.debug_dwarf` | **Removed.** `runtime.panic` and `std.debug` share the pure-Ara ELF/Mach-O DWARF reader in `std.debug_dwarf`. |
| `araba_runtime_exe_path` | `/proc/self/exe` / `_NSGetExecutablePath` / `GetModuleFileNameW` | **Removed.** Owned by `runtime.paths` and `std.debug_dwarf`. |
| `araba_runtime_cpu_count` | Direct `unistd.h` `sysconf` / `<windows.h>` `GetSystemInfo` | **Removed.** Both `std.mem.smp` and `runtime.process` query the OS directly. |
| `araba_runtime_total_memory` / `page_size` / `max_open_files` | Direct `unistd.h` / `sys/resource.h` / `sys/sysctl.h` / `windows.h` | **Removed.** `std.mem.page_posix` and `runtime.process` query OS APIs directly. |
| `araba_runtime_c_malloc` / `realloc` / `free` / `posix_memalign` / `malloc_usable_size` | Direct `<stdlib.h>` + `<malloc.h>` / `<malloc/malloc.h>` | **Removed.** `std.mem.c_allocator` calls libc/CRT directly with `comptime if` platform selection. |
| `araba_runtime_page_*` | Direct `<windows.h>` `VirtualAlloc`/`VirtualFree`/`GetSystemInfo` | **Removed.** `std.mem.page_win32` calls `<windows.h>` directly via `comptime if`. |

## Compress and Archive codecs

| Entry | Former C shim | Current owner |
| --- | --- | --- |
| `araba_archive_*` | `archive_hosted.c` / `araba_archive.h` | **Removed.** `std.compress.archive` calls `archive.h` / `archive_entry.h` directly in pure Ara; `tools/fuzz_runner/archive.zig` imports the same headers directly. |
| `brotli_compress_generic` | `brotli_compress_bridge.c` / `brotli_compress_bridge.h` | **Removed.** `std.compress.brotliCompress` calls `BrotliEncoderCompress` directly with `brotli.BrotliEncoderMode.BROTLI_MODE_GENERIC`. |

## Platform matrix (never POSIX-only)

| Concern | POSIX (`posix` / `linux` / `macos`) | Windows (`win32`) |
| --- | --- | --- |
| Atomics | LLVM builtins (shared) | LLVM builtins (shared) |
| Errno | Synthesized `errno.h` accessors | CRT `errno` / `GetLastError` mapping in `win32` |
| Threads | `pthread` | `_beginthreadex` / Win32 threads |
| Process spawn | `posix_spawn` / `fork+exec` | `CreateProcessW` |
| Sockets | BSD sockets | Winsock2 |
| Evented poll | epoll / kqueue / poll | IOCP |
| Entropy | `getrandom` / `arc4random` / `/dev/urandom` | `BCryptGenRandom` |
| Virtual memory | `mmap` / `mprotect` | `VirtualAlloc` / `VirtualFree` |
| Signals | `sigaction` | Console ctrl handler; no `SIGPIPE`/`SIGHUP` |

Comptime selection uses `@import("builtin").os`. Untaken branches
must not resolve the other OS's headers.

## Migration order

1. **Atomics** — done: delete `sync_atomics.c`.
2. **Thin libc one-liners** — move call sites to direct headers where safe.
3. **Dual-path spawn / sockets / threads** — grow `posix` + `win32` behind
   comptime platform selection; keep `araba_runtime_*` façades until std
   callers switch.
4. **Evented / queue / worker pool** — stay Keep-C until a dedicated runtime
   redesign; not blocked on atomics anymore.

## Related

- [Platform packages](/docs/api/packages)
- [Synchronization and atomics](/docs/api/std/sync)
- [Runtime layer](/docs/api/runtime) — the freestanding boundary
