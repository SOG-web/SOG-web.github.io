---
title: "std.os.process_spawn"
description: "Generated API reference for std.os.process_spawn."
sidebar:
  label: "std.os.process_spawn"
---

# API Reference: `std.os.process_spawn`

Source: `os/process_spawn.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Child process spawning, lifecycle control, and non-deadlocking I/O.

Spawns external programs directly through the platform OS primitives (`posix_spawnp`
on POSIX, `CreateProcessW` on Windows) without intermediate shell wrappers or runtime
C shims. Every child spawned through this module starts with default signal dispositions
(`SIG_DFL`) and an empty signal mask so ignored signals (such as `SIGPIPE` ignored in a
network server) never leak across `exec`.

## Concepts for beginners

- **Descriptors & pipes**: A child communicates via three standard descriptors: `0`
(`stdin`), `1` (`stdout`), and `2` (`stderr`). By default they are inherited from the
parent. Setting `Stdio.piped` creates an OS pipe pair, hands one end to the child,
closes it in the parent, and keeps the parent's end on `Child`. Setting `Stdio.null_device`
connects the stream to `/dev/null` (POSIX) or `NUL` (Windows).
- **Deadlock avoidance**: Never feed large `stdin` or read both `stdout` and `stderr`
sequentially while buffers are finite (~64 KiB on Linux). `Child.collectOutput` and
`execCapture` multiplex all open streams simultaneously using `std.os.poller.Poller`.
- **Reaping & resource safety**: Wait for every child with `wait`, `tryWait`, or
`waitTimeout` to retrieve its `Term` and release kernel process table entries
(preventing zombies). `Child` defines `drop fn`: if a `Child` is dropped without
having been waited or detached, it terminates any still-running process and reaps it
automatically.
- **Signal vs exit**: `Term.exited()` is true for normal exits (`exit_code` in `0..255`);
`Term.signaled()` is true when killed by a signal (`signal > 0`).

## Example

Run a child, inspect its exit status, and capture combined output. Exit code `0`.

```ara
const spawn = @import("std.os.process_spawn");
const alloc = @import("std.mem.alloc");

fn main() u8 {
var gpa = alloc.SmpAllocator {};
const allocator: *const dyn alloc.Allocator = &gpa;

var argv: [2][:0]const u8 = ["/bin/echo", "hello araba"];
const out = spawn.execOutput(allocator, argv[..]) catch return 1;
defer allocator.free(u8, out.bytes);
if (!out.term.success()) return 2;
if (out.bytes.len == 0) return 3;
return 0;
}
```

---

## Structs

### `const Term = struct`

Child termination outcome returned by `wait`, `tryWait`, `waitTimeout`, `exec`, and
`execOutput`.


**Fields:**

- `exit_code`
- `signal`

**Methods:**

- `fn success(...)`

  True when the child exited normally with exit code `0`.

- `fn exited(...)`

  True when the child terminated normally (`exit_code >= 0` and no signal).

- `fn signaled(...)`

  True when the child was terminated by a signal (`signal > 0`).

- `fn code(...)`

  Exit code when exited normally, or `null` when terminated by a signal or invalid.

- `fn describe(...)`

  Format `"exit N"` or `"signal N"` (or `"unknown"`) into `dest`.
  Returns the number of bytes written, or `null` if `dest` is too small.


### `const SpawnOptions = struct`

Legacy descriptor-based spawn options. `-1` inherits the parent stream; `null`
inherits `cwd` or `env`. Kept compatible with `Child.spawnEx`.


**Fields:**

- `cwd`
- `env`
- `stdin_fd`
- `stdout_fd`
- `stderr_fd`

**Methods:**

- `fn default(...)`

### `const SpawnConfig = struct`

Full configuration for `Child.spawnWithConfig` and `execCapture`.


**Fields:**

- `cwd`
- `env`
- `clear_env`
- `stdin`
- `stdout`
- `stderr`
- `new_process_group`

**Methods:**

- `fn default(...)`

### `const Output = struct`

Combined captured output from `execOutput` or `Command.output`.
`bytes` is caller-owned and freed with `allocator.free(u8, out.bytes)`.


**Fields:**

- `term`
- `bytes`

### `const CollectedOutput = struct`

Separate `stdout` and `stderr` captured by `Child.collectOutput` / `execCapture`.
Both slices are caller-owned and freed with `allocator.free(u8, ...)`.


**Fields:**

- `term`
- `stdout`
- `stderr`

### `const Pipe = struct`

Owned pipe endpoints returned by `createPipe`.


**Fields:**

- `read_fd`
- `write_fd`

### `const Child = struct`

Handle to a spawned child process.

Resource lifecycle: dropping an active `Child` that was neither waited nor detached
forcefully stops the child and reaps it so kernel process entries and pipe descriptors
cannot leak.


**Fields:**

- `pid`
- `stdin_pipe`
- `stdout_pipe`
- `stderr_pipe`
- `watch_fd`
- `process_group`
- `reaped`
- `detached`
- `term`
- `win_process`
- `win_thread`

**Methods:**

- `fn closeOwnedPipes(...)`
- `fn closeWinHandles(...)`
- `fn spawn(...)`

  Spawn `argv` inheriting standard streams, working directory, and environment.

- `fn spawnEx(...)`

  Spawn `argv` with legacy `SpawnOptions`.

- `fn spawnWithConfig(...)`

  Spawn `argv` using full `SpawnConfig` (stdio pipes, null device, cwd, env, process group).

- `fn stdinFd(...)`

  Borrow the parent's write descriptor for the child's `stdin` (when `Stdio.piped`).

- `fn stdoutFd(...)`

  Borrow the parent's read descriptor for the child's `stdout` (when `Stdio.piped`).

- `fn stderrFd(...)`

  Borrow the parent's read descriptor for the child's `stderr` (when `Stdio.piped`).

- `fn takeStdinFd(...)`

  Transfer ownership of the parent's `stdin` write pipe descriptor to the caller.

- `fn takeStdoutFd(...)`

  Transfer ownership of the parent's `stdout` read pipe descriptor to the caller.

- `fn takeStderrFd(...)`

  Transfer ownership of the parent's `stderr` read pipe descriptor to the caller.

- `fn closeStdin(...)`

  Close the parent's `stdin` pipe so the child sees EOF on standard input.

- `fn detach(...)`

  Detach the child from `Child.drop` cleanup. Used when intentionally spawning a
  long-lived background daemon; the caller assumes responsibility for its lifecycle.

- `fn watchFd(...)`

  Return a pollable OS descriptor that becomes readable when the child exits.

  On Linux 5.3+, opens and caches a `pidfd` (`pidfd_open`). On macOS, opens and
  caches a `kqueue` descriptor registered for `EVFILT_PROC` `NOTE_EXIT`. Returns
  `null` on unsupported platforms/kernels or after the child is already reaped.
  The returned descriptor remains owned by `Child`.

- `fn wait(...)`

  Block until the child terminates, reap it, and return its `Term`.
  Calling `wait()` again after reaping returns the cached `Term`.

- `fn tryWait(...)`

  Non-blocking check whether the child has terminated.
  Returns the `Term` (and reaps the child) if finished, or `null` if still running.

- `fn waitTimeout(...)`

  Wait up to `timeout_ms` milliseconds for the child to exit.
  A negative `timeout_ms` waits indefinitely. Returns `null` if still running when
  the timeout expires.

- `fn signal(...)`

  Send a POSIX signal `sig` to the child (or its process group when `new_process_group`
  was enabled). On Windows, terminates the process when `sig != 0`.

- `fn kill(...)`

  Send a graceful termination request (`SIGTERM` on POSIX, `TerminateProcess` on Windows).
  When `new_process_group` was enabled on POSIX, signals the entire process group.

- `fn forceKill(...)`

  Forcefully terminate the child immediately (`SIGKILL` on POSIX, `TerminateProcess` on Windows).
  When `new_process_group` was enabled on POSIX, kills the entire process group.

- `fn terminate(...)`

  Send a graceful termination signal, wait up to `grace_ms` milliseconds, then escalate
  to `forceKill()` (`SIGKILL`) if still running, and return the final reaped `Term`.

- `fn collectOutput(...)`

  Feed `stdin_data` while simultaneously draining both `stdout` and `stderr` pipes,
  close the pipes, reap the child, and return `CollectedOutput`.

  Uses `std.os.poller.Poller` on POSIX so writing large `stdin_data` and reading
  >64 KiB across both `stdout` and `stderr` never deadlocks.

- `fn collectOutputPosix(...)`
- `fn collectOutputWindows(...)`

### `const OsProcessSpawner = struct`

Default `ProcessSpawner` implementation backed by the host OS.


### `const PosixEnvBlock = struct`

**Fields:**

- `ptr`
- `owned`
- `dl_handle`

**Methods:**

- `fn deinit(...)`

## Traits & Interfaces

### `const ProcessSpawner = interface`

## Functions

### `fn system(`command`)`

Run `command` via the platform shell (`/bin/sh -c` on POSIX, `cmd.exe /c` on Windows).
Returns raw wait status / exit code (`-1` if spawn failed). Prefer `exec`/`Child.spawn`
when shell expansion is not desired.


### `fn exec(`allocator, argv`)`

Spawn `argv` inheriting stdio and block until completion.


### `fn execOutput(`allocator, argv`)`

Spawn `argv`, capture merged `stdout` + `stderr` in a single pipe, and wait for exit.
Returned `Output.bytes` is caller-owned and freed with `allocator.free(u8, out.bytes)`.


### `fn execCapture(`allocator, argv, config, stdin_data`)`

Spawn `argv` with full `SpawnConfig`, feed optional `stdin_data`, capture separate
`stdout` and `stderr` without pipe deadlock, and wait for exit.


### `fn createPipe(``)`

Create an OS pipe with close-on-exec enabled where supported.


### `fn closeFd(`fd`)`

Close a descriptor if non-negative (`< 0` is a harmless no-op).


### `fn readFd(`fd, buffer`)`

Blocking read from `fd` into `buffer`, retrying `EINTR`. Returns `0` at EOF.


### `fn writeFd(`fd, data`)`

Blocking write of `data` to `fd`, retrying `EINTR`.


### `fn resolveStdioKind(`stdio`)`

### `fn resolveStdioFd(`stdio`)`

### `fn closeIfValid(`fd`)`

### `fn mapFdError(`err`)`

### `fn mapErrnoToSpawnError(`code`)`

### `fn formatPrefixInt(`dest, prefix, value`)`

### `fn decodePosixWaitStatus(`status`)`

### `fn monotonicNowNs(``)`

### `fn drainPipeNonBlocking(`fd, out, scratch`)`

### `fn posixEnviron(`allocator, env, clear_env`)`

### `fn spawnPosix(`allocator, argv, config, in_fd, in_null, out_fd, out_null, err_fd, err_null`)`

### `fn spawnWindows(`allocator, argv, config, in_fd, in_null, out_fd, out_null, err_fd, err_null`)`

### `fn closeWinHandleOpt(`handle`)`

### `fn resolveWinStdHandle(`fd, use_null, std_id, is_read, opened_null_out`)`

### `fn buildWindowsCmdLine(`allocator, argv`)`

### `fn appendWindowsQuotedArg(`b, arg`)`

### `fn buildWindowsEnvBlock(`allocator, items`)`

### `fn destroyPosixFileActions(`actions`)`

### `fn destroyPosixAttr(`attr`)`

### `fn freeOptionalU16(`allocator, opt`)`

