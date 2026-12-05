---
title: Panic & diagnostics
description: What happens when a program must stop at once, how to report it with a message and backtrace, and how to hook into it.
sidebar:
  label: Panic & diagnostics
  icon: alert-triangle
  order: 8
---

`runtime.panic` is the program's last-resort exit: it prints what went wrong and where, adds a stack trace, and aborts.

<Status id="runtime.hosted" />

Reach for it for situations that should never happen (a broken invariant, a corrupted state) where continuing would do more harm than stopping. For failures a caller can handle, return an error instead.

```ara
const panic = @import("runtime.panic");
```

## Words you need

- A *panic* stops the program immediately and does not return. Destructors and shutdown hooks do not run.
- *Abort* ends the process with the `SIGABRT` signal. A shell reports it as exit status `134` (128 plus signal 6).
- A *backtrace* lists the chain of function calls that led to the panic, innermost first.

## A first example

```ara
const panic = @import("runtime.panic");

pub fn main() u8 {
    panic.panic("something went wrong");
}
```

Writes `something went wrong` and a best-effort backtrace to stderr, then aborts: exit status `134`. The `u8` return type only matches the entry shape; the call never returns.

The module reads no capability. It writes straight to stderr, so it works before `App.startup`, in code with no `App`, and from the compiler's own trap code.

## Key types and functions

| Name | What it does | Can fail | Allocates |
| --- | --- | --- | --- |
| `panic(message)` / `raise(message)` | report and abort | never returns | no |
| `raiseAt(file, line, message)` | same, with a source location | never returns | no |
| `abort()` | abort with no message and no hook | never returns | no |
| `PanicInfo` | `message`, `file`, `line` | n/a | borrowed text |
| `setHook(hook)` | install a `fn(*const PanicInfo) void`, or `null` to restore the default | no | no |
| `installBacktraceHook()` | re-pin the built-in backtrace behavior | no | no |
| `formatInfo(dest, info)` | write `file:line: message` into `dest`; returns the length | `null` if `dest` is too small | no |
| `backtrace()` | print a best-effort native backtrace | no | no |
| `panicC(message)` | the C-string entry used by compiler traps | never returns | no |

## Formatting without aborting

`formatInfo` writes `file:line: message`, or only `message` when no location is known. It is pure and allocation-free, so it is safe to call inside a hook.

```ara
const process = @import("runtime.process");
const panic_mod = @import("runtime.panic");

pub fn main(app: *process.App) u8 {
    _ = app;
    const info = panic_mod.PanicInfo { .message = "boom", .file = "x.ara", .line = 7 };
    var buffer: [64]u8 = [0];
    const n = panic_mod.formatInfo(buffer[..], &info) orelse return 1;
    process.print(buffer[0..n]);
    process.print("\n");
    return 0;
}
```

Prints `x.ara:7: boom` and exits `0`. Nothing aborts.

## Hooks

With no hook set, a hosted panic already prints a backtrace, so most programs need nothing. A hook *replaces* the default backtrace but never the message: the report prints `file:line: message` exactly once either way. The hook runs on the panicking thread while the process is already going down, so keep it tiny and never panic inside it.

```ara
const panic = @import("runtime.panic");

fn onPanic(info: *const panic.PanicInfo) void {
    _ = info;
    // flush a log, drop a lock file, ...
}

pub fn main() u8 {
    panic.setHook(&onPanic);
    panic.raiseAt("hook.ara", 7, "boom");
}
```

Runs `onPanic`, prints `hook.ara:7: boom`, and aborts (status `134`). `setHook(null)` restores the default.

To turn the backtrace off without a hook, set the environment variable `ARABA_PANIC_BACKTRACE=0` (any value starting with `0`). Freestanding builds compile it out.

## What triggers a panic you did not write

A failed bounds check, checked integer overflow, or division by zero ends in a trap. If the program imports `runtime.panic`, directly or through another module, the trap reports a message such as `panic: index out of bounds: index 5, len 3` and a backtrace, then aborts. A hosted program that never imports it still flushes buffered output and prints the same message to stderr before trapping (`SIGILL`, or `abort` under `--panic=abort`). Freestanding builds, and for now Windows and wasm targets, keep the message-less trap.

## Secrets

`runtime.panic` prints bytes as given. If a message might carry a secret, route it through `std.text.secret.raiseValue` (or `raiseSecret`) so stderr shows `[redacted]`. Do not write `panic(token.raw())`.

## Common patterns

- Panic for broken invariants, return errors for expected failures.
- Install a hook to flush logs or write a crash note.
- Use `raiseAt` in generated or checked code that knows its source location.

## Pitfalls

- A panic runs no `drop fn` and no shutdown hooks. Anything that must be saved goes in the hook.
- A hook that panics is guarded against recursion but cannot recover; keep hooks minimal.
- The backtrace is best effort. Frames can be missing on some targets.
- Scripts that test for a panic see exit status `134`, not `1`.

## Full API

[runtime.panic](/docs/api/generated/runtime/panic).

Related: [Process & App](/docs/api/runtime/process) for normal exit codes, [Errors and cleanup](/docs/guide/errors-and-cleanup).
