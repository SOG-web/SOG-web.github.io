---
title: "Process: App, console, args, env, exit codes"
description: "How a hosted program starts and talks to its operating system: process.App, printing, command-line arguments, environment variables, exit codes, child processes, and shutdown hooks."
sidebar:
  label: Process & App
  icon: settings
  order: 2
---

`runtime.process` is how a running program talks to the outside world: print text, read its command-line arguments and environment variables, say whether it succeeded, and start other programs.

<Status id="runtime.hosted" />

Reach for it in any program that runs on an operating system. Freestanding programs (firmware, kernels) have no `process`.

```ara
const process = @import("runtime.process");
```

## Your first program

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    _ = app;
    process.print("hello\n");
    return 0;
}
```

Run it and the terminal shows `hello`. Then `echo $?` shows `0`.

Three things happen here:

1. `main` takes one parameter, `app: *process.App`. That is the signal to the compiler that you want the hosted startup: it builds an `App`, wires up the heap, console, clock and friends, and passes you a pointer to it. A plain `fn main() u8` skips all of that, and then none of the ambient accessors (`process.print`, `process.allocator()`, ...) are available.
2. `process.print` writes text to *standard output* (stdout), the stream the terminal shows by default.
3. `return 0` is the *exit code*, explained next.

## Exit codes, from zero

When a program ends, it hands the operating system one small number: its *exit code* (also called exit status). Whatever launched the program, a shell, a build script, a CI job, reads that number to find out what happened.

- `0` means success. Every other value means some kind of failure.
- The number is a single byte, so the useful range is `0` to `255`.
- In a POSIX shell the last exit code is in `$?`. `./app && echo ok` runs `echo` only when the code was `0`.

Ara turns the return value of `main` into the exit code. A `u8` is used as is:

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    _ = app;
    var args = process.args();
    _ = args.next();
    if (args.next()) |name| {
        process.print("hello, ");
        process.print(name);
        process.print("\n");
        return 0;
    }
    process.eprint("usage: greet NAME\n");
    return 2;
}
```

Run as `./greet Ada`: prints `hello, Ada` and exits `0`. Run as `./greet`: prints the usage line to stderr and exits `2`.

The full set of `main` return types:

| `main` returns | Exit code |
| --- | --- |
| an integer (`u8`, `i32`, ...) | the value |
| `void` | `0` |
| `noreturn` | `main` never returns, so there is no code |
| `E!T` (an error union: a value that is either a result or an error) | on success, the code of the `T` payload; on error, prints `error: <name>` to stderr and exits `1` |
| `?T` (an optional: a value or `null`) | on a value, the code of the payload; on `null`, exits `1` |
| a type with a `toExitCode` method (`std.process.ExitStatus`) | whatever that method returns |

Anything else is rejected at compile time with diagnostic `A3001`. See [Chapter 1: Basics](/docs/guide/basics#entry-point) for the same table with runnable examples.

### Conventional codes

Nothing forces these numbers, but tools expect them.

| Code | Meaning |
| --- | --- |
| `0` | success |
| `1` | general failure (also what an unhandled error or `null` from `main` produces) |
| `2` | wrong command-line usage |
| `128 + n` | killed by signal `n` (a shell reports `134` for `abort`, which is signal 6) |

### Exiting early

Sometimes you decide to stop in the middle of the program. These functions end the process immediately:

| Function | What it does | Can fail | Allocates |
| --- | --- | --- | --- |
| `exit(code: u8)` | ends the process; skips shutdown hooks | no | no |
| `exitClean(code: u8)` | runs the shutdown hooks, then ends the process | no | no |
| `exitWith(code: u8, message)` | prints `message` to stderr, then `exit(code)` | no | no |
| `fatal(message)` | `exitWith(1, message)` | no | no |

Their declared return type is `void`, so the compiler does not know they never come back. Put a `return` after them:

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    _ = app;
    if (!process.hasEnv("HOME")) {
        process.exitWith(3, "HOME is not set\n");
        return 3;
    }
    return 0;
}
```

`exit` does not unwind: values with a `drop fn` in the current stack frames are not dropped, and shutdown hooks do not run. Prefer `return code` from `main` when you can, and `exitClean` when you cannot.

## Printing: the console

The *console* is the pair of text streams every terminal program has: stdout for results and stderr for diagnostics. Keeping them apart lets a user write `./app > out.txt` and still see the error messages.

| Call | Stream | Can fail | Allocates |
| --- | --- | --- | --- |
| `process.print(text)` | stdout | no (errors are dropped) | no |
| `process.eprint(text)` | stderr | no (errors are dropped) | no |

`text` is a `[]const u8`. There is no formatting: `print` writes exactly the bytes you give it, so add your own `\n`. For output where a failed write matters (a closed pipe, a full disk), use `process.writeStdout(bytes)` or `writeStderr(bytes)`. They return `false` when the write failed.

`app.console` and `process.console()` are the same console, seen through the `std.io.Console` interface. Pass that interface to code that should not care whether it prints to a terminal or to a test buffer.

## Command-line arguments

Arguments are the words after the program name: in `./greet Ada`, the program receives `./greet` and `Ada`. The first entry is always the program name.

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `args()` | iterator; `next()` returns `?[:0]const u8` | no | no; each string is borrowed from the process |
| `argCount()` | number of arguments, program name included | no | no |
| `arg(i)` | argument `i`; check `i < argCount()` first | no | no; borrowed |
| `programName()` | argument `0` | no | no; borrowed |
| `argsAlloc(allocator)` | owned copy of every argument | `OutOfMemory` | yes; free with `freeArgs(allocator, list)` |

Borrowed strings stay valid for the whole run. Never free them.

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    _ = app;
    var args = process.args();
    var seen: usize = 0;
    while (args.next()) |argument| {
        process.print(argument);
        process.print("\n");
        seen = seen + 1;
    }
    return if (seen > 1) 0 else 1;
}
```

Run as `./app one two`: prints the program path, `one`, and `two`, one per line, and exits `0`. With no arguments it exits `1`.

## Environment variables

*Environment variables* are named strings the parent process passes down (`HOME`, `PATH`, `NO_COLOR`). Lookups take a NUL-terminated name; a string literal already is one.

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `env(name)` | value, or `null` when unset | no | no; borrowed, never free |
| `envOr(name, fallback)` | value, or `fallback` | no | no; borrowed |
| `hasEnv(name)` | is it set | no | no |
| `envOwned(allocator, name)` | owned copy of one value | `OutOfMemory` | yes; free with `allocator.free(u8, value)` |
| `envMap(allocator)` | owned `NAME=value` entries | `OutOfMemory` | yes; free with `freeEnvMap(allocator, map)` |
| `expandEnv(allocator, text)` | replaces `$NAME`, `${NAME}`, `$$` | `OutOfMemory` | yes; free with `allocator.free(u8, result)` |
| `cwdAlloc(allocator)` | owned current directory | returns `null` on failure | yes; free with `allocator.free(u8, dir)` |
| `getcwd(buffer)` / `chdir(path)` | no-allocation forms | `null` / `false` | no |

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    _ = app;
    const out_dir = process.envOr("OUT_DIR", "./out");
    process.print("writing to ");
    process.print(out_dir);
    process.print("\n");
    if (process.hasEnv("NO_COLOR")) {
        process.print("color is off\n");
    }
    return 0;
}
```

Host facts live next to these: `pid`, `ppid`, `uid`, `gid`, `homeDir`, `tempDir`, `hostname(buffer)`, `cpuCount`, `totalMemory`, `pageSize`, and `maxOpenFiles`. `homeDir` returns `null` when unset; `tempDir` always returns a path.

## What `App` is

`App` is a struct holding every capability the runtime provides. A *capability* is the right to do one kind of thing (allocate memory, read the clock, list a directory), held as a value you can pass around or replace.

| Field | Type seen through | Use it for |
| --- | --- | --- |
| `allocator` | `*const dyn Allocator` | heap memory; see [Memory & allocators](/docs/api/std/memory) |
| `console` | `*const dyn Console` | `print` and `eprint` |
| `clock` | `*const dyn Clock` | `nowNanos`, `monotonicNanos`, `sleepNanos` |
| `random` | `*dyn Random` | `fill(buffer)` |
| `environment` | `*const dyn Environment` | environment variables, working directory |
| `fs` | `*const dyn Fs` | files; see [Filesystem](/docs/api/std/fs) |
| `spawner` | `*const dyn ProcessSpawner` | child processes (`Command` uses it) |
| `io` | `*const dyn Io` | the async executor; see [Async](/docs/api/runtime/async) |
| `logger` | `*const Logger` | leveled messages |
| `shutdown` | `?*ShutdownState` | the shutdown-hook table |

The `sys_*` fields next to them (`sys_console`, `sys_clock`, ...) hold the concrete OS-backed implementations. You rarely touch them.

Only `main` receives the `*App`. Every other function reaches the same capabilities through accessors, with no extra parameter: `process.allocator()`, `process.console()`, `process.clock()`, `process.random()`, `process.environment()`, `process.fs()`, `process.spawner()`, `process.io()`, `process.logger()`, and `process.current()` for the whole `*const App`. Behind the scenes every function that uses them inherits a hidden read-only `context` pointing at the `App`, so code can also read `context.allocator`, `context.console`, `context.clock`, and the rest directly (see [Ambient Context](/docs/language-reference/ambient-context)).

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    const started = app.clock.monotonicNanos();
    var bytes: [8]u8 = [0];
    app.random.fill(bytes[..]);
    app.console.print("capabilities ok\n");
    if (process.clock().monotonicNanos() < started) return 1;
    return 0;
}
```

Because `main` owns the mutable `*App`, it can replace a field, for example point `app.console` at a test double before calling the rest of the program. The accessors then see the replacement.

### How startup and shutdown work

1. The compiler wraps your `main` in the C entry point `main(argc, argv)`.
2. It publishes the argument list, so `args()` works from the very start.
3. It calls `App.startup`: installs the heap, wires each interface to its OS implementation, builds the async executor and the logger, and allocates a table for 16 shutdown hooks.
4. It calls your `main`.
5. It calls `App.shutdown`, which runs the hooks in reverse order of registration, then returns your exit code.

`App.useNativeHeap` re-asserts the default heap. It is idempotent and rarely needed.

## Time and sleeping

| Name | What it does |
| --- | --- |
| `nowNanos()` | wall-clock time, nanoseconds since 1970. Can jump when the system clock changes: use it for timestamps only |
| `monotonicNanos()` | steady clock with an arbitrary origin. Subtract two readings to measure elapsed time |
| `sleepNanos(n)` / `sleepMillis(n)` | block this thread. Not interruptible by task cancellation |
| `sleepUntil(deadline_ns)` | block until a `monotonicNanos` deadline |
| `randomBytes(dest)` | fill `dest` from the ambient generator |

## Child processes: `Command`

A `Command` describes a program to run: the argument vector (element 0 is the program), plus optional working directory, environment, and stdin data. It stores references, so the vector must outlive it, and it owns no memory.

| Method | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `Command.new(argv)` | describe a command | no | no |
| `withCwd`, `withEnv`, `withClearEnv`, `withStdinData`, `withNewProcessGroup`, `withStdio` | return a modified copy | no | no |
| `run(allocator)` | inherit stdio, wait, return the `Term` | `SpawnError` | no |
| `output(allocator)` | capture stdout and stderr together | `SpawnError` | yes; free `out.bytes` with `allocator.free(u8, out.bytes)` |
| `outputSplit(allocator)` | capture stdout and stderr separately | `SpawnError` | yes; free `stdout` and `stderr` |
| `start(allocator)` | return a `Child` you must wait on | `SpawnError` | child handle |
| `runTimeout(allocator, timeout_ms)` | wait up to the timeout, then terminate | `SpawnError` (`Timeout`) | no |

```ara
const process = @import("runtime.process");

pub fn main(app: *process.App) u8 {
    var argv: [2][:0]const u8 = ["/bin/echo", "hello"];
    const out = process.Command.new(argv[..]).output(app.allocator) catch return 1;
    defer app.allocator.free(u8, out.bytes);
    process.print(out.bytes);
    return 0;
}
```

Prints `hello` and exits `0`. `output` drains the pipe to the end before waiting, so large output cannot deadlock. `out.term` holds the child's exit code; `Term.success()` is true for code `0`.

`runCommand`, `captureCommand`, `captureCommandSplit`, and `spawnCommand` are the same operations using the ambient allocator.

## Logging

`process.log(level, message)` writes `[INFO] message` to stderr through the console. Levels are `.Debug`, `.Info`, `.Warn`, `.Error`; the default threshold is `Info`, so `Debug` lines are dropped. `process.logger()` returns the `Logger` for finer control; see [Logging](/docs/api/std/log).

## Shutdown hooks

A *shutdown hook* is a `fn() void` you want run when the program ends, for example to flush a buffer.

```ara
const process = @import("runtime.process");

var cleaned: bool = false;

fn cleanup() void {
    cleaned = true;
}

pub fn main(app: *process.App) u8 {
    _ = app;
    if (!process.registerShutdown(&cleanup)) return 1;
    if (process.shutdownCount() != 1) return 2;
    process.runShutdownHooks();
    if (!cleaned) return 3;
    return 0;
}
```

`registerShutdown` returns `false` instead of allocating when all 16 slots are in use. Hooks run last-in, first-out. The table is emptied as it drains, so running it twice is safe.

## Binary-safe standard input and output

| Name | What it does | Can fail |
| --- | --- | --- |
| `readStdin(dest)` | read up to `dest.len` bytes; returns the count | `0` means end of input or an error |
| `writeStdout(data)` / `writeStderr(data)` | write all bytes, retrying short writes | returns `false` on failure |

They never allocate. For `Reader`/`Writer` adapters and line reading, see [Streams](/docs/api/runtime/streams).

## Common patterns

- **Accept an allocator, do not reach for the ambient one, in library code.** `main` passes `app.allocator` down; helpers take a `*const dyn Allocator` parameter. Tests can then pass a different one.
- **Return the exit code from `main`**, and use `exitWith(2, "usage: ...\n")` plus `return 2` for argument errors.
- **Send results to stdout and complaints to stderr.**

## Pitfalls

- A program declared `fn main() u8` has no `App` startup, so it must not call the ambient accessors (`process.print`, `process.allocator()`, ...). Take `app: *process.App` whenever you use `process`.
- `exit` skips destructors (`drop fn`) and shutdown hooks. Use `exitClean` or return from `main`.
- Borrowed strings (`arg`, `env`, `homeDir`) must not be freed. Owned ones (`argsAlloc`, `envOwned`, `envMap`) must be freed with the matching call.
- `print` hides write errors. If a closed pipe must be detected, use `writeStdout`.
- `arg(i)` does not check `i`; compare with `argCount()` or use `args()`.

## Full API

Every declaration with its signature: [runtime.process](/docs/api/generated/runtime/process).

Related: [Runtime overview](/docs/api/runtime), [Lifecycle](/docs/api/runtime/lifecycle), [Panic](/docs/api/runtime/panic).
