---
title: "runtime.panic"
description: "Generated API reference for runtime.panic."
sidebar:
  label: "runtime.panic"
---

# API Reference: `runtime.panic`

Source: `panic.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Runtime panic reporting and abort.

Panics are structured (`PanicInfo`), optionally observed by a process-wide
hook, written to stderr as `file:line: message`, and then abort the process.
The hook runs once per panic and must not panic itself. `backtrace` is a
best-effort native unwind (hosted POSIX targets; no-op where unsupported)
and is emitted **by default** for hosted builds, so a normal panic prints
`file:line: message` exactly once followed by the best available stack
trace without the program importing or installing anything.

stderr writes use `stdio.h` on POSIX (and `_write(2)` via `io.h` on
Windows); backtraces and DWARF symbolization call `execinfo.h` / `_Unwind`
and `std.debug_dwarf` directly with zero C shims.

## Relation to the ambient context

This module reads no capabilities at all: it calls C `fwrite`/`abort`
directly. That makes it callable before `App.startup`, without an `App`, and
from code that has no useful `context` (including the compiler's own trap
paths). The only piece of shared state is the optional process-wide hook.

## Default trace, hooks, and disabling

With no hook installed, `report` calls `backtrace` before writing the
message. Installing a hook (via `setHook` or `installBacktraceHook`)
*replaces* that default: the hook owns whatever the process emits, while
`report` still owns the `file:line: message` line, which is written once.
`setHook(null)` therefore restores the default trace rather than removing
it. To disable the trace without a hook, set `ARABA_PANIC_BACKTRACE=0`; a
freestanding build (`builtin.is_freestanding`) suppresses it at compile
time and keeps the minimal message+abort contract.

## Compiler traps

Importing `runtime.panic` (directly or transitively) also changes what a
failed bounds check, overflowing checked arithmetic, or division/modulo by
zero does: `compiler/backend_llvm/abi.zig`'s `findPanicSymbol` locates
`panicC` by name and calls it with the formatted message (for example
`panic: index out of bounds: index 5, len 3`), which adds a backtrace and
aborts. On a hosted target, a program that never imports this module still
flushes stdio and writes the same message to stderr before the trap; only
a freestanding (or, today, Windows or wasm) build keeps the message-less
trap.

## Complete example

```ara
const panic = @import("runtime.panic");

fn main() u8 {
panic.panic("something went wrong");
}
```

Writes `something went wrong\n` followed by a best-effort stack trace to
stderr and then aborts: the process dies from `SIGABRT` (a shell reports
exit status `134`). The `return` type is `u8` only so the signature matches
the hosted entry contract; the call never returns.

## Secret redaction

This module stays byte-oriented so freestanding and trap paths stay lean.
Typed panic messages that may carry a `Secret` or `@(secret)` value must
route through `std.text.secret.raiseValue` / `raiseSecret`, which render via
the reflection default renderer and only then call `raise` — so a secret
never appears in panic stderr. Prefer those over `panic(token.raw())`.

---

## Structs

### `const PanicInfo = struct`

Structured panic description.

`message` is the borrowed human-readable reason and is always present.
`file` is the borrowed source path and `line` the 1-based source line; both
are empty/`0` when the location is unknown (plain `raise`). The borrows are
only valid for the duration of the panic report; a hook must not retain
them.


**Fields:**

- `message`
- `file`
- `line`

## Functions

### `fn claimAnyopaque(`pointer`)`

Claim manufactured/FFI `*anyopaque` as checked.


### `fn claimPanicHook(`pointer`)`

### `fn setHook(`hook`)`

Register or clear the process-wide panic hook.

`hook` is a borrowed `?*const fn(*const PanicInfo) void`: pass a function
pointer to install it, or `null` to restore the default behavior. A custom
hook *replaces* the default best-effort backtrace: while it is installed
`report` calls the hook instead of `backtrace`. The hook is invoked once per
panic, before the message is written and before `abort`, while the process
is still alive. It runs on the panicking thread with the process already
unwinding, so it must be minimal and must not itself panic; the module
guards against recursion with an internal flag. No return value, no
allocation.


### `fn invokeHook(`info`)`

### `fn formatInfo(`dest, info`)`

Format `"file:line: message"` (omitting an unknown location) into `dest`.

`dest` is a mutable borrowed `[]u8` written in place; `info` is a borrowed
`*const PanicInfo` (see `PanicInfo` for the fields). Returns `Some(length)`
with `dest[0..length]` formatted, or `null` when `dest` is too small. When
`info.file` is empty the output is just `info.message`; otherwise it is
`file:line: message`. Pure and allocation-free, which is why it is safe to
call from a hook and is directly fixture-tested.


### `fn writeStderr(`message`)`

### `fn report(`info`)`

### `fn raise(`message`)`

Report `message` and abort.

`message` is a borrowed `[]const u8` written to stderr, followed by a
newline; the installed hook (if any) runs first, otherwise the default
best-effort backtrace is emitted first. Never returns — the process dies
from `SIGABRT`. The location fields are left empty because only the caller
knows them; use `raiseAt` when source coordinates are available.


### `fn raiseAt(`file, line, message`)`

Report `file:line: message` and abort.

`file` and `message` are borrowed `[]const u8`s; `line` is a borrowed `u32`
(1-based). The formatted `file:line: message` is written to stderr after the
installed hook (or the default backtrace) runs, and the process aborts
(`SIGABRT`). Use for call sites that can supply source coordinates; the
bootstrap compiler has no `@file`/`@line` builtin, so most callers thread
the values manually. Never returns.


### `fn abort(``)`

Abort without a message or hook.

Takes no parameters and never returns; calls C `abort` directly and skips
the hook, the formatting, and the stderr write. Used by generated trap
paths and by hooks that need to terminate. Prefer `raise` when a message
would help.


### `fn backtraceDisabled(``)`

### `fn appendBacktraceBytes(`buf, pos, text`)`

### `fn appendBacktraceHex16(`buf, pos, addr`)`

### `fn appendBacktraceUsize(`buf, pos, value`)`

### `fn startsWithAt(`text, start, prefix`)`

### `fn demangleName(`name`)`

### `fn writeDemangledNativeSymbol(`sym_line`)`

### `fn formatDwarfLocationLine(`buf, dir, file, line`)`

### `fn formatDwarfBacktraceLine(`buf, index, addr, name, offset`)`

### `fn formatHexBacktraceLine(`buf, index, addr`)`

### `fn backtrace(``)`

Print a best-effort native backtrace to stderr.

Takes no parameters and returns nothing. Captures up to 64 frames directly
via `execinfo.h` (glibc/macOS) or `_Unwind_Backtrace` and symbolizes them
with `std.debug_dwarf` when embedded/adjacent DWARF is present; on targets
without an unwinder it is a no-op.

Suppressed in two ways: a freestanding build (`builtin.is_freestanding`)
compiles the call out and keeps the minimal message+abort contract, and a
hosted process with `ARABA_PANIC_BACKTRACE=0` (any value whose first
character is `0`) skips capture/printing. Both the collector and
`std.debug.resolveFrame` share the reentrancy guard in `std.debug_dwarf`.


### `fn defaultBacktraceHook(`info`)`

### `fn installBacktraceHook(``)`

Install the built-in hook: a best-effort native backtrace.

Takes no parameters and returns nothing. A best-effort backtrace is
already emitted by default for hosted builds, so this hook is only needed
to re-pin that behavior after a custom hook was installed. The installed
hook prints a backtrace; `report` still writes the `file:line: message` line
exactly once after the hook returns, so installing this hook does not
duplicate the message. It replaces any previously installed hook;
`setHook(null)` restores the same default trace.


### `fn panic(`message`)`

Plain panic entry point used by runtime helpers and user code.

`message` is a borrowed `[]const u8`. Identical to `raise(message)`; provided
as the conventional name. Never returns.


### `fn panicC(`message`)`

Like `panic`, but accepts a NUL-terminated C string.

`message` is a borrowed `[*c]c_char`; its length is found by scanning to the
NUL, and the borrow must remain valid for the call only. This exists because
the compiler's own bounds-check / overflow / division-by-zero traps call it
by its mangled symbol directly from hand-written LLVM IR, which can pass
only a plain pointer rather than `[]const u8`'s `{ptr, len}` pair. Never
returns.


