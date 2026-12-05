---
title: "std.io.printf"
description: "Generated API reference for std.io.printf."
sidebar:
  label: "std.io.printf"
---

# API Reference: `std.io.printf`

Source: `io/printf.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Comptime format-string printing to the console.

This is the `print("{}", (value,))` surface OLA-1720 asks for. It is a thin
wrapper over `std.text.template` — the single template engine. It adds no
template parser, no slot counter, and no pre-stringified argument list: the
compiler parses the template once, checks it against the argument type, and
lowers it to a `@formatPlan` bytecode blob, and each value renders through
`std.text.render`'s type dispatch. A `{}`-slot/argument-arity mismatch, an
out-of-range `{N}`, a named placeholder on a tuple, a spec/type mismatch, or
an unused argument is a **compile** error (`A3043`) with a span on the
placeholder.

```ara
const printf = @import("std.io.printf");

fn main() u8 {
const ip: u32 = 12345;
const up: bool = true;
printf.print("ip = {} up={}\n", (ip, up));
return 0;
}
```

## Argument spelling

The arguments are a positional **tuple**: `(a, b, c)`, or `(a,)` for exactly
one argument, or `()` for a placeholder-free template. `.{...}` is a struct
literal and stays one — the anonymous-struct `.{ .name = value }` record is
the *named* form, and `std.text.template`'s `format` takes either. `{{` and
`}}` are literal braces, and a rendered argument is never rescanned for
placeholders, so a value containing `{}` is emitted verbatim.

## Buffer policy

Two shapes, deliberately:

- The console entry points (`print` / `eprint` / `printTo` / `eprintTo`)
render into a `message_len`-byte stack buffer and then make one
`Console.print` / `Console.eprint` call, so a destination is reached
through the console's own contract. A message that does not fit is **not**
silently truncated: the console receives `overflow_notice`, which says so.
- `printToWriter` streams through an `io.Writer`, so a message of any size
costs no buffer and is never truncated.

The caller-chosen `[]u8` form is `format`, which returns `null` on overflow —
a loud failure the caller must handle.

## Effect row

The console entry points reach the OS write, so their inferred row contains
`io`, and RFC 0019 enforces the consequence: a `@effects(pure)` or
`@effects(no_io)` function **cannot** print — the compiler rejects the call
with `A4010`. That is the guarantee `tests/compile_fail/printf_effects_pure.ara`
pins.

The row is wider than `{io}` — it also carries `alloc` and `free` — because
the engine dispatches through `text.fmt.Sink` and `io.Writer`, two `dyn`
interfaces whose `write` declares no effect row, so a dispatch through them
carries the conservative full row. **No `@effects(...)` ceiling is declared
here on purpose.** A ceiling has to cover the callee's whole inferred row,
and the only set that covers the conservative row is the full set, which is
the same as declaring nothing while looking like a contract. Declaring
`@effects(io)` — as `io.Console.print` itself does, because `OsConsole` calls
straight into the runtime — would be a promise this module cannot keep, and
the compiler rejects it (A4010) rather than letting it through.

Giving `io.Writer` and `text.fmt.Sink` declared rows is the follow-on that
would let these entry points carry a tight ceiling; until then, `Console`'s
own methods remain the documented way to get a narrow, checkable `io` row,
and this module inherits the engine's width honestly.

---

## Functions

### `fn format(`dest, args`)`

Explicit `[]u8` destination form of the positional comptime formatter.
Returns the number of bytes written, or `null` when `dest` cannot hold the
whole message — a loud overflow the caller must handle, never a truncated
prefix.


### `fn formatWriter(`writer, args`)`

Stream `tpl` through any `io.Writer`; returns the bytes written. No fixed
output buffer, so no truncation.


### `fn printToWriter(`writer, args`)`

Stream `tpl` to `writer` without a fixed output buffer.


### `fn printTo(`console, args`)`

Write `tpl` to `console`'s standard output. Best-effort like `Console.print`
itself (RFC 0019 / OLA-1446: console writes are non-fallible), and streamed,
so a message larger than any buffer still arrives whole.
Write `tpl` to `console`'s standard output.

Console writes are non-fallible and best-effort (RFC 0019 / OLA-1446), so
this cannot report a failure; what it *can* do is report an overflow, and it
does so loudly: a message that does not fit `message_len` is replaced by
`overflow_notice` rather than shipped as a silently shortened line. Use
`printToWriter` when the message may exceed the buffer and the destination is
a `Writer` rather than a `Console`.


### `fn eprintTo(`console, args`)`

Write `tpl` to `console`'s standard error. Same contract as `printTo`.


### `fn print(`args`)`

`print("{}", (value,))` to the default `OsConsole` standard output.


### `fn eprint(`args`)`

`eprint("{}", (value,))` to the default `OsConsole` standard error.


