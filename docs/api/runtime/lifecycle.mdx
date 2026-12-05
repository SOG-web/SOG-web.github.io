---
title: Lifecycle
description: Let a long-running program notice Ctrl+C, SIGTERM, and reload requests and shut down cleanly.
sidebar:
  label: Lifecycle
  icon: power
  order: 7
---

`runtime.lifecycle` turns operating-system signals into plain yes/no questions your main loop can ask: "was I asked to stop?" and "was I asked to reload my configuration?".

<Status id="runtime.hosted" />

Reach for it in a service or daemon that must finish its current work before exiting. A short-lived command-line tool does not need it.

```ara
const lifecycle = @import("runtime.lifecycle");
```

## Words you need

- A *signal* is a notification the operating system sends to a process. Ctrl+C sends `SIGINT`, `kill` sends `SIGTERM` by default (both mean "please stop"), and `SIGHUP` conventionally means "reload your configuration".
- A *flag-only handler* does the minimum inside the signal: it sets a flag. Your own code reads the flag later, in ordinary context, where it is safe to allocate and lock.

## A first example

```ara
const process = @import("runtime.process");
const lifecycle = @import("runtime.lifecycle");

var ticks: usize = 0;

fn tick() bool {
    ticks = ticks + 1;
    process.print("working\n");
    return true;
}

pub fn main(app: *process.App) u8 {
    _ = app;
    if (!lifecycle.install()) return 1;
    _ = lifecycle.ignorePipe();
    if (lifecycle.serve(250, &tick)) {
        process.print("stopping on request\n");
    }
    return 0;
}
```

Prints `working` four times a second until you press Ctrl+C, then prints `stopping on request` and exits `0`. `serve` calls `tick`, sleeps 250 milliseconds, and repeats. It stops when `tick` returns `false` or an interrupt arrives, and returns `true` only for the interrupt.

## Key functions

| Name | What it does | Can fail | Allocates |
| --- | --- | --- | --- |
| `install()` | catch `SIGINT`/`SIGTERM` (stop) and `SIGHUP` (reload) | returns `false` if the platform refuses | no |
| `ignorePipe()` | ignore `SIGPIPE`, so a write to a closed pipe returns an error instead of killing the process | returns `false` if refused | no |
| `requested()` | has a stop been requested? Clears the flag, so it is `true` once per request | no | no |
| `reloadRequested()` | same for a reload request | no | no |
| `reason(requested_now, reload_now)` | label two already-consumed answers as `.Interrupt`, `.Reload`, or `.None` | no | no |
| `wait(timeoutMs)` | block until a stop request or the timeout; `true` if stopped | no | no |
| `serve(pollMs, tick)` | polling loop described above | no | no |

## Polling by hand

Use `requested` and `reloadRequested` when your loop is not a simple tick:

```ara
const process = @import("runtime.process");
const lifecycle = @import("runtime.lifecycle");

pub fn main(app: *process.App) u8 {
    _ = app;
    if (!lifecycle.install()) return 1;
    while (!lifecycle.requested()) {
        if (lifecycle.reloadRequested()) {
            process.print("reloading config\n");
        }
        process.sleepMillis(100);
    }
    process.print("shutting down\n");
    return 0;
}
```

## Common patterns

- Call `install()` once, early in `main`, and call `ignorePipe()` in any program that writes to sockets or pipes.
- Finish the current unit of work, then check `requested()`. Do not abandon half-written data.
- Register cleanup with `process.registerShutdown` so it runs when `main` returns.

## Pitfalls

- `requested()` consumes the flag. If two parts of the program both ask, only one sees `true`. Ask in one place and pass the answer on.
- These helpers use the ambient clock, so they need a running `App` (a `main(app: *process.App)`).
- Signals are POSIX. On Windows, console Ctrl+C mapping is not implemented: `install()` may return `false` and `reloadRequested()` never fires.

## Full API

[runtime.lifecycle](/docs/api/generated/runtime/lifecycle).

Related: [Process & App](/docs/api/runtime/process) for shutdown hooks, [std.os](/docs/api/std/os) for raw signals.
