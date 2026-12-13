---
title: Debug & diagnostics
description: std.debug — assertions, placeholders for unfinished code, bounded stack capture with symbol names, and read-only ELF/Mach-O/PE object readers.
sidebar:
  label: Debug
  icon: bug
  order: 17
---

`std.debug` helps you find bugs: it checks assumptions while the program runs,
marks code you have not written yet, and records where a function was called from.

## When to reach for it

Use `assert` for something that must be true if your code is correct, and
`todo` or `unimplemented` for a branch you have not written yet. Use
`captureStack` when you want to know who called you.

| You need | Use instead |
| --- | --- |
| To report a problem the caller can fix (bad input, a missing file) | return an error. See [errors and cleanup](/docs/guide/errors-and-cleanup) |
| To print a value while debugging | [`std.console`](/docs/api/std/console) (`dbg`) |
| Leveled messages kept in a log | [`std.log`](/docs/api/std/log) |
| Process-wide panic behavior | [Panic & diagnostics](/docs/api/runtime/panic) |

An assertion is for a *bug in the program*, never for a condition that bad input
can cause.

## Import

```ara
const debug = @import("std.debug");
```

## A first example

```ara
const debug = @import("std.debug");

fn average(sum: u32, count: u32) u32 {
    debug.assert(count != 0, "count must not be zero");
    return sum / count;
}

fn main() u8 {
    if (average(10, 2) != 5) return 1;
    return 0;
}
```

In a build with assertions on (Debug and ReleaseSafe), `average(10, 0)` stops the
program with the message `count must not be zero`. In a build with assertions off,
the check is compiled out and the division runs.

## Key types and functions

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `assert(cond, message)` | Aborts when `cond` is false and assertions are enabled; compiled out otherwise | aborts | no |
| `assertAt(cond, file_line_message)` | Same, with a `file:line` text you supply | aborts | no |
| `assertTrue(cond)` | `assert` with the fixed text `assertion failed` | aborts | no |
| `todo(message)`, `todoAt(file_line_message)` | Always abort: marks unfinished code | always aborts | no |
| `unreachable(message)`, `unimplemented()` | Always abort | always aborts | no |
| `allocSite()` | The caller's return address, used by checking allocators to name where memory came from | no | no |
| `captureStack()` | Up to `MAX_STACK_FRAMES` (16) return addresses, as a `StackCapture` | no (empty when unsupported) | no; value type |
| `formatStack(capture, out)` | Space-separated `0x...` addresses; stops at a whole-frame boundary | no | writes into `out`, returns the used slice |
| `resolveFrame(address)` | `?ResolvedFrame` with `{ name, offset }` | `null` when unresolved | borrowed name |
| `formatFrame(address, out)` | `name+0xoffset`, or a full-width hex address; returns the length (`0` if no whole token fits) | no | writes into `out` |
| `formatStackSymbolized(capture, out)` | One symbolized entry per frame, with the same hex fallback | no | writes into `out` |
| `std.debug.elf` | `parse`, `sectionAt`, `sectionName`, `programAt`, `symbolAt` over an ELF buffer | `ObjError` | no; views into your buffer |
| `std.debug.macho` | `parse`, `commands`, `segmentAt`, `sectionAt`, `symtab`, `symbolAt`, fat `fatArch` | `ObjError` | no; views into your buffer |
| `std.debug.pe` | `parse`, `sectionAt`, `sectionData`, `symbolAt` over a PE/COFF buffer | `ObjError` | no; views into your buffer |

Whether `assert` fires depends on `builtin.assertions`: on in Debug and
ReleaseSafe, off in the modes that drop safety checks.

## Common patterns

### Show who called me

```ara
const debug = @import("std.debug");

fn whereAmI() void {
    const capture = debug.captureStack();
    var buffer: [256]u8 = [0];
    const text = debug.formatStackSymbolized(capture, buffer[0..]);
    if (text.len == 0 and capture.len != 0) {
        // No complete frame fit the buffer.
        return;
    }
}

fn main() u8 {
    whereAmI();
    return 0;
}
```

The walk follows frame pointers and is bounded and validated. Builds that drop
frame pointers, 32-bit targets, and WebAssembly can return an empty capture. That
is a supported fallback: do not assume every build has symbols.

### Mark code you have not written

```ara
const debug = @import("std.debug");

fn parse(kind: u8) u8 {
    if (kind == 0) return 10;
    debug.todo("parse: kinds other than 0");
    return 0;
}

fn main() u8 {
    return parse(0) - 10;
}
```

`todo` always aborts, in every build mode, so unfinished code cannot slip into a
release quietly.

### Introspect object files

`std.debug.elf`, `std.debug.macho`, and `std.debug.pe` are read-only parsers
for the three executable/object formats. Each `parse` validates the header and
decodes it once; section, segment, program-header, and symbol accessors then
decode on demand, bounds-checked, returning `null` instead of reading past
your buffer. Names and section bytes are views into the buffer you passed in,
so keep it alive while you use them. Extended ELF section numbering is not
resolved, and PE `symbolCount` counts raw COFF records including auxiliaries.

## Pitfalls

- **An assert may not run.** It is compiled out in assertion-disabled modes. Never
  put work with a side effect inside it: `debug.assert(list.pop() != null, ...)`
  would skip the `pop` in a fast build.
- **Do not assert on input.** Anything a user, a file, or a network peer can get
  wrong needs a real error return, because an assertion either aborts or vanishes.
- **`captureStack` can be empty.** Check `capture.len` and keep the buffer large
  enough: `formatFrame` returns `0` and `formatStackSymbolized` returns a shorter
  slice if a whole frame does not fit.
- **Addresses are not stable.** A return address changes between builds and, with
  address randomization, between runs. Use symbolized names for reports.
- **`unreachable` is a function that aborts here.** It documents a branch that
  should never run and stops if it does. It is not an optimizer hint.
- **Explicit locations.** `assertAt` and `todoAt` take the `file:line` text as part
  of the message. They do not fill it in for you.

## Status

<Status id="std.core" />

## Full API

[std.debug](/docs/api/generated/std/debug) and
[std.debug_dwarf](/docs/api/generated/std/debug_dwarf),
[std.debug.elf](/docs/api/generated/std/debug/elf),
[std.debug.macho](/docs/api/generated/std/debug/macho), and
[std.debug.pe](/docs/api/generated/std/debug/pe) list every declaration.
