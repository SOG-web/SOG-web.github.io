---
title: "linux"
description: "Generated API reference for linux."
sidebar:
  label: "linux"
---

# API Reference: `linux`

Source: `linux/src/lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Linux platform package — syscall and uapi extensions over `posix`.

Import as `const linux = @import("linux");`. This module provides the raw
`syscall0`..`syscall6` entry points and the Linux surface the hosted runtime
and the Io backends build on: epoll, eventfd, timerfd, signalfd, inotify,
the `io_uring` header, `statx`, `prctl`, and `pidfd`. The constants and
structure layouts are translated from the Linux uapi headers
(`sys/epoll.h`, `sys/eventfd.h`, `sys/timerfd.h`, `sys/signalfd.h`,
`sys/inotify.h`, `linux/io_uring.h`, `linux/prctl.h`, `linux/stat.h`).

## Architecture notes

The syscall ABI differs between the two Linux architectures Ara advertises:

- **x86_64** (the validated target): the syscall number goes in `rax`, the
first six arguments in `rdi`, `rsi`, `rdx`, `r10`, `r8`, `r9`, and the
`syscall` instruction is used. This module's `SYS_*` constants and every
wrapper are x86_64.
- **aarch64**: the number goes in `x8`, the arguments in `x0`..`x5`, and the
instruction is `svc #0`. Every `SYS_*` number is also different — for
example `epoll_create1` is `20` (not `291`), `getpid` is `172` (not `39`),
and there is no `epoll_wait` (the generic `epoll_pwait` is `22`). aarch64
support is gated on the compiler advertising that target; this
package currently reports `syscallArch() == .x86_64` and is validated on
x86_64 Linux only.

## C boundary

`syscall0`..`syscall6` inline the `syscall` instruction under
`... asm(...)`; the uapi constants come from the C frontend and
are truncated into Ara types. The typed wrappers decode the raw negative
kernel return with `errnoFromRaw`/`errnoErrorFromRaw` (the `posix.Errno`
classification). Public signatures expose no `[*c]`.

## Ownership

The module is stateless. File descriptors returned by `epoll_create1`,
`eventfd`, `timerfd_create`, `signalfd`, `inotify_init1`, `io_uring_setup`,
and `pidfd_open` are caller-owned and released with `posix.close`.

Example (Linux-only; the matching repo fixtures are
`tests/bootstrap/linux_uapi`, which runs on any host against the bundled
fallbacks, and `tests/bootstrap/linux_syscall`, which executes on Linux CI):

```ara
const linux = @import("linux");

fn main() u8 {
const pid = linux.getpid();
if (pid == 0) {
return 1;
}
if (linux.EPOLL_CTL_ADD() != 1 or linux.TFD_CLOEXEC() != 524288) {
return 2;
}
if (linux.STATX_SIZE() != 512 or linux.PR_SET_NAME() != 15) {
return 3;
}
if (linux.epollEventSize() == 0 or linux.ioUringParamsSize() == 0) {
return 4;
}
return 42;
}
```

---

## Structs

### `const EpollEvent = struct`

An Ara-native mirror of the packed C `struct epoll_event` (12 bytes, align 1
on x86_64). `packed struct` has real C packed layout, so this is a
typed record with `events` at offset 0 and `data` at offset 4 rather than a
12-byte image; `epollEventLayoutMatches` proves size and alignment before a
slice is handed to the kernel.


**Fields:**

- `events`
- `data`

**Methods:**

- `fn init(...)`

  Build an event from an `EPOLL*` mask and the opaque `data` cookie.


### `const Timespec = struct`

The Linux `struct timespec` (64-bit `time_t`).


**Fields:**

- `sec`
- `nsec`

### `const ItimerSpec = struct`

The Linux `struct itimerspec` used by `timerfd_settime`/`timerfd_gettime`.


**Fields:**

- `interval`
- `value`

### `const IoUringSqOff = struct`

The kernel `struct io_uring_sq_off`: byte offsets of the submission-ring
fields inside the SQ mmap region (40 bytes).


**Fields:**

- `head`
- `tail`
- `ring_mask`
- `ring_entries`
- `flags`
- `dropped`
- `array`
- `resv1`
- `resv2`

### `const IoUringCqOff = struct`

The kernel `struct io_uring_cq_off`: byte offsets of the completion-ring
fields inside the CQ mmap region (40 bytes).


**Fields:**

- `head`
- `tail`
- `ring_mask`
- `ring_entries`
- `overflow`
- `cqes`
- `flags`
- `resv1`
- `resv2`

### `const IoUringParams = struct`

The kernel `struct io_uring_params` (120 bytes, fixed ABI layout).
Decode a setup result buffer with `ioUringParamsDecode`.


**Fields:**

- `sq_entries`
- `cq_entries`
- `flags`
- `sq_thread_cpu`
- `sq_thread_idle`
- `features`
- `wq_fd`
- `resv`
- `sq_off`
- `cq_off`

### `const IoUringSqe = struct`

The kernel `struct io_uring_sqe` as a flat, 64-byte image mirror.
The C record overlays anonymous unions at `off`/`addr`/`op_flags`; those
are named here as the common (read/write) spelling, and `op_flags` carries
the 32-bit operation-specific word (`rw_flags`, `fsync_flags`,
`accept_flags`, `cancel_flags`, `open_flags`, …). With
`IORING_SETUP_SQE128` the entry is 128 bytes and the extra 64 bytes follow
the 64-byte prefix encoded here.


**Fields:**

- `opcode`
- `flags`
- `ioprio`
- `fd`
- `off`
- `addr`
- `len`
- `op_flags`
- `user_data`
- `buf_index`
- `personality`
- `rsrc`
- `pad`

**Methods:**

- `fn initNop(...)`

  A zero-filled entry carrying `IORING_OP_NOP` and `user_data`.


### `const IoUringCqe = struct`

The kernel `struct io_uring_cqe` (16 bytes; 32 with `IORING_SETUP_CQE32`,
where the extra word follows `flags`).


**Fields:**

- `user_data`
- `res`
- `flags`

### `const IoUringSetup = struct`

`io_uring_setup(2)` + `ioUringParamsDecode` in one call. Returns
`{ fd = ring fd, params = decoded record }` — the caller owns the fd and
releases it with `close`/`posix.close` — or a negative error code
(`-22` when `params` is shorter than 120 bytes).


**Fields:**

- `fd`
- `params`

## Functions

### `fn syscallArchName(`arch`)`

Case name of the active syscall ABI for diagnostics.


### `fn syscallArch(``)`

The syscall ABI the active target uses. Takes no arguments; currently
always `.x86_64` (aarch64 Linux is not an advertised target).


### `fn errnoValue(``)`

Shared errno peek, forwarded from `posix` (also available as
`posix.errnoValue`). Takes no arguments; returns the thread's current
`errno` integer.


### `fn errnoFromRaw(`result`)`

Classify a raw syscall return value. Raw `syscall` returns `-errno` in the
kernel ABI, so a negative `result` yields the positive `errno` code and a
non-negative `result` yields `0` (success).


### `fn errnoErrorFromRaw(`result`)`

Map a raw syscall return value through the shared `posix.Errno`
classification (see `posix.mapErrno`). Returns a bare error value, so bind
it to an error-union type before `catch`.


### `fn syscall0(`number`)`

x86_64 Linux `syscall` with no arguments. `number` is the syscall NR in
`rax`; the raw kernel return value (`rax`) is returned (negative error
codes are not translated). Runs under `trust { asm(...) }`.


### `fn syscall1(`number, arg0`)`

`syscall` with one argument (`number` in `rax`, `arg0` in `rdi`). Returns
the raw `rax`. Runs under `trust { asm(...) }`.


### `fn syscall2(`number, arg0, arg1`)`

`syscall` with two arguments (plus `rdi`, `rsi`). Returns the raw `rax`.


### `fn syscall3(`number, arg0, arg1, arg2`)`

`syscall` with three arguments (plus `rdx`). Returns the raw `rax`.


### `fn syscall4(`number, arg0, arg1, arg2, arg3`)`

`syscall` with four arguments (plus `r10`). Returns the raw `rax`.


### `fn syscall5(`number, arg0, arg1, arg2, arg3, arg4`)`

`syscall` with five arguments (plus `r8`). Returns the raw `rax`.


### `fn syscall6(`number, arg0, arg1, arg2, arg3, arg4, arg5`)`

`syscall` with six arguments (plus `r9`). Returns the raw `rax`.


### `fn getpid(``)`

`SYS_getpid` (39) via raw syscall; takes no arguments and returns the
caller's pid in `rax`. (For the libc `getpid(2)` use `posix.getpid`.)


### `fn brk(`end`)`

`brk(2)` via raw syscall: set the program break to `end` and return the
resulting break.

- `brk(0)` is a pure query: it returns the current program break without
changing it.
- A non-zero `end` requests the new break. The kernel never shrinks below
the minimum, so the returned value equals `end` on success and the
unchanged current break when the request is refused (typically out of
memory). Callers compare the result with `end` to detect refusal.

The return is the raw `rax` (a user-space address, never a negative error
code), so no `errno` decoding applies. This is the primitive
`std.mem.brk.BrkAllocator` uses; it assumes exclusive ownership of the
program break (a single-threaded program that does not share the break with
a C allocator). x86_64-validated; see the module preamble for the aarch64
number.


### `fn epoll_create1(`flags`)`

`epoll_create1(2)` via raw syscall. `flags` (by value) is
`EPOLL_CLOEXEC` or `0`; returns a caller-owned epoll fd, or a negative
value on error. Release with `posix.close`.


### `fn epollEventSize(``)`

Size in bytes of the translated `epoll_event` struct. A layout smoke test
for the C frontend; returns no error.


### `fn epollEventLayoutMatches(``)`

Whether the Ara-native `EpollEvent` mirror has the same size and alignment
as the C `epoll_event` (the element stride used by `epoll_wait`).


### `fn epoll_ctl(`epfd, op, fd, events, data`)`

`epoll_ctl(2)` via raw syscall.

- `epfd` (by value): an epoll fd from `epoll_create1`.
- `op` (by value): `EPOLL_CTL_ADD`/`_DEL`/`_MOD`.
- `fd` (by value): the target descriptor.
- `events`/`data` (by value): the `EPOLL*` mask and opaque cookie.

Returns `0` on success or a negative error code (decode with
`errnoFromRaw`).


### `fn epoll_wait(`epfd, events, timeout_ms`)`

`epoll_wait(2)` via raw syscall.

- `epfd` (by value): an epoll fd.
- `events` (borrowed `[]EpollEvent`): receives the ready events (must be
non-empty).
- `timeout_ms` (by value): wait bound in milliseconds; `0` polls and a
negative value blocks.

Returns the number of ready events or a negative error code.


### `fn EPOLL_CTL_ADD(``)`

`epoll_ctl(2)` operation codes from `sys/epoll.h`. Pass to `epoll_ctl`.

Add a target fd.


### `fn EPOLL_CTL_DEL(``)`

Remove a target fd.


### `fn EPOLL_CTL_MOD(``)`

Modify a target fd's registration.


### `fn EPOLLIN(``)`

`epoll` event bits from `sys/epoll.h`. Combine with bitwise-or in the
`events` field.

Data available to read.


### `fn EPOLLPRI(``)`

Priority data available to read.


### `fn EPOLLOUT(``)`

Writing is possible.


### `fn EPOLLERR(``)`

An error condition occurred.


### `fn EPOLLHUP(``)`

The peer hung up.


### `fn EPOLLNVAL(``)`

The fd was not open.


### `fn EPOLLRDHUP(``)`

The peer closed its end of the stream (half-close).


### `fn EPOLLONESHOT(``)`

Report the event once, then disable the registration.


### `fn EPOLLET(``)`

Edge-triggered mode.


### `fn EPOLLEXCLUSIVE(``)`

Wake any exclusive waiters when an event is ready.


### `fn EPOLL_CLOEXEC(``)`

`epoll_create1` flag: set close-on-exec.


### `fn eventfd(`initval, flags`)`

`eventfd(2)` via raw syscall. `initval` is the initial counter and `flags`
is `EFD_CLOEXEC`/`EFD_NONBLOCK` or their bitwise-or; returns a caller-owned
fd, or a negative value on error.


### `fn EFD_CLOEXEC(``)`

`eventfd` flags from `sys/eventfd.h`.

Set close-on-exec.


### `fn EFD_NONBLOCK(``)`

Non-blocking mode.


### `fn EFD_SEMAPHORE(``)`

Semaphore semantics instead of a counter.


### `fn itimerSpecFromNanos(`interval_ns, value_ns`)`

Build an `ItimerSpec` from a nanosecond interval and initial expiration.


### `fn timerfd_create(`clockid, flags`)`

`timerfd_create(2)` via raw syscall. `clockid` selects the clock and
`flags` is `TFD_CLOEXEC`/`TFD_NONBLOCK` or their bitwise-or; returns a
caller-owned fd, or a negative value on error.


### `fn timerfd_settime(`fd, flags, interval_ns, value_ns`)`

`timerfd_settime(2)` via raw syscall.

- `fd` (by value): a timerfd from `timerfd_create`.
- `flags` (by value): `TFD_TIMER_ABSTIME`/`TFD_TIMER_CANCEL_ON_SET` or `0`.
- `interval_ns`/`value_ns` (by value): interval and initial expiration in
nanoseconds.

Returns `0` or a negative error code.


### `fn timerfd_gettime(`fd, out`)`

`timerfd_gettime(2)` via raw syscall: fill `out` with the timer's current
interval and remaining time. Returns `0` or a negative error code.


### `fn TFD_CLOEXEC(``)`

`timerfd` flags from `sys/timerfd.h`.

Set close-on-exec.


### `fn TFD_NONBLOCK(``)`

Non-blocking mode.


### `fn TFD_TIMER_ABSTIME(``)`

Interpret expiration values as absolute times.


### `fn TFD_TIMER_CANCEL_ON_SET(``)`

Cancel the timer if the realtime clock is set.


### `fn itimerSpecSize(``)`

Size in bytes of the translated `itimerspec` struct. A layout smoke test
for the C frontend.


### `fn itimerSpecLayoutMatches(``)`

Whether the Ara-native `ItimerSpec` mirror matches the C `itimerspec`.


### `fn signalfd(`fd, mask, flags`)`

`signalfd(2)` (the `signalfd4` syscall) via raw syscall.

- `fd` (by value): `-1` to create a new descriptor, or an existing
signalfd to update its mask.
- `mask` (by value): the 64-bit signal mask (the kernel `sigset_t`).
- `flags` (by value): `SFD_CLOEXEC`/`SFD_NONBLOCK` or `0`.

Returns a caller-owned fd or a negative error code. `mask` is passed by
pointer internally, so no `[*c]` is exposed.


### `fn SFD_CLOEXEC(``)`

`signalfd` flags from `sys/signalfd.h`.

Set close-on-exec.


### `fn SFD_NONBLOCK(``)`

Non-blocking mode.


### `fn signalfdSiginfoSize(``)`

Size in bytes of the kernel `struct signalfd_siginfo` record read back from
a signalfd.


### `fn inotify_init1(`flags`)`

`inotify_init1(2)` via raw syscall. `flags` is `IN_CLOEXEC`/`IN_NONBLOCK` or
`0`; returns a caller-owned fd or a negative error code.


### `fn inotify_add_watch(`fd, path, mask`)`

`inotify_add_watch(2)` via raw syscall: add or modify a watch on `path`
(NUL-terminated) with `mask` (`IN_*`). Returns a watch descriptor or a
negative error code.


### `fn inotify_rm_watch(`fd, wd`)`

`inotify_rm_watch(2)` via raw syscall: remove watch `wd` from `fd`. Returns
`0` or a negative error code.


### `fn IN_CLOEXEC(``)`

`inotify` flags from `sys/inotify.h`.

Set close-on-exec.


### `fn IN_NONBLOCK(``)`

Non-blocking mode.


### `fn IN_ACCESS(``)`

A file was accessed.


### `fn IN_MODIFY(``)`

A file was modified.


### `fn IN_ATTRIB(``)`

Metadata changed.


### `fn IN_CLOSE_WRITE(``)`

A writable file was closed.


### `fn IN_CLOSE_NOWRITE(``)`

An unwritable file was closed.


### `fn IN_OPEN(``)`

A file was opened.


### `fn IN_MOVED_FROM(``)`

A file was moved from a watched directory.


### `fn IN_MOVED_TO(``)`

A file was moved to a watched directory.


### `fn IN_CREATE(``)`

A subfile was created.


### `fn IN_DELETE(``)`

A subfile was deleted.


### `fn IN_DELETE_SELF(``)`

The watched file itself was deleted.


### `fn IN_MOVE_SELF(``)`

The watched file itself was moved.


### `fn IN_ONLYDIR(``)`

Watch only a directory.


### `fn IN_DONT_FOLLOW(``)`

Do not follow a symlink.


### `fn IN_EXCL_UNLINK(``)`

Exclude events on unlinked objects.


### `fn IN_MASK_ADD(``)`

Add to (rather than replace) an existing watch mask.


### `fn IN_ISDIR(``)`

The event subject was a directory.


### `fn IN_ONESHOT(``)`

Send at most one event.


### `fn IN_Q_OVERFLOW(``)`

The event queue overflowed.


### `fn IN_IGNORED(``)`

The watch was removed by the kernel.


### `fn IN_ALL_EVENTS(``)`

`IN_ALL_EVENTS`: every event bit. Computed here from the individual bits so
the value is available even though the C header spells it as a composed
macro the translator does not fold.


### `fn inotifyEventHeaderSize(``)`

Size in bytes of the fixed part of `struct inotify_event`; the variable
name follows immediately after it.


### `fn io_uring_setup(`entries, params`)`

`io_uring_setup(2)` via raw syscall.

- `entries` (by value): the requested submission-queue size.
- `params` (borrowed `[]u8`): at least `ioUringParamsSize()` bytes for the
kernel `struct io_uring_params`.

Returns a caller-owned ring fd or a negative error code.


### `fn io_uring_enter(`fd, to_submit, min_complete, flags`)`

`io_uring_enter(2)` via raw syscall.

- `fd` (by value): a ring fd from `io_uring_setup`.
- `to_submit`/`min_complete`/`flags` (by value): submission count, wait
target, and `IORING_ENTER_*` flags.

Returns the number of completions consumed or a negative error code.


### `fn io_uring_register(`fd, opcode, arg, nr_args`)`

`io_uring_register(2)` via raw syscall.

- `fd` (by value): a ring fd.
- `opcode` (by value): an `IORING_REGISTER_*`/`IORING_UNREGISTER_*` code.
- `arg` (by value): the caller's argument (typically a buffer address).
- `nr_args` (by value): the number of elements.

Returns `0` or a negative error code.


### `fn IORING_SETUP_IOPOLL(``)`

`io_uring` setup flags from `linux/io_uring.h`. Combine with bitwise-or.

Use polled I/O.


### `fn IORING_SETUP_SQPOLL(``)`

Use a kernel submission-queue polling thread.


### `fn IORING_SETUP_SQ_AFF(``)`

Bind the submission-queue polling thread to a CPU.


### `fn IORING_SETUP_CQSIZE(``)`

Let the application size the completion queue.


### `fn IORING_SETUP_CLAMP(``)`

Clamp the ring sizes to the kernel maximum.


### `fn IORING_SETUP_ATTACH_WQ(``)`

Attach to an existing worker queue.


### `fn IORING_SETUP_R_DISABLED(``)`

Start with the ring disabled.


### `fn IORING_SETUP_SUBMIT_ALL(``)`

Continue submitting after an error.


### `fn IORING_SETUP_COOP_TASKRUN(``)`

Cooperative task-run mode.


### `fn IORING_SETUP_TASKRUN_FLAG(``)`

Defer task-run notifications.


### `fn IORING_SETUP_SQE128(``)`

128-byte submission-queue entries.


### `fn IORING_SETUP_CQE32(``)`

32-byte completion-queue entries.


### `fn IORING_ENTER_GETEVENTS(``)`

`io_uring_enter` flags from `linux/io_uring.h`.

Wait for at least `min_complete` completions.


### `fn IORING_ENTER_SQ_WAKEUP(``)`

Wake the submission-queue polling thread.


### `fn IORING_ENTER_EXT_ARG(``)`

Use the extended argument form.


### `fn IORING_FEAT_SINGLE_MMAP(``)`

`io_uring` registered-feature bits from `linux/io_uring.h`.

A single mmap covers both rings.


### `fn IORING_FEAT_NODROP(``)`

The kernel never drops completions.


### `fn IORING_FEAT_SUBMIT_STABLE(``)`

Submission data is stable while an entry is queued.


### `fn IORING_FEAT_RW_CUR_POS(``)`

The kernel tracks the file position for read/write.


### `fn IORING_FEAT_FAST_POLL(``)`

Fast poll support.


### `fn IORING_FEAT_SQPOLL_NONFIXED(``)`

The sqpoll thread may run without a fixed file table.


### `fn IORING_REGISTER_BUFFERS(``)`

`io_uring_register` opcodes from `linux/io_uring.h`.

Register the fixed buffers.


### `fn IORING_UNREGISTER_BUFFERS(``)`

Unregister the fixed buffers.


### `fn IORING_REGISTER_FILES(``)`

Register the fixed files.


### `fn IORING_UNREGISTER_FILES(``)`

Unregister the fixed files.


### `fn IORING_REGISTER_EVENTFD(``)`

Register the async completion eventfd.


### `fn IORING_UNREGISTER_EVENTFD(``)`

Unregister the async completion eventfd.


### `fn IORING_REGISTER_FILES_UPDATE(``)`

Update a subset of the fixed files.


### `fn IORING_OP_NOP(``)`

`io_uring` submission opcodes from `linux/io_uring.h` (a stable subset).

No operation.


### `fn IORING_OP_READV(``)`

Vectored read.


### `fn IORING_OP_WRITEV(``)`

Vectored write.


### `fn IORING_OP_FSYNC(``)`

`fsync`/`fdatasync`.


### `fn IORING_OP_READ_FIXED(``)`

Read from a fixed buffer.


### `fn IORING_OP_WRITE_FIXED(``)`

Write to a fixed buffer.


### `fn IORING_OP_POLL_ADD(``)`

Add a poll request.


### `fn IORING_OP_POLL_REMOVE(``)`

Remove a poll request.


### `fn IORING_OP_SYNC_FILE_RANGE(``)`

Sync a file range.


### `fn IORING_OP_SENDMSG(``)`

Send a message on a socket.


### `fn IORING_OP_RECVMSG(``)`

Receive a message on a socket.


### `fn IORING_OP_TIMEOUT(``)`

Arm a timeout.


### `fn IORING_OP_TIMEOUT_REMOVE(``)`

Cancel a timeout.


### `fn IORING_OP_ACCEPT(``)`

Accept a connection.


### `fn IORING_OP_ASYNC_CANCEL(``)`

Cancel an in-flight request.


### `fn IORING_OP_LINK_TIMEOUT(``)`

Attach a timeout to a linked request.


### `fn IORING_OP_CONNECT(``)`

Connect a socket.


### `fn IORING_OP_FALLOCATE(``)`

Fallocate a file range.


### `fn IORING_OP_OPENAT(``)`

Open a file.


### `fn IORING_OP_CLOSE(``)`

Close a file.


### `fn IORING_OP_FILES_UPDATE(``)`

Update the fixed-file table (`IORING_OP_FILES_UPDATE`).


### `fn IORING_OP_STATX(``)`

`statx` a path.


### `fn IORING_OP_READ(``)`

Non-vectored read.


### `fn IORING_OP_WRITE(``)`

Non-vectored write.


### `fn ioUringParamsSize(``)`

Size in bytes of the kernel `struct io_uring_params`.


### `fn ioUringSqeSize(``)`

Size in bytes of a submission-queue entry (64, or 128 with
`IORING_SETUP_SQE128`).


### `fn ioUringCqeSize(``)`

Size in bytes of a completion-queue entry (16, or 32 with
`IORING_SETUP_CQE32`).


### `fn u32LeAt(`bytes, at`)`

### `fn u64LeAt(`bytes, at`)`

### `fn writeU32LeAt(`bytes, at, value`)`

### `fn writeU64LeAt(`bytes, at, value`)`

### `fn IO_URING_PARAMS_SQ_ENTRIES_OFFSET(``)`

Byte offset of `sq_entries` in `struct io_uring_params` (kernel ABI).


### `fn IO_URING_PARAMS_CQ_ENTRIES_OFFSET(``)`

Byte offset of `cq_entries` (kernel ABI).


### `fn IO_URING_PARAMS_FLAGS_OFFSET(``)`

Byte offset of the setup `flags` echo (kernel ABI).


### `fn IO_URING_PARAMS_FEATURES_OFFSET(``)`

Byte offset of `features` (kernel ABI).


### `fn IO_URING_PARAMS_SQ_OFF_OFFSET(``)`

Byte offset of the `sq_off` ring-offset record (kernel ABI).


### `fn IO_URING_PARAMS_CQ_OFF_OFFSET(``)`

Byte offset of the `cq_off` ring-offset record (kernel ABI).


### `fn ioUringParamsLayoutMatches(``)`

Whether the Ara mirrors have the kernel ABI sizes (`ioUringParamsSize()`
stays `120` through the C frontend on every host).


### `fn ioUringParamsDecode(`bytes`)`

Decode a `struct io_uring_params` image written by `io_uring_setup`.
Returns `null` when `bytes` is shorter than the 120-byte record.


### `fn ioUringParamsEncode(`params, bytes`)`

Encode `params` into a 120-byte kernel image. Returns `false` (writing
nothing) when `bytes` is too short.


### `fn ioUringSqeLayoutMatches(``)`

Whether the Ara SQE mirror has the kernel's 64-byte layout.


### `fn ioUringSqeEncode(`sqe, bytes`)`

Encode `sqe` into its 64-byte kernel image (`bytes` must hold 64 bytes).


### `fn ioUringSqeDecode(`bytes`)`

Decode a 64-byte SQE image (for example one read back out of the mmap'd
submission ring). Returns `null` when `bytes` is shorter than 64.


### `fn ioUringCqeLayoutMatches(``)`

Whether the Ara CQE mirror matches the translated C record size.


### `fn ioUringCqeDecode(`bytes`)`

Decode one completion entry from the CQ mmap region (`bytes` must hold at
least 16 bytes). Returns `null` otherwise.


### `fn io_uring_setup_decoded(`entries, params`)`

### `fn statx(`dirfd, path, flags, mask, out`)`

`statx(2)` via raw syscall.

- `dirfd` (by value): a directory fd or `AT_FDCWD`.
- `path` (borrowed `[:0]const u8`): the NUL-terminated path.
- `flags` (by value): `AT_*` flags (see `posix`).
- `mask` (by value): the requested `STATX_*` fields.
- `out` (borrowed `[]u8`): at least `statxSize()` bytes for the result.

Returns `0` or a negative error code (`-22` when `out` is too small).


### `fn statxSize(``)`

Size in bytes of the kernel `struct statx`.


### `fn STATX_TYPE(``)`

`STATX_*` request/result bits from `linux/stat.h`.

The file type was requested/returned in `stx_mode`.


### `fn STATX_MODE(``)`

The permission mode was requested/returned.


### `fn STATX_NLINK(``)`

The link count was requested/returned.


### `fn STATX_UID(``)`

The owner uid was requested/returned.


### `fn STATX_GID(``)`

The owner gid was requested/returned.


### `fn STATX_ATIME(``)`

The access time was requested/returned.


### `fn STATX_MTIME(``)`

The modification time was requested/returned.


### `fn STATX_CTIME(``)`

The change time was requested/returned.


### `fn STATX_INO(``)`

The inode number was requested/returned.


### `fn STATX_SIZE(``)`

The file size was requested/returned.


### `fn STATX_BLOCKS(``)`

The block count was requested/returned.


### `fn STATX_BASIC_STATS(``)`

The basic `stat` fields.


### `fn STATX_BTIME(``)`

The birth time was requested/returned.


### `fn STATX_MNT_ID(``)`

The mount id was returned.


### `fn STATX_DIOALIGN(``)`

The direct-I/O alignment fields were requested/returned.


### `fn statxMask(`result`)`

Read the `stx_mask` field from a `statx()` result buffer.


### `fn statxMode(`result`)`

Read the `stx_mode` field (file type and permissions) from a `statx()`
result buffer.


### `fn statxSizeOf(`result`)`

Read the `stx_size` field from a `statx()` result buffer.


### `fn statxIno(`result`)`

Read the `stx_ino` field from a `statx()` result buffer.


### `fn prctl(`op, arg2, arg3, arg4, arg5`)`

`prctl(2)` via raw syscall. `op` (by value) selects the command and
`arg2`..`arg5` are the command-specific arguments. Returns the raw `rax`
(decode errors with `errnoFromRaw`).


### `fn prctlSetName(`name`)`

`PR_SET_NAME`: set the calling thread's name from `name` (NUL-terminated,
at most 15 bytes plus the NUL). Returns `0` or a negative error code.


### `fn prctlGetName(`out`)`

`PR_GET_NAME`: write the calling thread's name into `out` (up to 16 bytes,
NUL-terminated). Returns `0` or a negative error code.


### `fn PR_SET_PDEATHSIG(``)`

`prctl` command codes from `linux/prctl.h` (a stable subset).

Set the parent-death signal.


### `fn PR_GET_PDEATHSIG(``)`

Get the parent-death signal.


### `fn PR_GET_DUMPABLE(``)`

Report the dumpable state.


### `fn PR_SET_DUMPABLE(``)`

Set the dumpable state.


### `fn PR_SET_NAME(``)`

Set the thread name.


### `fn PR_GET_NAME(``)`

Get the thread name.


### `fn PR_GET_SECUREBITS(``)`

Read the securebits.


### `fn PR_SET_SECUREBITS(``)`

Set the securebits.


### `fn PR_SET_NO_NEW_PRIVS(``)`

Set no-new-privs.


### `fn PR_GET_NO_NEW_PRIVS(``)`

Get no-new-privs.


### `fn PR_SET_CHILD_SUBREAPER(``)`

Set the child-subreaper flag.


### `fn PR_GET_CHILD_SUBREAPER(``)`

Get the child-subreaper flag.


### `fn pidfd_open(`pid, flags`)`

`pidfd_open(2)` via raw syscall. `pid` selects the process and `flags` is
`PIDFD_NONBLOCK` or `0`; returns a caller-owned pidfd or a negative error
code.


### `fn pidfd_send_signal(`pidfd, sig, flags`)`

`pidfd_send_signal(2)` via raw syscall. Sends `sig` to the process behind
`pidfd`; `info` is `0` (no `siginfo`). Returns `0` or a negative error code.


### `fn pidfd_getfd(`pidfd, targetfd, flags`)`

`pidfd_getfd(2)` via raw syscall. Duplicates `targetfd` from the process
behind `pidfd`; `flags` is `0`. Returns the new caller-owned fd or a
negative error code.


### `fn PIDFD_NONBLOCK(``)`

`PIDFD_NONBLOCK`: open the pidfd non-blocking (the `O_NONBLOCK` value).


### `fn FUTEX_WAIT(``)`

`futex(2)` operation codes from `linux/futex.h`. Plain
constants because the uapi header spells them as an enum the translator
does not fold; the values are the stable kernel ABI.

`FUTEX_WAIT`: block while `*addr == val`.


### `fn FUTEX_WAKE(``)`

`FUTEX_WAKE`: wake up to `val` waiters.


### `fn FUTEX_REQUEUE(``)`

`FUTEX_REQUEUE`.


### `fn FUTEX_WAKE_BITSET(``)`

`FUTEX_WAKE_BITSET`: wake waiters selected by the `val3` bitset.


### `fn FUTEX_WAIT_BITSET(``)`

`FUTEX_WAIT_BITSET`: timed wait selected by the `val3` bitset (uses
`CLOCK_REALTIME` when combined with `FUTEX_CLOCK_REALTIME`).


### `fn FUTEX_PRIVATE_FLAG(``)`

`FUTEX_PRIVATE_FLAG`: restrict the wait/wake to the calling process (the
fast path; every wrapper below sets it).


### `fn FUTEX_CLOCK_REALTIME(``)`

`FUTEX_CLOCK_REALTIME`: use `CLOCK_REALTIME` for the timeout (only
meaningful with the timed/bitset forms).


### `fn FUTEX_BITSET_MATCH_ANY(``)`

`FUTEX_BITSET_MATCH_ANY`: the `val3` bitset that matches every waiter.


### `fn futex(`addr, op, val, timeout, val3`)`

`futex(2)` via raw syscall (x86_64 number `SYS_FUTEX = 202`).

- `addr` (borrowed): the 4-byte futex word (must be 4-byte aligned).
- `op` (by value): the full operation, i.e. one of the `FUTEX_*` codes
combined with `FUTEX_PRIVATE_FLAG()` as desired.
- `val` (by value): the operation's value argument (the expected word
value for waits, the wake count for wakes).
- `timeout` (optional borrowed): the wait deadline; `null` blocks without
bound for `FUTEX_WAIT`.
- `val3` (by value): the bitset argument (ignored by `FUTEX_WAIT`/`FUTEX_WAKE`).

Returns `0`/a positive count or a negative error code (decode with
`errnoFromRaw`).


### `fn futexWait(`addr, val`)`

Private `FUTEX_WAIT`: block until the futex word at `addr` is woken or its
value stops equalling `val`. Returns `0`, `-EAGAIN` (`-11`, the word
already differed), `-EINTR` (`-4`), or another negative error code. Linux
only; on other hosts the raw `syscall` is not available.


### `fn futexWaitTimeout(`addr, val, timeout`)`

Private `FUTEX_WAIT` bounded by `timeout_ns` from now (`CLOCK_MONOTONIC`,
the default futex clock). Returns `0`, `-ETIMEDOUT` (`-110`), `-EAGAIN`
(`-11`), or another negative error code.


### `fn futexWaitNs(`addr, val, timeout_ns`)`

Private `FUTEX_WAIT` bounded to `timeout_ns` nanoseconds from now. Same
return contract as `futexWaitTimeout`.


### `fn futexWake(`addr, count`)`

Private `FUTEX_WAKE`: wake up to `count` waiters on `addr`. Returns the
number of waiters woken (`0` when none are waiting) or a negative error
code.


### `fn futexWakeBitset(`addr, count, bitset`)`

Private `FUTEX_WAKE_BITSET`: wake up to `count` waiters whose requested
bitset intersects `bitset` (use `FUTEX_BITSET_MATCH_ANY()` for all).


### `fn close(`fd`)`

`close(2)` via raw syscall for callers staying inside the `linux` package
(portable code uses `posix.close`). Returns `0` or a negative error code.


## Enums

### `const SyscallArch = enum`

- `.x86_64`
- `.aarch64`

