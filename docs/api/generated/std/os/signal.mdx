---
title: "std.os.signal"
description: "Generated API reference for std.os.signal."
sidebar:
  label: "std.os.signal"
---

# API Reference: `std.os.signal`

Source: `os/signal.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

POSIX signals: catching, ignoring, restoring, consuming, and waiting for
them in an event loop, plus safe ways to send them.

A *signal* is a small notification the operating system delivers to a
process: `SIGINT` when you press Ctrl-C, `SIGTERM` when something asks the
process to stop, `SIGHUP` to ask a daemon to reload, `SIGPIPE` when you write
to a closed connection, `SIGCHLD` when a child exits. By default most of them
end the program. A server wants to stop cleanly instead.

The difficulty is that a signal handler can run **between any two
instructions** of your program, so it may do almost nothing: no allocation,
no locks, no printing. This module's handler does exactly two safe things:

1. it sets a bit in a process-wide *pending set* with one atomic operation, and
2. (optionally) writes the signal number into a pipe, so an event loop blocked
in `std.os.poller` wakes up.

Your code then reacts in ordinary code by *consuming* the bit (`take`,
`takeAny`), where everything is allowed.

## The two ways to react

**Poll a flag** (simple programs, or loops that wake up regularly anyway):

```ara
const signal = @import("std.os.signal");

fn main() u8 {
signal.catchSignal(signal.number(.terminate), .{ .restart = false }) catch return 1;
_ = signal.raise(signal.number(.terminate));     // pretend someone sent SIGTERM
if (!signal.take(signal.number(.terminate))) return 2;
if (signal.take(signal.number(.terminate))) return 3;   // consumed: only once
return 0;
}
```

**Wait for it as an event** (servers): register `watchFd()` with a
`std.os.poller.Poller`. The descriptor becomes readable the moment a caught
signal arrives, so the loop wakes for the signal itself instead of at its next
timeout. Then call `readWatched()` until it returns `null`:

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

## Rules worth knowing

- **Signals coalesce.** The pending set is one bit per signal, so several
`SIGHUP`s that arrive before you look are reported once. Count in your own
code if you need counts.
- **The pending set is process-wide and consumed by reading.** `take` returns
`true` once and clears the bit, so if two parts of a program take the same
signal, whichever asks first gets it. Take signals in one place (your main
loop) and pass the decision on.
- **Restart or interrupt.** With `.restart = false` (the default for the
helpers here) a signal interrupts a blocking system call, which then fails
with `EINTR`; `std.os.poller.wait` returns `0` in that case. With
`.restart = true` the kernel resumes the call. Library I/O helpers such as
`std.os.fd.readSome` retry on `EINTR`, so a loop stuck inside one only
notices a signal when data arrives; wait with the poller instead.
- **`SIGKILL` and `SIGSTOP` cannot be caught or ignored**; `catchSignal` fails
with `error.Uncatchable`.
- **Spawned children start clean.** An ignored signal normally survives
`exec`; `std.os.process_spawn` resets every signal to its default and clears
the blocked mask in the child.
- **Threads.** Handlers are process-wide and run on whichever thread the
kernel picks; everything here is safe from any thread. (Blocking signals on
all but one thread, or reading `siginfo`, is not offered: the C `sigset_t`
type cannot be imported yet, OLA-1911.)
- **A server should ignore `SIGPIPE`** (`ignorePipe`), or write to sockets
with `std.os.fd.sendSome`, which never raises it.
- **Windows** provides `SIGINT` and `SIGTERM` through the C runtime (`signal`
and `raise`). Signals that do not exist on Windows (`SIGHUP`, `SIGPIPE`,
`SIGUSR1`, etc.) have `number(...) == -1`; `catchReload()` and
`ignorePipe()` are successful no-ops there, while `watchFd()` / `send()` /
`sendGroup()` fail with `error.Failed`.

The module calls the C library (`signal.h`) directly; it needs no runtime
shim.

---

## Structs

### `const CatchOptions = struct`

How a caught signal interacts with blocking system calls.


**Fields:**

- `restart`

## Functions

### `fn number(`sig`)`

The signal number for `sig` on this operating system (`-1` on Windows for
POSIX-only signals; Windows supports `.interrupt` (`SIGINT`) and
`.terminate` (`SIGTERM`)).


### `fn name(`sig`)`

Human-readable name for a signal number, for logs (`"SIGTERM"`); `"signal"`
for numbers without a common name here.


### `fn bitOf(`sig`)`

### `fn araba_std_signal_handler(`sig`)`

The one handler for every caught signal. It must stay async-signal-safe: an
atomic bit-set and one `write`, with `errno` saved and restored so the
interrupted code does not see it change.


### `fn claimHandler(`pointer`)`

### `fn handlerFromBits(`bits`)`

A handler value from its integer encoding (`0` is `SIG_DFL`, `1` is `SIG_IGN`
on every supported platform), because the C macros are casts of integers and
are not importable as values.


### `fn check(`sig`)`

### `fn install(`sig, handler, restart`)`

### `fn catchSignal(`sig, options`)`

Catch signal number `sig`: from now on it sets its bit in the pending set
(and wakes `watchFd`) instead of running its default action. Take it with
`take`/`takeAny`. Fails with `Uncatchable` for `SIGKILL`/`SIGSTOP`.


### `fn catchSignals(`signals, options`)`

Catch several signals with the same options; stops at the first failure.


### `fn ignoreSignal(`sig`)`

Ignore `sig`: the kernel discards it and it is never reported. (An ignored
signal is inherited across `exec` by ordinary children; `process_spawn`
resets it.) Fails with `Uncatchable` for `SIGKILL`/`SIGSTOP`.


### `fn restoreDefault(`sig`)`

Restore `sig`'s default action (for `SIGTERM`, terminate the process).


### `fn take(`sig`)`

Whether `sig` has been caught since it was last taken; clears it. Returns
`true` at most once per arrival (arrivals before a `take` merge).


### `fn takeAny(``)`

The lowest-numbered pending signal, cleared, or `null` if none is pending.
Call in a loop to drain everything.


### `fn pendingMask(``)`

The set of pending signals as a bit mask (bit `n - 1` is signal `n`),
without clearing anything.


### `fn clearPending(``)`

Discard everything pending.


### `fn watchFd(``)`

A descriptor that becomes readable whenever a caught signal arrives; register
it with a `std.os.poller.Poller` for reading. The first call creates a
non-blocking pipe that the handler writes the signal number into; later calls
return the same descriptor. The descriptor belongs to this module for the
life of the process: do not close it.


### `fn readWatched(``)`

The next signal number the handler has written to the watch descriptor, or
`null` if none is waiting. Never blocks. Call it until it returns `null` after
the poller reports `watchFd()` readable. (This reports each *arrival*; for the
coalesced "did it happen" view use `take`.)


### `fn raise(`sig`)`

Send `sig` to the current process (the C `raise`). Returns true on success.


### `fn send(`pid, sig`)`

Send `sig` to the **single process** `pid` (which must be positive). Use
`sig == 0` to test whether the process exists. This is the safe form of
`kill`: it cannot reach a process group by accident. On Windows POSIX
process signaling does not exist and this returns `error.Failed`.


### `fn sendGroup(`pgid, sig`)`

Send `sig` to every process in the process group `pgid` (which must be
positive). Returns `error.Failed` on Windows.


### `fn kill(`pid, sig`)`

The raw C `kill`: `pid > 0` is one process, `0` is every process in the
caller's group, and `-1` is **every process the caller may signal**. Prefer
`send` / `sendGroup`; this exists for code that needs the full POSIX
meaning. Returns `false` on Windows.


### `fn catchInterrupt(``)`

Catch `SIGINT` and `SIGTERM` (what Ctrl-C and `kill` send). Take them with
`takeInterrupted`.


### `fn takeInterrupted(``)`

True once per delivered `SIGINT`/`SIGTERM` since the previous call. The two
share one answer: you cannot tell Ctrl-C from `kill`.


### `fn catchReload(``)`

Catch `SIGHUP`, the traditional "reload your configuration" signal. Take it
with `takeReload`. Windows has no `SIGHUP`: this is a successful no-op there.


### `fn takeReload(``)`

True once per delivered `SIGHUP` since the previous call.


### `fn ignorePipe(``)`

Ignore `SIGPIPE`, so writing to a closed pipe or socket fails with `EPIPE`
instead of killing the process. A server should do this once at startup.
Windows has no `SIGPIPE`: this is a successful no-op there.


## Enums

### `const Signal = enum`

- `.hangup`
- `.interrupt`
- `.quit`
- `.terminate`
- `.user1`
- `.user2`
- `.alarm`
- `.child`
- `.pipe`
- `.cont`
- `.window_change`

