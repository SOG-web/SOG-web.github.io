---
title: Operating system capabilities
description: std.os — environment variables, child processes, signals, terminals, dynamic loading, file-descriptor helpers, and a poller for event-driven servers.
sidebar:
  label: OS
  icon: settings
  order: 8
---

`std.os` is the part of the standard library that talks to the operating system
about the running program itself: its environment, the programs it starts, the
signals it receives, the terminal it runs in, and the libraries it loads. It also
holds the low-level file-descriptor helpers and the poller that sockets and files
build on.

## When to reach for it

| You need | Use |
| --- | --- |
| Read an environment variable, the working directory, the process id | `std.os.environment` |
| Run another program and read its output | `std.os.process_spawn` |
| React to Ctrl-C, `SIGTERM`, or a reload signal | `std.os.signal` |
| Detect a terminal, read its size, color, or raw keys | `std.os.tty` |
| Non-blocking reads and writes on a descriptor | `std.os.fd` |
| Wait on many sockets or pipes from one thread | `std.os.poller` |
| Load a shared library or a plugin at run time | `std.os.dl` |
| Files and directories | [`std.fs`](/docs/api/std/fs) |
| Sockets | [`std.net`](/docs/api/std/net) |
| Facts about the compile target (Linux or macOS) | [`std.platform`](/docs/api/std/platform) |

Import the leaf you use. The compiler does not re-export these through the `std`
root.

## Import

```ara
const environment = @import("std.os.environment");
const process_spawn = @import("std.os.process_spawn");
const signal = @import("std.os.signal");
const tty = @import("std.os.tty");
const fd = @import("std.os.fd");
const poller = @import("std.os.poller");
const dl = @import("std.os.dl");
```

## A first example

This program sets an environment variable, reads it back, and removes it. It exits
with `0` when every step works.

```ara
const environment = @import("std.os.environment");

fn main() u8 {
    if (!environment.setenv("ARABA_API_DEMO", "1")) return 1;
    const value = environment.env("ARABA_API_DEMO") orelse return 2;
    if (!environment.unsetenv("ARABA_API_DEMO")) return 3;
    if (value.len != 1 or value[0] != 49) return 4;
    return 0;
}
```

`env` returns a borrowed, zero-terminated slice of the process's own storage: do not
free it, and do not keep it across a `setenv` or `unsetenv`. `setenv`, `unsetenv`,
and `chdir` change state for the whole process, so they affect every thread.

## Key types and functions

A *file descriptor* is the small integer the operating system gives you for an open
file, socket, or pipe. Most of this module speaks in descriptors as plain `i32`
values; whoever opened one closes it.

| Leaf | Public surface | Ownership and allocation |
| --- | --- | --- |
| `environment` | `env`, `setenv`, `unsetenv`, `environCount`, `environAt`, `getcwd`, `chdir`, `getPid`, `getPpid`, `getUid`, `getGid`, `hostname`, `homeDir`, `tempDir`; the `Environment` interface and `OsEnvironment` | Lookups borrow process storage. `getcwd` and `hostname` write into your buffer and return `?usize`. |
| `process_spawn` | `Child`, `SpawnConfig`, `SpawnOptions`, `Stdio`, `Term`, `Output`, `CollectedOutput`, `Pipe`, `SpawnError`; `exec`, `execOutput`, `execCapture`, `system`, `createPipe`, `closeFd`, `readFd`, `writeFd`; the `ProcessSpawner` interface and `OsProcessSpawner` | `Child` stops and reaps its process on drop unless it was waited or detached. `Output.bytes` and `CollectedOutput.stdout`/`stderr` are yours to free. |
| `signal` | `Signal`, `SignalError`, `CatchOptions`; `number`, `name`, `catchSignal`, `catchSignals`, `ignoreSignal`, `restoreDefault`, `take`, `takeAny`, `pendingMask`, `clearPending`, `watchFd`, `readWatched`, `raise`, `send`, `sendGroup`, `kill`, `catchInterrupt`, `takeInterrupted`, `catchReload`, `takeReload`, `ignorePipe` | Handlers only set flags. You act on them later in ordinary code. |
| `tty` | `isatty`, `stdinIsTty`, `stdoutIsTty`, `stderrIsTty`, `size`, `fdSize`, `colorEnabled`, `colorDepth`, `colorDepthFor`, `paint`, `format`, `decodeKey`, `Key`, `KeyKind`, `RawMode`, `ColorDepth`, ANSI constants (`RED`, `BOLD`, `RESET`, `CLEAR_SCREEN`, ...); the `Terminal` interface and `OsTerminal` | `RawMode` restores the terminal on drop. `paint` and `format` write into your buffer. |
| `fd` | `FdError`, `Pipe`; `setNonBlocking`, `isNonBlocking`, `setCloseOnExec`, `readSome`, `writeSome`, `sendSome`, `pipe`, `fromErrno`, `close` | Whoever opened a descriptor closes it. |
| `poller` | `Poller`, `Interest`, `Event`, `Backend`, `Waker`, `PollError` | `Poller` and `Waker` close their descriptors on drop. Registered descriptors stay yours. |
| `dl` | `DlHandle`, `Plugin(Api)`, `Scope`, `DlError`; `dlopen`, `dlopenScoped`, `loadPlugin`, `dlerror`, `lastMissingSymbol`, `lastFailureMessage` | `DlHandle` and `Plugin` unload the library on drop. Symbols you resolve borrow the handle. |

Error sets:

| Set | Cases |
| --- | --- |
| `SpawnError` | `NotFound`, `PermissionDenied`, `InvalidArguments`, `ResourceExhausted`, `Timeout`, `Failed` |
| `SignalError` | `Uncatchable`, `InvalidSignal`, `Failed` |
| `FdError` | `WouldBlock`, `Closed`, `BrokenPipe`, `ConnectionReset`, `Failed` |
| `DlError` | `OpenFailed`, `SymbolMissing`, `VersionMismatch`, `WrongArch`, `MissingDependency`, `Failed` |

## Common patterns

### Descriptors and non-blocking I/O

By default a descriptor is *blocking*: `read` waits until data arrives and `write`
waits until there is room. That suits a program that talks to one peer. A server that
talks to thousands cannot wait on any one of them, so it puts each descriptor in
*non-blocking* mode. Then `read` and `write` return at once, and when there is
nothing to do they fail with `error.WouldBlock` instead of waiting.

| Function | What it does |
| --- | --- |
| `setNonBlocking(fd, enabled)`, `isNonBlocking(fd)` | Switch the mode, or ask for it. |
| `setCloseOnExec(fd, enabled)` | Keep the descriptor out of child processes. |
| `readSome(fd, buffer)` | Read at least one byte. Retries if a signal interrupts it. `Closed` means end of stream. |
| `writeSome(fd, buffer)` | Write as many bytes as fit right now, possibly fewer than `buffer.len`. Send the rest later. |
| `sendSome(fd, buffer)` | `writeSome` for sockets, using `MSG_NOSIGNAL`: a vanished peer is `BrokenPipe` or `ConnectionReset`, not a process-killing `SIGPIPE`. |
| `pipe()` | Two connected descriptors, `read` and `write`. |
| `fromErrno(err)` | The one `errno` to `FdError` mapping the others share. |
| `close(fd)` | Close it. A negative descriptor is ignored. |

```ara
const fd = @import("std.os.fd");

fn main() u8 {
    const p = fd.pipe() catch return 1;
    defer fd.close(p.read);
    defer fd.close(p.write);
    fd.setNonBlocking(p.read, true) catch return 2;

    var buf: [8]u8 = [0];
    // Nothing has been written yet, so a non-blocking read says so
    // instead of freezing the program.
    _ = fd.readSome(p.read, buf[0..]) catch |e| {
        if (e != error.WouldBlock) return 3;
        _ = fd.writeSome(p.write, "hi") catch return 4;
        const n = fd.readSome(p.read, buf[0..]) catch return 5;
        if (n != 2 or buf[0] != 104) return 6;
        return 0;
    };
    return 7;
}
```

### Waiting for many descriptors: `std.os.poller`

An event-driven server is one loop that does this, forever:

```text
   register every socket ──► wait until some are ready ──► serve only those
            ▲                                                    │
            └────────────────────────────────────────────────────┘
```

`Poller` is the "wait until some are ready" part. You register a descriptor with a
*token*, a 64-bit number of your choosing (a client id, an array index). `wait` fills
a slice of `Event` values and gives each ready descriptor's token back, so you never
search for "which client is this".

| Piece | What it is |
| --- | --- |
| `Poller.new(allocator)` | A poller on the best backend: `epoll` on Linux, `poll` elsewhere. `newWithBackend(allocator, .poll)` forces one. `backendName()` reports it. |
| `add(fd, token, interest)` | Start watching. `Interest.read()`, `Interest.write()`, or `Interest.both()`. |
| `modify(fd, token, interest)` | Change what is watched. Switch to `both()` while a reply is only partly written. |
| `remove(fd)` | Stop watching. Do this before closing the descriptor. |
| `wait(events, timeout)` | Block until something is ready or `timeout` passes (`null` waits forever, zero only checks). Returns how many `events` were filled. |
| `Event` | `token`, `readable`, `writable`, `hangup`, `failed`. A hangup or failure also sets `readable`, so reading whenever `readable` is set will discover them. |
| `Waker` | A pipe registered with the poller. `wake()` is safe from another thread and makes `wait` return its token; `drain()` empties it. |

Two rules make this work:

- **Level-triggered.** While a descriptor still has unread data, every `wait`
  reports it again. You may read part of it and return later.
- **Non-blocking descriptors.** Put every polled descriptor in non-blocking mode so
  one slow client cannot stall the loop.

`wait` returns `0` both on timeout and when a signal interrupts it, so a loop can
check a shutdown flag on every pass. A `Poller` is not thread-safe; use one per
thread.

The program below is a complete one-thread server and its client, unrolled so each
step is visible: accept a connection, wait for it to send data, and echo it back.

```ara
const alloc = @import("std.mem.alloc");
const poller = @import("std.os.poller");
const socket = @import("std.net.socket");
const time = @import("std.time.time");

const listener_token: u64 = 0;
const client_token: u64 = 1;

/// Accept one waiting connection, if any. (A stream is a resource, so it is
/// handed back with `move`.)
fn acceptOne(listener: *const socket.TcpListener) ?socket.TcpStream {
    const result = listener.tryAccept() catch return null;
    return move result;
}

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &gpa;
    var events = poller.Poller.new(allocator) catch return 1;

    // A listening socket on any free port, watched for incoming clients.
    var listener = socket.TcpListener.bind("127.0.0.1", 0, 16) catch return 2;
    listener.setNonBlocking(true) catch return 3;
    events.add(listener.fd(), listener_token, poller.Interest.read()) catch return 4;

    // A client in the same program, so the example is self-contained.
    var client = socket.TcpStream.connect("127.0.0.1", listener.localPort(), null) catch return 5;
    defer client.close();
    client.writeAll("ping") catch return 6;

    var ready: [8]poller.Event = undefined;

    // 1. The listener becomes readable when a client is waiting.
    var n = events.wait(ready[0..], time.Duration.fromSecs(2)) catch return 7;
    if (n != 1 or ready[0].token != listener_token) return 8;
    var conn = acceptOne(&listener) orelse return 9;
    defer conn.close();
    events.add(conn.fd(), client_token, poller.Interest.read()) catch return 10;

    // 2. The connection becomes readable when the client's bytes arrive.
    n = events.wait(ready[0..], time.Duration.fromSecs(2)) catch return 11;
    if (n != 1 or ready[0].token != client_token) return 12;
    var buf: [16]u8 = [0];
    const got = conn.readSome(buf[0..]) catch return 13;

    // 3. Echo them back.
    _ = conn.writeSome(buf[0..got]) catch return 14;
    var reply: [16]u8 = [0];
    const r = client.readResult(reply[0..]) catch return 15;
    if (r != 4 or reply[0] != 112) return 16; // "ping"
    return 0;
}
```

The shape of a real server loop (fill in your own connection table):

```ara
const poller = @import("std.os.poller");
const socket = @import("std.net.socket");
const signal = @import("std.os.signal");
const time = @import("std.time.time");

fn serve(events: *poller.Poller, listener: *const socket.TcpListener) void {
    var ready: [128]poller.Event = undefined;
    while (!signal.takeInterrupted()) {
        const n = events.wait(ready[0..], time.Duration.fromMillis(100)) catch return;
        var i: usize = 0;
        while (i < n) {
            if (ready[i].token == 0) {
                // The listener: accept with `tryAccept` until it returns null,
                // set up a connection record, and `events.add` the new socket.
                _ = listener;
            } else {
                // A client: `readSome` until WouldBlock, parse what arrived,
                // queue a reply; on `Closed` or `failed`, `remove` and close.
            }
            i = i + 1;
        }
        // Housekeeping that must run even when nothing is ready (expiring
        // timers, flushing logs) goes here: that is why `wait` has a timeout.
    }
}

fn main() u8 {
    // A real program binds a listener, adds it to a Poller, and calls `serve`.
    return 0;
}
```

### Signals

A *signal* is a small message the operating system delivers to a process: Ctrl-C
sends `SIGINT`, a shutdown request sends `SIGTERM`. `std.os.signal` calls the C
library directly. The handler does only two things that are safe inside a handler:
it sets a bit in a process-wide *pending set* with one atomic operation, and, if you
asked, writes the signal number into a pipe. Your code reacts later, in ordinary
code, by *consuming* the bit.

| Function | What it does |
| --- | --- |
| `number(.terminate)`, `name(n)` | The number for a named signal on this OS (`SIGUSR1` is 10 on Linux, 30 on macOS), and a log name for a number. |
| `catchSignal(n, .{ .restart = false })`, `catchSignals(list, opts)` | Start recording signal `n`. `restart = false` lets it interrupt a blocking call; `true` resumes the call. `SIGKILL` and `SIGSTOP` fail with `Uncatchable`. |
| `ignoreSignal(n)`, `restoreDefault(n)` | Discard the signal, or put back its default action. |
| `take(n)`, `takeAny()`, `pendingMask()`, `clearPending()` | Consume pending signals. Arrivals before a `take` coalesce. |
| `watchFd()`, `readWatched()` | A descriptor for a `Poller` that becomes readable when a caught signal arrives, and the reader for it. |
| `send(pid, n)`, `sendGroup(pgid, n)`, `raise(n)` | Send a signal. `send` accepts only a single positive pid. |
| `kill(pid, n)` | The raw call: `0` and `-1` mean whole groups. Returns `bool`. |
| `catchInterrupt()` and `takeInterrupted()`, `catchReload()` and `takeReload()`, `ignorePipe()` | Ready-made policies for `SIGINT` plus `SIGTERM`, `SIGHUP`, and `SIGPIPE`. |

```ara
const signal = @import("std.os.signal");
const poller = @import("std.os.poller");
const alloc = @import("std.mem.alloc");
const time = @import("std.time.time");

fn main() u8 {
    var events = poller.Poller.new(alloc.defaultAllocator()) catch return 1;
    const term = signal.number(.terminate);
    signal.catchSignal(term, .{ .restart = false }) catch return 2;
    const wake = signal.watchFd() catch return 3;
    events.add(wake, 1, poller.Interest.read()) catch return 4;

    _ = signal.raise(term);

    var ready: [2]poller.Event = undefined;
    const n = events.wait(ready[0..], time.Duration.fromSecs(1)) catch return 5;
    if (n != 1) return 6;
    if ((signal.readWatched() orelse 0) != term) return 7;
    return 0;
}
```

The pending set is process-wide and `take` consumes, so take signals from one place.
`takeInterrupted` answers for both `SIGINT` and `SIGTERM`. A server should call
`ignorePipe()` or write sockets with `std.os.fd.sendSome`. On Windows, only `SIGINT`
and `SIGTERM` work (through the C runtime), `catchReload()` and `ignorePipe()` are
successful no-ops, and `watchFd()`, `send()`, and `sendGroup()` return
`error.Failed`.

### Child processes

A *child process* runs another program in its own address space and reports an exit
status (`Term`) when it ends. `std.os.process_spawn` calls `posix_spawnp` on POSIX
and `CreateProcessW` on Windows, resets every signal handler to its default, and
clears the signal mask, so a parent that ignored `SIGPIPE` does not pass that to its
children.

```ara
const alloc = @import("std.mem.alloc");
const spawn = @import("std.os.process_spawn");
const str = @import("std.text.str");

fn main() u8 {
    var smp = alloc.SmpAllocator {};
    const allocator: *const dyn alloc.Allocator = &smp;

    // 1. Simple run + wait.
    var argv: [1][:0]const u8 = ["/bin/true"];
    var child = spawn.Child.spawn(allocator, argv[..]) catch return 1;
    const term = child.wait() catch return 2;
    if (!term.success()) return 3;

    // 2. Deadlock-free capture with stdin, separated stdout and stderr, and isolated env.
    var custom_env: [1][:0]const u8 = ["ARABA_DOC_VAR=ok"];
    var cfg = spawn.SpawnConfig.default();
    cfg.env = custom_env[..];
    var cap_argv: [3][:0]const u8 = ["/bin/sh", "-c", "cat; printf '%s' \"$ARABA_DOC_VAR\" >&2"];
    const out = spawn.execCapture(allocator, cap_argv[..], cfg, "hello ") catch return 4;
    defer allocator.free(u8, out.stdout);
    defer allocator.free(u8, out.stderr);
    if (!out.term.success()) return 5;
    if (!str.eql(out.stdout, "hello ") or !str.eql(out.stderr, "ok")) return 6;
    return 0;
}
```

| Name | What it does |
| --- | --- |
| `Child.spawn(allocator, argv)`, `spawnWithConfig(allocator, argv, config)`, `spawnEx(allocator, argv, options)` | Start a program. `argv` is a slice of zero-terminated strings; the first is the program. |
| `child.wait()`, `tryWait()`, `waitTimeout(ms)` | Collect the `Term`: block, check without blocking, or block up to a time. |
| `child.terminate(grace_ms)` | `SIGTERM`, then `SIGKILL` if it has not exited after the grace period. |
| `child.kill()`, `forceKill()`, `signal(n)` | Stop it by signal. |
| `child.collectOutput(allocator, stdin_data)` | Feed stdin and read stdout and stderr together. |
| `child.watchFd()` | A descriptor that becomes readable when the child exits, for a `Poller`. |
| `child.detach()` | Let the child outlive the handle. |
| `exec(allocator, argv)`, `execOutput(allocator, argv)`, `execCapture(allocator, argv, config, stdin)` | One-call helpers: run, run and capture combined output, run and capture stdout and stderr separately. |
| `Term` | `exited()`, `signaled()`, `success()`, `code()`, and the fields `exit_code` (`-1` when killed by a signal) and `signal`. |
| `SpawnConfig` | `cwd`, `env` (`"KEY=VAL"` entries), `clear_env`, `stdin`, `stdout`, `stderr` (each an `Stdio`: `.inherit`, `.piped`, `.null_device`, or `.{ .fd = n }`), `new_process_group`. |

For a higher-level builder with `withCwd`, `withEnv`, `withStdinData`, and
`runTimeout`, see `runtime.process.Command`.

### Terminals

`stdoutIsTty()` tells you whether output goes to a person. `colorEnabled()` also
respects the `NO_COLOR` convention. `size()` returns the rows and columns.
`colorDepth()` is `None`, `Basic`, `Ansi256`, or `TrueColor`. The ANSI constants are
escape strings you write yourself. `paint(dest, code, text)` takes the bare numeric
code (for example `"31"` for red), writes `text` wrapped in that code and a reset
into your buffer, and writes plain `text` when color is off. `RawMode.enter(fd)` turns off line editing and echo so you
can read single keys; it returns `null` when `fd` is not a terminal, and the previous
mode is restored when the value is dropped or `leave()` is called. `decodeKey(input)`
turns the bytes of one key press into a `Key`, or `null` if more bytes are needed.

### Dynamic loading

`std.os.dl` is the portable loader. `dlopen(path, lazy)` opens a library, and
`dlopen(null, false)` opens the main program's own symbols. `handle.sym(name)`,
`symOrNull(name)`, and `symTyped(T, name)` look up a symbol; the result borrows the
handle. `loadPlugin(Api, path, expected_abi)` resolves a `plugin_descriptor`
function and checks that the returned `Api`, which must be an `extern struct` whose
first field is `abi_version: u32`, matches `expected_abi`. After a failure,
`lastMissingSymbol()` and `lastFailureMessage()` hold borrowed loader text: read it
before the next loader call. The platform packages (`posix.dl`, `win32.dl`) are
separate and suit code that deliberately targets one OS.

## Pitfalls

- **Wait for every child.** An unreaped child is a zombie. A `Child` dropped without
  `wait`, `tryWait`, `waitTimeout`, or `detach` is stopped and reaped for you, but
  that kills a program you may have wanted to finish.
- **Pipe deadlocks.** Do not feed large stdin and read stdout and stderr one at a
  time. A pipe holds about 64 KiB on Linux, so the child blocks and so do you. Use
  `execCapture` or `collectOutput`, which serve all streams together.
- **Process groups.** Set `new_process_group = true` when the child may start its own
  children, so `kill` reaches the whole tree.
- **Exit code or signal.** Check `term.exited()` before reading `exit_code`; a child
  killed by a signal has `exit_code == -1`.
- **`setenv` and `chdir` are process-wide.** They race with other threads. Pass an
  explicit `cwd` and `env` in `SpawnConfig` instead.
- **Remove before close.** Call `Poller.remove(fd)` before closing a descriptor.
- **Take signals in one place.** The pending set is shared and `take` consumes it.
- **`wait` returning `0` is ambiguous.** It means timeout or an interrupting signal.
  Check your shutdown flag, then loop.
- **Handlers are not code you write.** Do real work after `takeInterrupted()` returns
  `true`, never inside a handler.

## Status

<Status id="std.core" />

Hosted Windows behavior is not yet validated; see
[`CAPABILITIES.md`](../../../CAPABILITIES.md).

## Full API

[std.os](/docs/api/generated/std/os), with the leaves
[environment](/docs/api/generated/std/os/environment),
[process_spawn](/docs/api/generated/std/os/process_spawn),
[signal](/docs/api/generated/std/os/signal),
[tty](/docs/api/generated/std/os/tty),
[fd](/docs/api/generated/std/os/fd),
[poller](/docs/api/generated/std/os/poller), and
[dl](/docs/api/generated/std/os/dl).
