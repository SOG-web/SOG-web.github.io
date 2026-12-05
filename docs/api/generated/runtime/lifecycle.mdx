---
title: "runtime.lifecycle"
description: "Generated API reference for runtime.lifecycle."
sidebar:
  label: "runtime.lifecycle"
---

# API Reference: `runtime.lifecycle`

Source: `lifecycle.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Service lifecycle helpers: install flag-only signal handlers and poll for
shutdown/reload requests from a main loop.

Handlers only set atomic flags (see `std.os.signal`); the helpers here are
ordinary code and may allocate/lock, so call them from the main loop rather
than from a handler. Every function reads the ambient clock through
`process` for bounded waits, so this module needs a running `App`/`context`.
It is hosted-runtime only: freestanding programs have no signal layer.

The intended shape is: call `install` once, then either drive
`serve(pollMs, tick)` or poll `requested`/`reloadRequested` yourself between
work slices. `wait` is the bounded blocking form.

## Complete example

```ara
const process = @import("runtime.process");
const lifecycle = @import("runtime.lifecycle");
const signal = @import("std.os.signal");

var ticks: usize = 0;

fn tick() bool {
ticks = ticks + 1;
return ticks < 3;
}

fn main(app: *process.App) u8 {
_ = app;
if (!lifecycle.install()) return 1;
if (!lifecycle.ignorePipe()) return 2;
// Three ticks with no signal; serve returns false when tick stops.
if (lifecycle.serve(0, &tick)) return 3;
if (ticks != 3) return 4;
// A real service receives SIGINT from the OS; raising makes it hermetic.
if (!signal.raise(2)) return 5;
if (!lifecycle.wait(10)) return 6;
if (lifecycle.requested()) return 7;
if (!signal.raise(1)) return 8;
if (!lifecycle.reloadRequested()) return 9;
if (lifecycle.reason(false, false) != .None) return 10;
return 0;
}
```

Exits with status `0` and prints nothing: `serve` runs `tick` three times,
then a self-sent SIGINT is observed by `wait`, a self-sent SIGHUP is
observed by `reloadRequested`, and both flags are consumed once.

---

## Structs

### `const Event = struct`

Typed shutdown/reload record for structured sinks.


**Fields:**

- `reason`

## Functions

### `fn install(``)`

Install flag-only handlers for SIGINT/SIGTERM (interrupt) and SIGHUP
(reload).

Takes no parameters. Returns `true` when both registrations succeed and
`false` when the platform rejects one (for example Windows, where the
console mapping is not implemented). The handlers only set atomic flags;
poll them with `requested`/`reloadRequested`. Call once, early in `main`;
installing twice is harmless but redundant.


### `fn ignorePipe(``)`

Ignore SIGPIPE so writes to closed pipes surface errors instead of killing
the process.

Takes no parameters. Returns `true` when the disposition is installed and
`false` when the platform rejects it. Recommended for any service that
writes to sockets or pipes and prefers an `EPIPE` error over `SIGPIPE`
termination. Call once during startup.


### `fn requested(``)`

Take one pending interrupt (SIGINT/SIGTERM) request, if any.

Non-blocking, no parameters. Returns `true` at most once per delivery since
the previous call: the flag is cleared by this read, so a service can detect
"a stop was requested" exactly once. Combine with `reloadRequested` in a
main loop, or use `serve`/`wait`.


### `fn reloadRequested(``)`

Take one pending reload (SIGHUP) request, if any.

Non-blocking, no parameters. Returns `true` at most once per delivery since
the previous call; the flag is cleared by this read. On Windows SIGHUP does
not exist, so this never returns `true`.


### `fn reason(`requested_now, reload_now`)`

Classify two already-consumed signal tests as a single `Reason`.

`requested_now` and `reload_now` are borrowed booleans, normally the
results of `requested()` and `reloadRequested()`. Returns `Interrupt` when
`requested_now` is true, else `Reload` when `reload_now` is true, else
`None`. This is a pure snapshot helper for logging; it does not read or
clear any signal state itself, so it cannot double-consume a flag.


### `fn reasonName(`r`)`

Case name of `r` for structured logs (`None`/`Interrupt`/`Reload`).


### `fn wait(`timeoutMs`)`

Block until a SIGINT/SIGTERM request arrives or `timeoutMs` elapses.

`timeoutMs` is a borrowed upper bound on how long to wait; it is multiplied
into nanoseconds, so keep it well below the `i64` ceiling (roughly 106 days).
Returns `true` when a stop request was observed and consumed (including one
already pending on entry), or `false` on timeout. Sleeps in 10 ms slices via
the ambient clock, so callers wake promptly once the flag is set. Blocks the
calling thread; safe to call from the main loop, not from a signal handler.


### `fn serve(`pollMs, tick`)`

Run a polling service loop.

`pollMs` is the borrowed sleep between ticks (0 polls as fast as possible;
it is multiplied into nanoseconds, so keep it below the `i64` ceiling).
`tick` is a borrowed `*const fn() bool`; return `true` to keep serving and
`false` to stop. Loops until either a SIGINT/SIGTERM request arrives or
`tick` returns `false`. Returns `true` when a signal requested shutdown and
`false` when `tick` stopped the loop. Blocks the calling thread and sleeps
via the ambient clock; every iteration first consumes a pending interrupt.


## Enums

### `const Reason = enum`

- `.None`
- `.Interrupt`
- `.Reload`

