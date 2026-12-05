---
title: Signals
description: How std.os.signal catches POSIX signals safely, what Windows supports, and the design rule that keeps handlers async-signal-safe.
sidebar:
  label: Signals
---

**Status:** shipped on POSIX; partial on Windows. Source: `std/src/os/signal.ara`. Originally tracked as OLA-127.

A *signal* is a small notification the operating system delivers to a process, such as `SIGINT` when you press Ctrl-C. A handler can run between any two instructions of your program, so it may do almost nothing. `std.os.signal` follows one rule: the handler only sets a bit in a process-wide pending set with an atomic operation, and optionally writes the signal number into a pipe. Your code reacts later, in ordinary code, by consuming the bit.

## Two ways to react

| Style | API | Use it for |
| --- | --- | --- |
| Poll a flag | `catchSignal`, `catchSignals`, then `take(sig)` or `takeAny()` | Simple programs and loops that wake up regularly |
| Wait as an event | `watchFd()` registered with `std.os.poller`, then `readWatched()` until it returns `null` | Servers that block in a poller and must wake for the signal itself |

Convenience wrappers cover the common cases: `catchInterrupt` / `takeInterrupted` (`SIGINT` and `SIGTERM`), `catchReload` / `takeReload` (`SIGHUP`), and `ignorePipe` (`SIGPIPE`). `ignoreSignal` and `restoreDefault` set the disposition directly. `SIGKILL` and `SIGSTOP` cannot be caught and return `error.Uncatchable`.

Sending is also covered: `raise`, `send(pid, sig)`, `sendGroup(pgid, sig)`, and `kill`. Use `number(.terminate)` and the other `Signal` roles instead of literal numbers, because `SIGUSR1` is 10 on Linux and 30 on macOS.

## Windows

Windows provides `SIGINT` and `SIGTERM` through the C runtime. `number` returns `-1` for POSIX-only signals there. Mapping console control events (`CTRL_C_EVENT`, `CTRL_BREAK_EVENT`, `CTRL_CLOSE_EVENT`) through `SetConsoleCtrlHandler` in the `win32` platform package is not done. The module header in `std/src/os/signal.ara` is the authority for the exact Windows behavior.

## Related

- [Platform packages](/docs/design/platform-packages)
- [Standard library](/docs/guide/standard-library)
