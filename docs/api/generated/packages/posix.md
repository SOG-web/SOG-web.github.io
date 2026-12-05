---
title: "posix"
description: "Generated API reference for posix."
sidebar:
  label: "posix"
---

# API Reference: `posix`

Source: `posix/src/lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Shared POSIX/Unix surface for the Linux and macOS platform packages.
Windows stays in `win32`.

Prefer portable `std`/Io for application code; import `posix` only when you
need raw Unix errno/fd APIs. Submodules: `posix.mman` (memory mapping),
`posix.socket` (sockets), and `posix.dl` (dynamic loading).

C boundary: this module is a thin typed façade over libc headers imported
through the C frontend (`errno.h`, `fcntl.h`, `poll.h`, `unistd.h`,
`signal.h`, `sys/wait.h`, `sched.h`). Macro-only surfaces such as `errno`
are synthesized by the C frontend — there is no
hand-written `posix_shim.c`. Calls that can launder pointers or
thread/process state go through `trust { ... }`. Public signatures expose
only Ara integer, slice, and pointer types — never a raw `[*c]`.

Platform scope: Linux and macOS/BSD (libc). Results are the raw C return codes
(`i32`/`i64`); a few helpers map `errno` into a typed error. `errnoError()`/
`errnoValue()` interpret the thread's current `errno`.

Ownership: this module owns no resources. File descriptors it opens are owned
by the caller and released with `close`. Views returned by the typed
submodules are documented on those modules.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):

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

---

## Functions

### `fn mapErrno(`code`)`

Map a POSIX `errno` integer into a coarse `Errno` error value. Pure: it
reads no ambient state, so both `errnoError` (below) and raw-syscall
helpers in platform packages can classify a code the same way. Several
`errno`s share a variant (`EACCES`/`EPERM` both map to `AccessDenied`, and
an unrecognized value maps to `Other`), so this is a classification, not an
exact errno.


### `fn errnoError(``)`

Map the thread's current `errno` into a coarse `Errno` error value.

Returns a bare error value, not an error union, so the idiomatic use is to
bind it to an error-union type before `catch`; the complete runnable
example in this module's preamble shows the required annotation and the
exhaustive `catch`. Retains
nothing and allocates nothing.


### `fn errnoName(`err`)`

Active `Errno` case name for structured logs.


### `fn errnoValue(``)`

Read-only peek at the current `errno` integer (for logging or for a
mapping the coarse `errnoError` cannot express). Takes no arguments and
retains nothing.


### `fn setErrnoForTest(`value`)`

Test helper: set the thread's `errno` to `value` (for example
`ENOENT == 2`). Intended for fixtures, not application code.


### `fn O_RDONLY(``)`

`open(2)` access-mode/flag bits from `fcntl.h`. Return the host's raw
integer values (they differ between Linux and macOS), so combine them with
bitwise-or and pass the result to the C `open` API; this package does not
wrap `open` itself.

Read-only.


### `fn O_WRONLY(``)`

Write-only access mode.


### `fn O_RDWR(``)`

Read-write access mode.


### `fn O_CREAT(``)`

Create the file if it does not exist.


### `fn O_EXCL(``)`

With `O_CREAT`, fail if the file already exists.


### `fn O_TRUNC(``)`

Truncate the file to zero length on open.


### `fn O_APPEND(``)`

Append writes to the end of the file.


### `fn O_NONBLOCK(``)`

Non-blocking mode; reads/writes return `EAGAIN` instead of blocking.


### `fn POLLIN(``)`

`poll(2)` event bits from `poll.h`. Combine with bitwise-or in the
`events`/`revents` fields; raw host values. This package does not wrap
`poll` itself.

Data available to read.


### `fn POLLOUT(``)`

Writing is possible.


### `fn POLLERR(``)`

An error condition occurred.


### `fn POLLHUP(``)`

The peer hung up.


### `fn POLLNVAL(``)`

The fd was not open.


### `fn getpid(``)`

Process id via libc `getpid(2)`. Always succeeds; takes no arguments.


### `fn getppid(``)`

Parent process id via libc `getppid(2)`. Always succeeds; takes no
arguments.


### `fn getuid(``)`

Real user id via libc `getuid(2)`. Always succeeds; truncated from the C
`uid_t` into `u32`.


### `fn geteuid(``)`

Effective user id via libc `geteuid(2)`. The id used for permission
checks; truncated into `u32`.


### `fn getgid(``)`

Real group id via libc `getgid(2)`. Truncated into `u32`.


### `fn getegid(``)`

Effective group id via libc `getegid(2)`. Truncated into `u32`.


### `fn fsync(`fd`)`

Flush `fd`'s buffers to disk via `fsync(2)`.

- `fd` (by value): an open writable descriptor, borrowed for the call.

Returns `0` on success or `-1` with `errno` set (read it with
`errnoError`/`errnoValue`). Uses `...` at the C boundary.


### `fn ftruncate(`fd, length`)`

Truncate the file open on `fd` to `length` bytes via `ftruncate(2)`.

- `fd`, `length` (by value). Returns `0` or `-1` with `errno` set. Uses
`...` at the C boundary.


### `fn isatty(`fd`)`

Test whether `fd` refers to a terminal via `isatty(2)`. By-value `fd`;
returns `1` for a terminal, `0` otherwise, `-1` on error. Uses
`...` at the C boundary.


### `fn close(`fd`)`

Close `fd` via libc `close(2)`. By-value `fd`; returns `0` or `-1` with
`errno` set. The caller owns the descriptor, so this is the only release
path.


### `fn lseek(`fd, offset, whence`)`

Reposition the read/write offset of `fd` via `lseek(2)`.

- `fd`, `offset`, `whence` (by value; `whence` is one of the `SEEK_*`
accessors). Returns the new offset or `-1` with `errno` set. Uses
`...` at the C boundary.


### `fn SEEK_SET(``)`

`lseek` base: the start of the file.


### `fn SEEK_CUR(``)`

`lseek` base: the current offset.


### `fn SEEK_END(``)`

`lseek` base: the end of the file.


### `fn dup(`oldfd`)`

Duplicate an open file descriptor via `dup(2)`.

- `oldfd` (by value). Returns a new descriptor (caller-owned) that refers
to the same open file, or `-1` with `errno` set. Uses `...`.


### `fn dup2(`oldfd, newfd`)`

Duplicate `oldfd` onto the specific descriptor `newfd` via `dup2(2)`.
`oldfd`/`newfd` by value; returns `newfd` or `-1` with `errno` set.
Closes `newfd` first if it was open. Uses `...`.


### `fn pipe(`pipefd`)`

Create a unidirectional pipe via `pipe(2)`.

- `pipefd` (borrowed `*[2]i32`): receives the read end in `pipefd[0]` and
the write end in `pipefd[1]`; both are caller-owned.

Returns `0` or `-1` with `errno` set. Uses `...`.


### `fn unlink(`path`)`

Remove the directory entry at `path` via `unlink(2)`.

- `path` (borrowed `[:0]const u8`, NUL-terminated): `path.ptr` is passed
to C, so the binding must outlive the call.

Returns `0` or `-1` with `errno` set. Uses `...`.


### `fn kill(`pid, sig`)`

Send signal `sig` to process `pid` via `kill(2)`.

- `pid`, `sig` (by value; `sig` is one of the `SIG*()` accessors).

Returns `0` or `-1` with `errno` set. Uses `...`.


### `fn waitpid(`pid, status, options`)`

Wait for process state changes via `waitpid(2)`.

- `pid`, `options` (by value; `options` is `WNOHANG()`/`WUNTRACED()` or
their bitwise-or).
- `status` (borrowed `*i32`): receives the C wait status. It is not
interpreted here; decode it with the `W*` macros or portable `std`.

Returns the child pid, `0` with `WNOHANG` when no child is ready, or `-1`
with `errno` set. Uses `...`.


### `fn WNOHANG(``)`

`waitpid` option: return immediately instead of blocking.


### `fn WUNTRACED(``)`

`waitpid` option: also report stopped children.


### `fn SIGINT(``)`

Signal numbers via `signal.h`. Pass to `kill` (or a future handler API).
Values are the host's.

Interrupt from keyboard.


### `fn SIGTERM(``)`

Termination request.


### `fn SIGKILL(``)`

Uncatchable termination.


### `fn SIGPIPE(``)`

Write to a pipe with no reader.


### `fn SIGHUP(``)`

Hangup on the controlling terminal.


### `fn SIGCHLD(``)`

A child process changed state.


### `fn SIGQUIT(``)`

Quit from keyboard.


### `fn SIGILL(``)`

Illegal instruction.


### `fn SIGTRAP(``)`

Trace/breakpoint trap.


### `fn SIGABRT(``)`

Abort.


### `fn SIGBUS(``)`

Bus error.


### `fn SIGFPE(``)`

Arithmetic exception.


### `fn SIGSEGV(``)`

Invalid memory reference.


### `fn SIGALRM(``)`

Timer signal.


### `fn SIGUSR1(``)`

User-defined signal 1.


### `fn SIGUSR2(``)`

User-defined signal 2.


### `fn sched_yield(``)`

Yield the processor to another thread via `sched_yield(2)`. Takes no
arguments; returns `0` or `-1` with `errno` set. Uses `...`.


## Submodules

- [`posix.dl`](/docs/api/generated/packages/posix/dl)
- [`posix.mman`](/docs/api/generated/packages/posix/mman)
- [`posix.socket`](/docs/api/generated/packages/posix/socket)

