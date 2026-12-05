---
title: "runtime.process"
description: "Generated API reference for runtime.process."
sidebar:
  label: "runtime.process"
---

# API Reference: `runtime.process`

Source: `process.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Hosted process capabilities: the ambient `context`, `App` startup and
shutdown, arguments and environment, standard streams, clocks, host facts,
and child processes.

This is the module the rest of the runtime is built on. Its `App` struct is
the concrete capability bundle that the generated hosted entry trampoline
(`compiler/mir`'s `buildHostedMain`) allocates and starts before user
`main`:

1. allocate an `App`;
2. `App.startup()` installs the Ara-native size-class heap, `OsConsole`, `SystemClock`, an
OS-entropy-seeded PRNG, `OsEnvironment`, `OsFs`, `OsProcessSpawner`,
`ThreadedIo`, and a `Logger`, then allocates the shutdown-hook table;
3. call the user's `fn main(...)`, passing `*App` when the signature asks
for it;
4. `App.shutdown()` runs the registered shutdown hooks in LIFO order.

Ordinary functions never take `App` explicitly. They inherit a hidden,
read-only `context: *const App` threaded automatically through direct,
virtual, and `dyn` calls; the accessors `allocator`, `console`, `clock`,
`random`, `environment`, `fs`, `spawner`, `io`, and `logger` read it, and
`current()` hands back the whole `*const App`. Reassigning a field of the
root `App` from `main` changes what every later `context` read observes; a
task spawned afterward snapshots its executor at spawn time.

## Ownership

- The ambient allocator is `allocator()`. Functions that return copies take
an explicit `*const dyn Allocator` so the caller controls ownership:
`envMap`/`argsAlloc`/`cwdAlloc`/`envOwned`/`expandEnv` are paired with
`freeEnvMap`/`freeArgs` or a plain `allocator.free`.
- Borrowed values (`env`, `arg`, `environAt`, `homeDir`, `tempDir`,
`programName`) point into the process's own storage and must never be
freed.
- `readStdin` / `writeStdout` / `writeStderr` are binary-safe, retry short
writes and `EINTR`, and never allocate.

## Cancellation and threads

The free functions are ordinary code and are safe to call from any thread;
the capability implementations they delegate to (`OsConsole`, `SmpAllocator`,
...) are the shared state. None of them block on a signal beyond
`sleepNanos`/`sleepMillis`/`sleepUntil`.

## Complete example

```ara
const process = @import("runtime.process");

fn main(app: *process.App) u8 {
const owned = process.argsAlloc(process.allocator()) catch return 1;
defer process.freeArgs(process.allocator(), owned);
process.print("arguments:\n");
for (owned) |argument| {
process.print(argument);
process.print("\n");
}
return 0;
}
```

Run as `./app one two`: prints the program name, `one`, and `two`, each on
its own line, then exits with status `0`.

---

## Structs

### `const ShutdownState = struct`

Process-wide shutdown hook table.

Allocated once by `App.startup` and referenced from `App.shutdown`, so
`registerShutdown` can mutate it even though the ambient `context` is
read-only. `hooks` stores each hook as a raw function address (`0` marks an
empty slot) because a top-level optional function-pointer var cannot be
initialized to `null` under the bootstrap compiler; `count` is the number of
occupied slots. The fixed capacity is 16; registration past that fails
rather than allocating.

`lock` guards `hooks`/`count`. `registerShutdown` is documented as callable
from any thread and `runShutdownHooks` drains the same table, so without it
two registrants could claim one slot (losing a hook), both could pass the
capacity test and write `hooks[16]` (out of bounds past the fixed table), or
a drain could observe a half-written entry (OLA-1756). It is a test-and-set
spin lock, not a blocking mutex: every critical section here is a couple of
stores, runs at most 16 times per process, and is never held across a hook
call, so there is nothing to trade a wait for. `0` is unlocked.


**Fields:**

- `hooks`
- `count`
- `lock`

### `const App = struct`

Hosted application capabilities.

One `App` is allocated by the generated entry trampoline and started with
`startup()` before user `main` runs; it is then inherited by ordinary Ara
calls as the hidden read-only `context`. The first group of fields are the
concrete OS-backed implementations (stored inline and owned by the `App`);
the second group are interface pointers that all other code goes through,
so a test can replace one with a double without touching call sites.


**Fields:**

- `sys_console`
- `sys_clock`
- `sys_random`
- `sys_environment`
- `sys_fs`
- `sys_spawner`
- `sys_io`
- `sys_log`
- `allocator`
- `console`
- `clock`
- `random`
- `environment`
- `fs`
- `spawner`
- `io`
- `logger`
- `shutdown`

**Methods:**

- `fn osRandomSeedU64(...)`
- `fn startup(...)`
- `fn shutdown(...)`

  Run every registered shutdown hook in reverse registration order.

  Called by the generated entry trampoline after user `main` returns, but
  safe to invoke directly. It delegates to `runShutdownHooks`, which
  drains the table (including hooks registered from inside a hook) and is
  safe to call more than once. Takes only `self` and returns nothing;
  hooks have signature `fn() void` and are expected not to fail.

- `fn useNativeHeap(...)`

  Point the whole ambient allocator at the Ara-native heap. That heap is
  already the default, so this is now an idempotent re-assertion
  kept for programs that opted in explicitly; it also repoints
  the structured-concurrency executor, which snapshots its allocator at
  `startup`.

  Call from `main` before allocating. The native heap is thread-safe
  (`SlabAllocatorShared`), so it is safe from any thread `startup` has
  already completed on. Not cancellation-aware.


### `const Args = struct`

Zero-copy iterator over the process argument vector.

Holds only the next index; every yielded `[:0]const u8` is borrowed from the
process argument vector and stays valid for the life of the program. Obtain
one with `args()` and step it with `next`.


**Fields:**

- `index`

**Methods:**

- `fn next(...)`

  Yield the next argument, or `null` once the vector is exhausted.

  Takes `self` as a mutable `*Self`; the returned value is borrowed and
  must not be freed. Advancing past the end keeps returning `null`. No
  allocation; not cancellation-aware.


### `const Command = struct`

Ergonomic child-process wrapper over the `ProcessSpawner`
boundary capability.

Like `std.os.process_spawn.Child`, this is deliberately not a `process.App`
field: construct one where it is needed and hand it an explicit allocator,
so tests can swap the spawner and so spawning is visible at the call site.
A `Command` owns no OS resource itself; the `Child` returned by `start` does.

## Ownership

`argv`, `cwd`, and `env` are all borrowed and must outlive the `Command`
and any spawn call made through it. The `allocator` passed to `start`/`run`/
`output` owns only the capture buffer from `output`; it is not retained.

## Complete example

```ara
const process = @import("runtime.process");

fn main(app: *process.App) u8 {
var argv: [2][:0]const u8 = ["/bin/echo", "hello"];
const out = process.Command.new(argv[..]).output(app.allocator) catch {
return 1;
};
defer app.allocator.free(u8, out.bytes);
process.print(out.bytes);
return 0;
}
```

Prints `hello\n` (captured from the child) and exits with status `0`.


**Fields:**

- `argv`
- `cwd`
- `env`
- `clear_env`
- `stdin_data`
- `new_process_group`
- `stdin_mode`
- `stdout_mode`
- `stderr_mode`

**Methods:**

- `fn new(...)`

  Build a command description from a borrowed argument vector.

  `argv` is a borrowed slice of NUL-terminated strings whose element 0 is
  the program path; `cwd` optionally overrides the working directory;
  `env` optionally replaces the environment with an array of
  `"KEY=value"` strings. Stored by reference without allocation.

- `fn withCwd(...)`

  Return a copy of this `Command` configured to run in `dir`.

- `fn withEnv(...)`

  Return a copy of this `Command` with explicit `"KEY=value"` environment entries.

- `fn withClearEnv(...)`

  Return a copy of this `Command` starting from a cleared environment.

- `fn withStdinData(...)`

  Return a copy of this `Command` that feeds `data` to the child's `stdin`
  during `output` or `outputSplit`.

- `fn withNewProcessGroup(...)`

  Return a copy of this `Command` launched in its own process group.

- `fn withStdio(...)`

  Return a copy of this `Command` with explicit standard stream modes.

- `fn config(...)`

  Translate this command into the spawner's full `SpawnConfig`.

- `fn start(...)`

  Spawn without waiting using the configured stdio/cwd/env settings.

  Returns a resource-managed `std.os.process_spawn.Child`. Callers should
  `.wait()` to collect its `Term`; dropping an unwaited `Child` kills and
  reaps it automatically.

- `fn run(...)`

  Spawn and wait, returning the child's `Term`.

- `fn runTimeout(...)`

  Spawn and wait up to `timeout_ms` milliseconds. If exceeded, terminates
  cleanly (grace window `grace_ms` before escalating to force-kill) and
  returns `error.Timeout`.

- `fn output(...)`

  Spawn and capture combined stdout+stderr into one caller-owned buffer
  (free with `allocator.free(u8, out.bytes)`).

- `fn outputSplit(...)`

  Spawn and capture separate `stdout` and `stderr` (and optionally feed
  `stdin_data`) concurrently via `std.os.poller.Poller` without pipe deadlock.


## Functions

### `fn current(``)`

The whole inherited application context as a read-only pointer.

Returns `context` itself, which is never null in a hosted program. The
returned `*const App` cannot be used to reconfigure capabilities (the
fields behind it are read-only through this path); only `main`'s own
`*App` parameter can. Useful when a callee needs several capabilities at
once or must hand them to a helper. Takes no parameters; not
cancellation-aware.


### `fn allocator(``)`

The ambient heap allocator from `context`.

Returns a `*const dyn Allocator` (never null) that callers pass to any
allocating API. The allocation is owned by the caller, who must free it
with the same allocator. The interface pointer is shared process-wide, so
calls are safe from any thread that the underlying allocator supports
(the native heap is thread-safe). Not cancellation-aware.


### `fn console(``)`

The ambient text console (stdout/stderr) from `context`.

Returns a `*const dyn io.Console`. `print` writes to stdout, `eprint` to
stderr, and neither is fallible; there is no ownership to manage. Safe from
any thread. Not cancellation-aware.


### `fn clock(``)`

The ambient wall/monotonic clock from `context`.

Returns a `*const dyn Clock` used for `nowNanos`, `monotonicNanos`, and
blocking sleeps. Never null; no ownership. The OS clocks are thread-safe and
never cancelled. Prefer `monotonicNanos` for elapsed measurements.


### `fn random(``)`

The ambient pseudo-random generator from `context`.

Returns a `*dyn Random` — mutable, because drawing a value advances the
generator's state. Never null. The default `Xoshiro256` is seeded from OS
entropy at `startup`; it is not thread-safe, so serialize concurrent use.
Not cancellation-aware.


### `fn environment(``)`

The ambient environment and working-directory access from `context`.

Returns a `*const dyn Environment` for `env`, `getcwd`, `chdir`, `setenv`,
and the process identity helpers. Read-only interface pointer; no
ownership. Backed by `std.os.environment.OsEnvironment`, whose reads are
thread-safe but whose `setenv`/`chdir` mutate process-wide state. Not
cancellation-aware.


### `fn fs(``)`

The ambient filesystem access from `context`.

Returns a `*const dyn Fs` for opening, reading, writing, and stat-ing files
through the capability boundary, so tests can substitute an in-memory or
restricted filesystem. No ownership. Cancellation-aware only as far as the
underlying `read`/`write` syscalls are.


### `fn spawner(``)`

The ambient child-process spawner from `context`.

Returns a `*const dyn ProcessSpawner`, the boundary `Command` and
`std.process_spawn.Child` build on. No ownership of the spawner itself; each
spawned `Child` is a caller-managed resource. Not POSIX-signal-cancellable.


### `fn io(``)`

The ambient structured-concurrency executor from `context`.

Returns a `*const dyn Io` (default `ThreadedIo`). `async`/`concurrent` start
work and return a `Future`, and `check_cancel`/`requestCancel` implement
cooperative cancellation. No ownership of the executor. Safe to call from
worker threads, which is what makes nested spawns possible. Cancellation is
cooperative and observed at `check_cancel` points.


### `fn logger(``)`

The ambient leveled logger from `context`.

Returns a `*const log.Logger` configured at `Info` by `startup`, so
`Debug` messages are filtered by default. Writes go to stderr through the
ambient console. No ownership; thread-safe only as far as the console is.


### `fn log(`level, message`)`

Log `message` at `level` through the ambient logger.

`level` selects `Debug`/`Info`/`Warn`/`Error` and is filtered against the
logger's minimum level; `message` is a borrowed `[]const u8` that must
outlive the call only. Writes `[LEVEL] message\n` to stderr. Returns
nothing. Not cancellation-aware.


### `fn registerShutdown(`handler`)`

Register a LIFO shutdown hook run by `App.shutdown`.

`handler` is a borrowed `*const fn() void` pointer (a top-level `fn` is the
usual argument); its address is stored in the fixed 16-slot table, so
closures and capturing functions cannot be registered. Returns `true` on
success and `false` when the table is full or `startup` failed to allocate
it. Registration mutates the table through the read-only `context`, which
is why the table is heap-allocated. Re-registering the same function twice
runs it twice.

**Safe from any thread**, as documented: the table's test-and-set lock
(`ShutdownState.lock`) makes the capacity test and the slot write one
atomic step, so concurrent registrants get distinct slots and a full table
rejects the 17th registration instead of writing past the array. Not
cancellation-aware.


### `fn shutdownCount(``)`

Number of pending shutdown hooks.

Returns the number of slots currently occupied in the shutdown table, or
`0` when `startup` could not allocate it. Takes no parameters; no
ownership; safe from any thread (the count is read under the table lock, so
it never observes a half-completed registration). Not cancellation-aware.


### `fn runShutdownHooks(``)`

Run pending shutdown hooks in reverse registration order.

Pops and clears each slot under the table lock, then calls it with the lock
released, so a hook that registers a new hook is drained in the same pass
without deadlocking against the lock, and a slow hook never blocks a
registrant's spin. Safe to call more than once (later calls are no-ops once
drained) and safe to call from any thread. `App.shutdown` calls this;
direct calls are supported in fixtures. Takes no parameters and returns
nothing. Hooks run on the calling thread; if a hook blocks, this blocks.


### `fn lockShutdown(`state`)`

Acquire the shutdown table's test-and-set lock (`ShutdownState.lock`).


### `fn unlockShutdown(`state`)`

Release the shutdown table's lock, publishing every store made under it.


### `fn readStdin(`dest`)`

Read up to `dest.len` bytes from stdin (fd 0).

`dest` is a mutable borrowed `[]u8` filled in place; the function allocates
nothing. Returns the number of bytes read, which is `0` at end-of-stream or
on a hard error (the two are not distinguished). Retries on `EINTR` and
returns `0` immediately for an empty buffer. Blocking, binary-safe, and safe
to call from any thread that may read the shared fd 0. See `streams` for an
`io.Reader` wrapper.


### `fn writeAllFd(`fd, data`)`

### `fn writeStdout(`data`)`

Binary-safe write of `data` to stdout (fd 1).

`data` is a borrowed `[]const u8` copied into the fd; no allocation.
Retries short writes and `EINTR` until every byte is written. Returns `true`
on full success and `false` on a non-`EINTR` write error. Prefer `print`
for text through the console capability. Safe from any thread; not
cancellation-aware.


### `fn writeStderr(`data`)`

Binary-safe write of `data` to stderr (fd 2).

Identical contract to `writeStdout` but targeting fd 2: borrowed `data`,
no allocation, retries short writes and `EINTR`, and returns `true` only
when every byte was written. Prefer `eprint` for text through the console
capability. Safe from any thread; not cancellation-aware.


### `fn sleepUntil(`deadline_ns`)`

Block until the monotonic clock reaches `deadline_ns`.

`deadline_ns` is an absolute monotonic nanosecond timestamp (as returned by
`monotonicNanos`), not a duration; a deadline already in the past returns
immediately. Sleeps in 1 ms slices through the ambient clock, so a platform
that wakes early still stops close to the deadline. Returns nothing; blocks
the calling thread, and is not bound to a cancellation token.


### `fn randomBytes(`dest`)`

Fill `dest` with random bytes from the ambient PRNG (`context.random`).

`dest` is a mutable borrowed `[]u8` filled in place; nothing is allocated
and the draw advances the shared generator state. No return value. The
default `Xoshiro256` is not thread-safe, so do not call this concurrently
without external synchronization. Not cancellation-aware.


### `fn runCommand(`argv`)`

Run `argv` to completion with inherited stdio, using the ambient allocator.

`argv` is a borrowed slice of NUL-terminated strings; element 0 is the
program path and the slice itself must outlive the call only. Convenience
over `Command.run`. Returns the child's `Term`, or a
`std.os.process_spawn.SpawnError` (`NotFound` / `Failed`). Blocking; not
cancellation-aware. Prefer `Command` when you need cwd/env overrides.


### `fn captureCommand(`argv`)`

Run `argv` capturing combined stdout+stderr with the ambient allocator.

`argv` is a borrowed slice of NUL-terminated strings. Returns
`process_spawn.Output { term, bytes }` where `bytes` is caller-owned and
must be released with `allocator().free(u8, output.bytes)`, or a
`SpawnError`. Blocking; not cancellation-aware.


### `fn captureCommandSplit(`argv`)`

Run `argv` capturing separate `stdout` and `stderr` with the ambient allocator
using deadlock-free multiplexed I/O. Caller frees both slices with
`allocator().free(u8, ...)`.


### `fn spawnCommand(`argv`)`

Spawn `argv` without waiting, inheriting stdio, with the ambient allocator.

`argv` is a borrowed slice of NUL-terminated strings. Returns a
`std.process_spawn.Child` that owns the OS process; the caller must call
`.wait()` (and should do so before it dies) or a `SpawnError`. Non-blocking
beyond the spawn itself; not cancellation-aware.


### `fn cwdAlloc(`allocator`)`

Copy the current working directory into a caller allocation.

`allocator` is a borrowed `*const dyn Allocator` and owns the result.
Returns `?[]u8`: the owned path bytes, or `null` when the cwd cannot be
resolved (for example it was unlinked) or the allocation failed. Free the
slice with `allocator.free(u8, path)`.


### `fn dupBytes(`allocator, text`)`

### `fn envMap(`allocator`)`

Copy every environment entry as an owned `"NAME=VALUE"` string.

`allocator` is a borrowed `*const dyn Allocator` that owns the result.
Returns an owned `[][]u8` with one `"NAME=VALUE"` string per entry; release
it with `freeEnvMap`. On `error.OutOfMemory` any partially built entries are
freed before returning, so the caller never leaks. Not cancellation-aware.


### `fn freeEnvMap(`allocator, map`)`

Release storage returned by `envMap`.

`allocator` must be the same allocator that produced `map`; `map` is the
owned `[][]u8` from `envMap` and is invalid after the call. Frees each
string and then the outer slice. No return value; never panics on an empty
map. Not cancellation-aware.


### `fn isEnvNameByte(`c`)`

### `fn expandEnv(`allocator, text`)`

Expand `$NAME` / `${NAME}` references from the environment into a caller
allocation.

`allocator` is a borrowed `*const dyn Allocator` that owns the result;
`text` is a borrowed `[]const u8` template. Returns the owned expanded
bytes, which the caller frees with `allocator.free(u8, result)`.

## Substitution policy

One rule, applied uniformly: **a `$` that does not begin a valid reference
is copied through verbatim.** That covers a bare `$`, an unterminated
`${`, and an empty `${}` — all three reproduce their input characters
(`"$"`, `"${NAME"`, `"${}"`) instead of eating a delimiter or silently
dropping text. A valid reference is `$NAME` or `${NAME}` where `NAME` is
`[A-Za-z0-9_]`; `$$` produces a literal `$`; an unset name expands to the
empty string. `NAME` is bounded only by memory: the name is copied into an
allocation of exactly `NAME.len + 1` bytes to satisfy the C runtime's
NUL-terminated contract, so **any** name length works and a long name is no
longer reported as `error.OutOfMemory` (the wrong class for a
never-succeeding operation, which aborted the whole expansion). The only
error this function can return is a genuine allocation failure. Not
cancellation-aware.


### `fn getEnvName(`name, allocator`)`

NUL-terminated copy of `name` from `allocator`, passed to the C runtime's
`getenv`, and released before returning.

`getenv` needs a NUL-terminated string and `name` is a borrowed slice of
the caller's template, so the copy is unavoidable; it comes from the
caller's allocator (not a fixed 256-byte stack buffer) so the name length is
bounded only by memory. Returns the environment value as a borrowed view
into the runtime's own storage, or `null` when the name is unset.


### `fn cpuCount(``)`

Number of logical CPUs the host reports, or `0` when it cannot.


### `fn totalMemory(``)`

Physical memory in bytes, or `0` when the host cannot report it.


### `fn pageSize(``)`

Virtual memory page size in bytes, or `0` when the host cannot report it.


### `fn maxOpenFiles(``)`

Soft limit on open file descriptors (`RLIMIT_NOFILE`), or `0` when unavailable.


### `fn pid(``)`

The current process id.

Takes no parameters and cannot fail on supported hosts. The value is always
positive in a hosted program.


### `fn ppid(``)`

The parent process id, or `0` when the parent has exited/reparented.

Takes no parameters and cannot fail; used with `pid` for diagnostics and
process supervision.


### `fn uid(``)`

The real user id (POSIX), or `0` on platforms without the concept.

Takes no parameters and cannot fail; `0` is also a legitimate value on
POSIX (root), so do not use it as an error sentinel by itself.


### `fn gid(``)`

The real group id (POSIX), or `0` on platforms without the concept.

Takes no parameters and cannot fail; `0` is a legitimate value on POSIX, so
do not use it as an error sentinel by itself.


### `fn homeDir(``)`

The user's home directory, or `null` when the environment has none.

Takes no parameters. The returned `?[:0]const u8` is borrowed from the
process environment (`HOME` on POSIX, `USERPROFILE` on Windows) and must
never be freed; it stays valid for the life of the program.


### `fn tempDir(``)`

The system temporary directory, borrowed from the environment.

Takes no parameters. Returns a non-optional `[:0]const u8` because the
environment layer falls back to a platform default (`/tmp` on POSIX,
`%TEMP%`/`%TMP%` on Windows); the bytes must never be freed.


### `fn hostname(`buffer`)`

Write the host name into `buffer`.

`buffer` is a mutable borrowed `[]u8` filled in place with the host name
(not NUL-terminated by this call). Returns `Some(length)` on success or
`null` when `buffer` is too small or the host does not expose a name. No
allocation; the caller owns the buffer.


### `fn argc(``)`

The process argument count including the program name (`argv[0]`).

Takes no parameters. Always at least `1` in a hosted program because the
trampoline publishes the argument vector before user `main`; a freestanding
program that does not publish one sees `0`. Cheap, no allocation. Prefer
`argCount`/`args` in new code; this C-shaped `i32` form remains for
callers that want the raw value.


### `fn argPtr(`index`)`

Raw C pointer to the C string for argument `index` (0 = program name).

`index` is a borrowed `usize`; the returned `[*c]c_char` is borrowed from
the process argument vector and must not be freed. The caller is
responsible for bounds: an out-of-range `index` reads past `argv`. Prefer
`arg`, which returns a length-checked `[:0]const u8`. No allocation; not
cancellation-aware.


### `fn argCount(``)`

Argument count as `usize` (including the program name).

Widens `argc()` without allocation or failure. Returns `0` when no argument
vector was published (freestanding). Use it as the bound for `arg`.


### `fn args(``)`

Start a zero-copy iterator over `argv` (element 0 is the program name).

Takes no parameters and returns an `Args` positioned at index 0. No
allocation. Combine with `next` in a `while` loop.


### `fn argsAlloc(`allocator`)`

Copy every argument into caller-allocated storage.

`allocator` is a borrowed `*const dyn Allocator` that owns the result.
Returns an owned `[][]u8` with `argCount()` entries; release it with
`freeArgs`. Fails with `error.OutOfMemory` when the outer slice or any
string cannot be allocated; on that path every string copied so far and the
outer slice are freed before returning, so the caller never leaks. Use this
when the borrows from `args()` must outlive a `chdir` or be handed across an
ownership boundary; otherwise prefer the zero-copy iterator.


### `fn freeArgs(`allocator, list`)`

Release storage returned by `argsAlloc`.

`allocator` must be the allocator that produced `list`; `list` is the owned
`[][]u8` and is invalid after the call. Frees each string and then the outer
slice. No return value; safe on an empty list. Not cancellation-aware.


### `fn programName(``)`

Program name (`argv[0]`), borrowed from the process argument vector.

Equivalent to `arg(0)`. Takes no parameters; the returned `[:0]const u8` is
borrowed for the life of the program. Only unsafe if the trampoline never
published an argument vector (a freestanding program), in which case the
argument vector is empty.


### `fn arg(`index`)`

Byte view of `argv[index]` with no allocation.

`index` is a borrowed `usize` measured from 0 (the program name). Uses the
NUL terminator to find the length and returns `[:0]const u8`: the trailing
NUL sits at `.len` and the bytes remain owned by the process argument vector
for the life of the program, so never free them. There is no bounds check
beyond `index < argCount()`; callers that loop should use `args()` instead.


### `fn env(`name`)`

Look up an environment variable.

`name` is a borrowed NUL-terminated string (ordinary string literals
qualify) and is not retained. Returns `?[:0]const u8`: `null` when unset,
otherwise a borrowed `"value"` that stays valid while the variable is
unchanged — do not free it. Delegates to `std.os.environment`; see
`App.environment` for the equivalent ambient capability. Not
cancellation-aware.


### `fn environCount(``)`

Number of environment entries (POSIX `environ`, NUL-terminated).

Takes no parameters; the result bounds `environAt`. No allocation.


### `fn environAt(`index`)`

Byte view of environment entry `index` as `"NAME=value"` (no allocation).

`index` is a borrowed `usize` below `environCount()`; the returned
`[:0]const u8` is borrowed from the process environment and must not be
freed. Out-of-range indices are invalid input; use `environCount` as the
bound. Not cancellation-aware.


### `fn getcwd(`buffer`)`

Write the current working directory into `buffer`.

`buffer` is a mutable borrowed `[]u8` filled in place; no allocation.
Returns `Some(length)` on success or `null` when the buffer is too small or
the cwd cannot be resolved. For an owned copy use `cwdAlloc`.


### `fn chdir(`path`)`

Change the process's current working directory.

`path` is a borrowed NUL-terminated string. Returns `true` on success and
`false` when the directory does not exist or is not accessible. This mutates
process-wide state, so callers that share the process must coordinate;
relative paths elsewhere are re-resolved after the call. Not
cancellation-aware.


### `fn hasEnv(`name`)`

True when `name` is present in the environment.

`name` is a borrowed NUL-terminated string; no allocation. Shorthand for
`env(name) != null` when only presence matters.


### `fn envOwned(`allocator, name`)`

Copy the value of `name` into caller-allocated storage.

`allocator` is a borrowed `*const dyn Allocator` that owns the result;
`name` is a borrowed NUL-terminated string. Returns `?[]u8`: `null` when the
variable is unset, otherwise an owned copy the caller frees with
`allocator.free(u8, value)` (a `[]u8`, not `[:0]`). Fails with
`error.OutOfMemory` only when the variable exists and the copy cannot be
allocated. Not cancellation-aware.


### `fn envOr(`name, fallback`)`

The value of `name`, or `fallback` when it is unset.

Both `name` and `fallback` are borrowed NUL-terminated strings; the result
is one of them (borrowed) and must not be freed. Convenient for defaults
such as `envOr("PORT", "8080")`. No allocation; not cancellation-aware.


### `fn exit(`code`)`

Terminate the process with `code`, without running normal cleanup.

`code` is a `u8` passed to C `exit`, so it becomes the process exit status
(0–255). Never returns, so it has type `void` only because the bootstrap
compiler has no `noreturn` function-type spelling here in practice — treat
it as diverging. This does not unwind Ara resources or run shutdown hooks;
register cleanup with `registerShutdown` or run `App.shutdown` first if it
must run.


### `fn exitClean(`code`)`

Run every registered shutdown hook, then terminate with `code`.

`exit` skips shutdown hooks on purpose; this is the "flush, then leave"
variant for code that decides to quit before `main` returns (a fatal
configuration error, a `SHUTDOWN` command). Hooks run on the calling thread
in reverse registration order, exactly as `App.shutdown` would. Never
returns.


### `fn exitWith(`code, message`)`

Print `message` to stderr through the ambient console, then exit `code`.

`message` is a borrowed `[]const u8`; `code` becomes the process status.
Never returns. The console path is the capability `eprint`, so this is
available whenever `context` is (which is always in hosted code). If the
message must reach the user even with a broken console, use `writeStderr`
followed by `exit` instead.


### `fn fatal(`message`)`

Print `message` to stderr and exit with status `1`.

Equivalent to `exitWith(1, message)`. `message` is borrowed; the function
never returns. The canonical one-line error path for small tools.


### `fn print(`message`)`

Write `message` to the ambient console's stdout.

`message` is a borrowed `[]const u8`; no allocation and no return value.
Not fallible: a write error is silently dropped by the console
implementation, so use `writeStdout` when you must observe failure. Safe
from any thread; not cancellation-aware.


### `fn eprint(`message`)`

Write `message` to the ambient console's stderr.

`message` is a borrowed `[]const u8`; no allocation and no return value, and
not fallible. The console path prepends no formatting; see `logger()` for
leveled output. Safe from any thread; not cancellation-aware.


### `fn sleepNanos(`nanos`)`

Block the calling thread for `nanos` nanoseconds on the ambient clock.

`nanos` is a signed count; a non-positive value returns immediately. The OS
may round up to its timer resolution. No allocation; not cancellation-aware,
so a cancelled task cannot observe cancellation while sleeping.


### `fn sleepMillis(`millis`)`

Block the calling thread for `millis` milliseconds on the ambient clock.

`millis` is an unsigned count multiplied into nanoseconds; a value large
enough to overflow `i64` nanoseconds is truncated, so keep it below roughly
106 days. No allocation; not cancellation-aware.


### `fn nowNanos(``)`

Wall-clock time in nanoseconds since the Unix epoch.

Takes no parameters and allocates nothing. The wall clock can jump (NTP,
manual changes), so use it only for user-facing timestamps — never for
elapsed-time measurement; use `monotonicNanos` for that.


### `fn monotonicNanos(``)`

Monotonic time in nanoseconds since an unspecified origin.

Takes no parameters and allocates nothing. Only differences between two
readings are meaningful; the clock never goes backward. This is the correct
source for deadlines, timeouts, and `sleepUntil`.


