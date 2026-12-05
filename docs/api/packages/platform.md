---
title: Platform packages
description: Raw access to the operating system with the posix, linux, macos, and win32 packages.
sidebar:
  label: Platform
  icon: cpu
  order: 3
---

Platform packages are thin, typed wrappers over an operating system's own interface: file descriptors, sockets, memory mapping, kernel events, the Windows API.

Reach for one only when `std` does not expose what you need. Application code should prefer `std` and the runtime, which work the same on every target.

```ara
const posix = @import("posix");
```

Add the package to `araba.aon` first (see [Packages](/docs/api/packages)).

## Words you need

- A *system call* (syscall) is a request from a program to the operating-system kernel: open a file, send bytes, map memory.
- A *file descriptor* is a small integer the kernel gives you for an open file, socket, or pipe. You must close it.
- *errno* is the number the C library sets when a call fails. Packages translate it into a typed error.
- *Owning* means the value closes the resource for you when it goes out of scope.

## Which package

| Package | Covers | Targets | Builds on |
| --- | --- | --- | --- |
| `posix` | descriptors, poll, signals, processes, `mman`, `socket`, `dl` | Linux, macOS | libc headers |
| `linux` | epoll, eventfd, timerfd, signalfd, inotify, io_uring, raw syscalls | Linux | `posix` |
| `macos` | kqueue, Mach time, sysctl, notify, dispatch, CoreFoundation | macOS | `posix` |
| `win32` | files, processes, sync objects, memory, registry, Winsock, NT status | Windows (links on any host) | its own shim |

```text
language + portable std
        ^
  posix <- linux / macos
  win32
        ^
hosted runtime
```

To choose the right package for the compile target from one source file, use [`std.platform`](/docs/api/std/platform) instead of importing a package unconditionally.

## Common patterns

- Check every call's result. Raw calls like `posix.close` return the C code (`0` on success).
- Close descriptors you open, or use the owning `Socket`, which does it for you.
- Keep platform code behind a small function and select it per target.

## Pitfalls

- `posix.errnoError()` and `win32.lastError()` return a bare error value. Bind it to an error union first: `const r: posix.Errno!u8 = posix.errnoError();`.
- Importing `linux` on macOS (or `macos` on Linux) type-checks against stubs but the calls cannot work there.
- A platform package being present does not mean the hosted runtime is.

Examples below are complete programs that return `42` on success.

## posix

`packages/posix` is the shared POSIX/Unix surface for Linux and macOS. It is a
thin typed façade over libc headers imported through the C frontend
(`fcntl.h`, `poll.h`, `unistd.h`, `signal.h`, `sys/wait.h`, `sched.h`, plus the
package's `posix_shim`). Public signatures expose only Ara integer, slice, and
pointer types — never `[*c]` — and every pointer/state-laundering call goes
through `trust { ... }`.

Its three leaf submodules are:

- `posix.mman` — `PROT_*`/`MAP_*`, `mmap`, `munmap`, `mprotect`, `msync`,
  `mlock`, `munlock`; failures use operation-specific `MmanError` cases
  (`MapFailed`, `ProtectFailed`, `UnmapFailed`, `SyncFailed`, `LockFailed`,
  `UnlockFailed`).
- `posix.socket` — constants, raw fd calls, and the owning typed `Socket`
  façade, including IPv4/IPv6, TCP/UDP, bind/connect/accept/send/recv,
  datagrams, timeouts, and address accessors.
- `posix.dl` — `dlopen`/`DlHandle.sym` over the host `dlfcn.h` flags.

The root also exposes `Errno`, `mapErrno`, `errnoError`, `errnoName`,
`errnoValue`, test `setErrnoForTest`, open/poll/seek/signal/mode constants,
process IDs, descriptor operations, and `sched_yield`.

**Errors and errno.** `Errno` is `NotFound`, `AccessDenied`, `AlreadyExists`,
`IsDir`, `NotDir`, `Invalid`, `Interrupted`, `WouldBlock`, or `Other`.
`errnoError` returns a bare error value, so bind it to `Errno!T` before
`catch`; `mapErrno` classifies an explicit code.

**Selected API.** `O_*` open flags, `POLL*` poll bits, `SEEK_*`, `SIG*`,
`WNOHANG`/`WUNTRACED`, and the `S_IF*`/`S_I*` mode bits; `getpid`/`getppid`/
`getuid`/`geteuid`/`getgid`/`getegid`; `fsync`, `ftruncate`, `isatty`, `close`,
`lseek`, `dup`, `dup2`, `pipe`, `unlink`, `kill`, `waitpid`, `sched_yield`.

### `posix.socket` API

`SocketError` is `Interrupted`, `WouldBlock`, `AccessDenied`, `AlreadyExists`,
`Invalid`, `ConnectionRefused`, `ConnectionReset`, `NotConnected`, `TimedOut`,
or `Other`. Raw `socket`, `listen`, `shutdown`, and `close` preserve C return
codes; the typed calls map `errno`.

| Area | Declarations |
| --- | --- |
| Constants | `AF_*`, `SOCK_*`, `SOL_SOCKET`, `SO_*`, `SHUT_*` |
| Raw calls | `socket`, `listen`, `shutdown`, `close` |
| Addresses | `IpAddr`, `Ipv6`, `SockAddr`, `address`, `address6`, `address6Scope`, `reencode` |
| Typed fd calls | `bind`, `connect`, `accept`, `send`, `sendAll`, `recv`, `sendTo`, `recvFrom`, `localAddr`, `peerAddr`, `localPort`, `setReuseAddr`, `setReadTimeout`, `setWriteTimeout` |
| Owning façade | `Socket.tcp`, `udp`, `tcp6`, `udp6`, `adopt`, `descriptor`, the same operations, idempotent `close`, `drop fn` |

`accept` and `adopt` transfer descriptor ownership. `Socket` borrows neither:
it closes the descriptor automatically and returns another owning `Socket` from
`accept`. The previous gap around bind/connect/send/recv and the macOS
main-program/global-scope loader lookup no longer applies.

### Complete example: posix core

Full program; exits `42`.

```ara
const posix = @import("posix");

fn main() u8 {
    if (posix.O_RDONLY() != 0 or posix.POLLIN() == 0) {
        return 1;
    }
    const pid = posix.getpid();
    if (pid <= 0) {
        return 2;
    }

    posix.setErrnoForTest(2);
    const result: posix.Errno!u8 = posix.errnoError();
    const mapped = result catch |err| switch (err) {
        error.NotFound => 0,
        error.AccessDenied => 3,
        error.AlreadyExists => 3,
        error.IsDir => 3,
        error.NotDir => 3,
        error.Invalid => 3,
        error.Interrupted => 3,
        error.WouldBlock => 3,
        error.Other => 3,
    };
    if (mapped != 0) {
        return mapped;
    }

    var fds: [2]i32 = [0, 0];
    if (posix.pipe(&fds) != 0) {
        return 4;
    }
    if (posix.close(fds[0]) != 0 or posix.close(fds[1]) != 0) {
        return 5;
    }
    return 42;
}
```

### Complete example: posix.mman

Full program that maps anonymous memory, writes, re-protects, and unmaps;
exits `42`.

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

### Complete example: posix.socket

Full loopback program using the owning typed API; exits `42`.

```ara
const socket = @import("posix.socket");

fn main() u8 {
    const octets: [4]u8 = [127, 0, 0, 1];
    var listener = socket.Socket.tcp() catch return 1;
    listener.bind(socket.address(octets, 0)) catch return 2;
    listener.listen(1) catch return 3;
    const port = listener.localPort() catch return 4;

    var client = socket.Socket.tcp() catch return 5;
    client.connect(socket.address(octets, port)) catch return 6;
    var server = listener.accept() catch return 7;
    _ = client.sendAll("ping") catch return 8;
    var buffer: [4]u8 = [0];
    if ((server.recv(buffer[0..]) catch return 9) != 4) return 10;
    if (buffer[0] != 112 or buffer[3] != 103) return 11;
    return 42;
}
```

The `Socket` values close at scope exit; an explicit `close` is optional and
idempotent.

### Complete example: posix.dl

Full program that opens the main program/global scope, resolves `getpid`, calls
it through the recovered C function pointer, and closes; exits `42` on Linux
and macOS.

```ara
const dl = @import("posix.dl");

fn main() u8 {
    var handle = dl.dlopen(null, false) catch return 1;
    const symbol = handle.sym("getpid") catch {
        handle.close();
        return 2;
    };
    const getpid_fn: *const export(.c) fn() i32 = @ptrCast(*const export(.c) fn() i32, symbol);
    const pid = getpid_fn();
    handle.close();
    if (pid <= 0) return 3;
    return 42;
}
```

`dlopen(null, ...)` uses the host's `RTLD_GLOBAL` value, which differs between
macOS and glibc; it is read from `dlfcn.h` rather than hard-coded. The handle
and symbol relationship is borrow-based: keep the handle open while calling
the recovered function.

## linux

`packages/linux` adds the Linux uapi and syscall surface over `posix`. The
raw x86_64 entry points are `syscall0`…`syscall6`; `syscallArch()` currently
returns `.x86_64`. aarch64 is represented in `SyscallArch` for classification,
but its different register assignment, instruction, and syscall numbers are not
implemented by these raw wrappers.

| Area | Public surface |
| --- | --- |
| Classification | `SyscallArch`, `syscallArch`, `syscallArchName`, `errnoValue`, `errnoFromRaw`, `errnoErrorFromRaw` |
| Raw calls | `syscall0`…`syscall6`, `getpid`, `brk` |
| epoll | `EpollEvent`, `epoll_create1`, `epoll_ctl`, `epoll_wait`, layout helpers, `EPOLL_*` constants |
| event/timer/signal | `eventfd`, `Timespec`, `ItimerSpec`, `itimerSpecFromNanos`, timerfd create/set/get and flags, `signalfd` and layout helper |
| inotify | init/add/remove, `IN_*` event/flag accessors, header-size helper |
| io_uring | setup/enter/register, setup/feature/opcode constants, fixed-layout `IoUringParams`/SQE/CQE mirrors with encode/decode helpers |
| other | `statx` result accessors, `prctlSetName`/`prctlGetName`, `prctl`, `PR_*`, pidfd constants/wrappers, and x86_64 `SYS_*` values |

The package translates the relevant Linux uapi headers and uses cross-host
`c/stubs` only to keep non-Linux type-checking deterministic. Every descriptor
returned by epoll, eventfd, timerfd, signalfd, inotify, io_uring, and pidfd is
caller-owned and must be released with `posix.close`.

### Complete example: raw syscall and uapi constants

This sample is Linux-only: it reads Linux uapi constants and calls through the
raw syscall layer, so it cannot execute on a macOS or Windows host.

```ara
const linux = @import("linux");

fn main() u8 {
    const pid = linux.getpid();
    if (pid == 0) {
        return 1;
    }
    if (linux.EPOLL_CTL_ADD() != 1) {
        return 2;
    }
    if (linux.EPOLLIN() == 0 or linux.IORING_SETUP_IOPOLL() == 0) {
        return 3;
    }
    if (linux.epollEventSize() == 0) {
        return 4;
    }
    return 42;
}
```

## macos

`packages/macos` is a root plus eight Darwin service leaves. The root is
stateless and imports `posix`; callers still need the Unix layer for common
descriptor operations.

| Leaf | Main declarations |
| --- | --- |
| root `macos` | kqueue `EV_*`/`EVFILT_*`/`NOTE_*`, `Kevent`, `kqueue`, `keventWait`, `procPidPath`, `procName`, `executablePath` |
| `macos.mach` | `TimebaseInfo`, absolute/continuous ticks, `timebaseInfo`, tick↔nanosecond conversion, `absoluteNanos` |
| `macos.sysctl` | `SysctlError`, MIB/name constants, byte/`u32`/`u64`/string `sysctl` reads |
| `macos.notify` | Darwin notification-center status constants and post/register/check/state/cancel/token calls |
| `macos.lock` | `UnfairLock` with `init`, `lock`, `tryLock`, `unlock` |
| `macos.pthread` | raw `Mutex.init/lock/unlock/destroy` and `self` thread identity |
| `macos.dispatch` | queue priorities/time, `Queue` retain/release/async/sync, `Semaphore`, global/main/created queues and semaphores |
| `macos.cf` | manually closed `CoreFoundation` dynamically loaded through `posix.dl`, UTF-8 string encoding, and `utf8CharCount` |
| root process probes | `procPidPath`, `procName`, `executablePath` remain in `macos` itself |

`keventWait` submits `[]const Kevent` changes and fills `[]Kevent` events;
`keventLayoutMatches()` guards the fixed-layout slice cast. `kqueue()` returns
an owned descriptor released with `posix.close`. The former “only kqueue is
wrapped” limitation is no longer accurate.

### Complete example: create and close a kqueue

Full program; exits `42`.

```ara
const posix = @import("posix");
const macos = @import("macos");

fn main() u8 {
    if (macos.EV_ADD() != 1 or macos.EV_DELETE() != 2) {
        return 1;
    }
    if (macos.EVFILT_READ() != -1 or macos.EVFILT_WRITE() != -2) {
        return 2;
    }
    if (macos.keventSize() == 0) {
        return 3;
    }
    const queue = macos.kqueue();
    if (queue < 0) {
        return 4;
    }
    if (posix.close(queue) != 0) {
        return 5;
    }
    return 42;
}
```

## win32

<Status id="target.windows-x86_64-gnu" />

`packages/win32` binds the Win32/NT surface the hosted runtime expects, as
typed wrappers over SDK-shaped headers with `trust { ... }` at the C boundary.
It is layered as a root plus submodules:

- **root** (`win32`) — `Handle` (drop-managed owning/borrowed),
  `createFileW`/`closeHandle`, the `Win32Error` classification +
  `mapLastError`, `HRESULT` predicates, BMP UTF-8↔UTF-16 helpers, and the
  file-access/creation/share/seek constants.
- **`win32.file`** — `readFile`/`writeFile`, `setFilePointer`, `getFileSize`,
  `flush`, `deleteFileW`/`moveFileW`, and the borrowed standard handles.
- **`win32.process`** — current ids and pseudo-handles, `openProcess`,
  `terminateProcess`, `exitCode`, `exitProcess`.
- **`win32.sync`** — `waitForSingleObject` and the `Event`/`Mutex`/`Semaphore`
  kernel objects as drop-managed resources.
- **`win32.mem`** — `VirtualMemory` (`VirtualAlloc`/`VirtualFree`/
  `VirtualProtect`), page facts, and the process heap.
- **`win32.time`** — tick count, performance counter, `FILETIME` wall clock,
  `Sleep`, and pure FILETIME↔Unix conversions.
- **`win32.registry`** — `Key` (`RegOpenKeyExW`/`RegCreateKeyExW`), typed
  `REG_SZ`/`REG_DWORD` query/set/delete, `RegCloseKey`.
- **`win32.environment`** — the registry-free configuration path: environment
  variables, current directory, module path.
- **`win32.socket`** — `startup`/`cleanup`, `SockAddr`/`IpAddr`, and the
  owning `Socket` with `bind`/`connect`/`listen`/`accept`/`send`/`recv`.
- **`win32.nt`** — `NTSTATUS` severity predicates and
  `RtlNtStatusToDosError`.
- **`win32.dl`** — drop-managed `DlHandle` backed by `LoadLibraryA`.

**Ownership.** `createFileW`, `openProcess`, the sync constructors,
`VirtualMemory.reserve`, `Key`, `Socket`, and `DlHandle` are drop-managed
resources with idempotent close/release paths. Root `Handle` is
`@(resource)`, so discarding a constructor result is a compile error. The
UTF-8/UTF-16 helpers and error mapping own nothing.

The complete `Win32Error` set is `Failed`, `NotFound`, `PathNotFound`,
`AccessDenied`, `AlreadyExists`, `InvalidParameter`, `InvalidHandle`,
`OutOfMemory`, `InvalidData`, `MoreData`, `NoMoreItems`, `InsufficientBuffer`,
`BrokenPipe`, `PipeBusy`, `TimedOut`, and `NotSupported`. `mapLastError` and
`lastError` return bare error values; bind them to `Win32Error!T` before
`catch`. `formatMessageW`/`formatLastErrorMessage` return UTF-16 system text
into caller storage.

**Host fallback and target status.** The package links on Linux/macOS through
`win32_shim` fallbacks: kernel calls return the documented `error.Failed`,
`null`, or `0` failure, while pure helpers execute. The current capability
registry advertises the Windows x86_64 GNU target as **experimental** for C
source compilation/platform packages and gates it with `test-e2e`; its Wine
round-trip is part of that package gate. The **hosted App/runtime** remains off
that target, and no native Windows runner validates the hosted runtime. This is
the distinction to preserve: the platform package is no longer rejected as an
unadvertised target, but it does not imply a validated hosted application.

### Complete example: helpers and error mapping

Full program that runs on every host (the kernel call path is exercised through
the documented failure mode); exits `42`.

```ara
const win32 = @import("win32");

fn main() u8 {
    if (!win32.succeeded(0) or !win32.failed(-1)) {
        return 1;
    }
    if (win32.GENERIC_READ() != 0x80000000) {
        return 2;
    }

    var wide: [16]u16 = [0];
    const written = win32.utf8ToUtf16("Hi", wide[0..]) orelse return 3;
    if (written != 2 or wide[0] != 72 or wide[1] != 105) {
        return 4;
    }
    var back: [16]u8 = [0];
    const read_back = win32.utf16ToUtf8(wide[0..written], back[0..]) orelse return 5;
    if (read_back != 2 or back[0] != 72 or back[1] != 105) {
        return 6;
    }

    win32.setLastErrorForTest(2);
    const result: win32.Win32Error!u8 = win32.lastError();
    const mapped = result catch |err| switch (err) {
        error.NotFound => 0,
        else => 7,
    };
    if (mapped != 0) {
        return mapped;
    }
    return 42;
}
```

### Complete example: win32.time

Full program; the pure conversions run on any host and exit `42`.

```ara
const time = @import("win32.time");

fn main() u8 {
    const ft = time.fileTimeFromUnixNanos(0);
    if (ft != time.FILETIME_UNIX_EPOCH) {
        return 1;
    }
    if (time.unixNanosFromFileTime(ft) != 0) {
        return 2;
    }
    return 42;
}
```

### Complete example: win32.dl

Full program; on Windows it loads `kernel32.dll`, and on other hosts it accepts
the shim's controlled `error.OpenFailed`. Exits `42` either way.

```ara
const dl = @import("win32.dl");

fn main() u8 {
    var handle = dl.dlopen("kernel32.dll") catch {
        // Non-Windows hosts: the shim intentionally fails.
        return 42;
    };
    const symbol = handle.sym("GetCurrentProcessId") catch {
        handle.close();
        return 1;
    };
    if (@intFromPtr(symbol) == 0) {
        handle.close();
        return 2;
    }
    handle.close();
    return 42;
}
```

## Full API

[posix](/docs/api/generated/packages/posix), [linux](/docs/api/generated/packages/linux), [macos](/docs/api/generated/packages/macos), [win32](/docs/api/generated/packages/win32).

Related: [Packages overview](/docs/api/packages), [Platform detection](/docs/api/std/platform), [Runtime](/docs/api/runtime).
