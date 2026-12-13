---
title: Terminal
description: std.term — declarative ANSI styling and terminal progress reporting with a non-TTY fallback.
sidebar:
  label: Terminal
  icon: terminal
  order: 21
---

`std.term` styles terminal output and reports progress without allocating:
build one SGR escape sequence from a `Style`, paint text with it, and drive a
`Progress` bar (or spinner) that redraws in place on a TTY and stays silent
off one.

## Import

```ara
const term = @import("std.term");
```

## A first example

This program paints a bold red greeting, reports a four-step job, and exits
with `0`. Run it in a pipe and the progress updates disappear, leaving only
the final `4/4` summary line.

```ara
const term = @import("std.term");
const io = @import("std.io");
const clock = @import("std.time.clock");

fn main() u8 {
    var console = io.OsConsole {};
    const console_iface: *const dyn io.Console = &console;
    var console_writer = io.consoleOutWriter(console_iface);
    const writer: *dyn io.Writer = &console_writer;

    var buf: [128]u8 = [0];
    const style = term.Style { .fg = term.Color.red, .bold = true };
    const n = style.paint(buf[0..], "hello") orelse return 1;
    writer.writeAll(buf[0..n]) catch return 2;

    var wall = clock.SystemClock {};
    const clock_iface: *const dyn clock.Clock = &wall;
    var progress = term.Progress.init(writer, clock_iface, 4);
    progress.tick(2);
    progress.tick(2);
    progress.finish();
    return 0;
}
```

## Key types and functions

| Family | Functions | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| Colors | `Color.red` … `Color.white`, `Color.brightOf()`, `Color.indexed(n)`, `Color.rgb(r, g, b)`, `Color.default` | no | no |
| Styling | `Style { .fg, .bg, .bold, .dim, .italic, .underline, .blink, .inverse, .hidden, .strikethrough }`, `withFg`, `withBg`, `bold()` | no | no |
| Sequences | `style.escape(dest)`, `style.paint(dest, text)`, `term.RESET`, `term.stripAnsi(dest, src)` | `null` if `dest` is small | no; you supply `dest` |
| Progress | `Progress.init(writer, clock, total)`, `initWithTty(...)`, `tick(n)`, `set(done)`, `finish()`, `formatLine(dest)` | no | no |

## Behavior notes

- `escape` joins set attributes and colors with `;` in one sequence
  (`ESC[1;31m`); a `Style` with nothing set emits the reset sequence.
- `Progress` with `total == 0` is indeterminate: it shows a spinner frame
  (rotating every 100 ms of monotonic time) plus the tick count.
- TTY detection uses `std.os.tty` (`stdoutIsTty` for `init`). On a TTY,
  redraws use carriage return plus clear-to-end-of-line; off a TTY,
  `tick` writes nothing and `finish` writes one plain `done/total` line.
  Use `initWithTty` when the writer targets a descriptor other than stdout.
- Colors are emitted regardless of `NO_COLOR` when a `Style` is used
  explicitly; gate painting yourself with `tty.colorEnabled()` when that
  convention matters.

## Status

<Status id="std.core" />

## Full API

[std.term](/docs/api/generated/std/term) lists every leaf.
