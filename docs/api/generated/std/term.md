---
title: "std.term"
description: "Generated API reference for std.term."
sidebar:
  label: "std.term"
---

# API Reference: `std.term`

Source: `term.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Terminal styling and progress reporting.

`Style` builds one ANSI SGR sequence from declarative fields (named,
indexed, or RGB colors plus bold/dim/underline-style attributes) and
paints text with it (`escape` for the sequence alone, `paint` for
styled text). `Progress` renders a determinate bar or an indeterminate
spinner to a writer: on a TTY it redraws in place, off a TTY every
`tick` is silent and `finish` emits a single plain summary line, so
redirected output stays log-friendly. Nothing here allocates; every
formatter writes into caller buffers.

---

## Structs

### `const Color = struct`

A terminal color: one of the eight named colors (optionally bright),
a 256-color index, an RGB triple, or the terminal default.


**Fields:**

- `kind`
- `code`
- `bright`
- `index`
- `r`
- `g`
- `b`

**Methods:**

- `fn indexed(...)`

  256-color palette entry.

- `fn rgb(...)`

  24-bit RGB color.

- `fn brightOf(...)`

  Bright variant of a named color.


### `const Style = struct`

A declarative ANSI style. Build by setting fields (or the `with*`
copy helpers), then `escape`/`paint` into a caller buffer.


**Fields:**

- `fg`
- `bg`
- `bold`
- `dim`
- `italic`
- `underline`
- `blink`
- `inverse`
- `hidden`
- `strikethrough`

**Methods:**

- `fn withFg(...)`

  Copy with a new foreground color.

- `fn withBg(...)`

  Copy with a new background color.

- `fn bold(...)`

  Copy with bold enabled.

- `fn attrEnabled(...)`
- `fn escape(...)`

  Write the full escape sequence (`ESC[<params>m`) into `dest`.
  A style with nothing set emits the reset sequence `ESC[0m`.
  Returns bytes written, or `null` when `dest` is too small.

- `fn paint(...)`

  Write `escape + text + ESC[0m` into `dest`. Returns bytes written,
  or `null` when `dest` is too small.


### `const Progress = struct`

Terminal progress reporting (Zig `std.Progress` shape, simplified).

Determinate (`total > 0`): a `[bar] pct% done/total` line redrawn in
place on every `tick` (TTY only). Indeterminate (`total == 0`): a
spinner frame rotating every 100ms plus the tick count. Off a TTY,
`tick` writes nothing and `finish` emits one plain summary line —
the non-TTY fallback keeps redirected logs clean.


**Fields:**

- `writer`
- `clock`
- `total`
- `done`
- `is_tty`
- `started_ns`
- `finished`

**Methods:**

- `fn init(...)`

  Progress writing to `writer`, detecting TTY-ness from stdout
  (`tty.stdoutIsTty()`); use `initWithTty` when the writer targets a
  different descriptor.

- `fn initWithTty(...)`

  Progress with an explicit TTY flag (the writer need not be stdout).

- `fn elapsedNanos(...)`
- `fn spinnerFrame(...)`
- `fn formatLine(...)`

  Format the current progress line (no newline) into `dest`.
  Returns bytes written, or `null` when `dest` is too small.

- `fn render(...)`
- `fn tick(...)`

  Advance by `n` and redraw (TTY only; silent otherwise).

- `fn set(...)`

  Set the absolute count and redraw (TTY only; silent otherwise).

- `fn finish(...)`

  Finish: on a TTY redraws the final line and moves to a new line;
  off a TTY writes one plain `done/total` summary line. Idempotent.


## Functions

### `fn putByte(`dest, pos, byte`)`

### `fn putText(`dest, pos, text`)`

### `fn putU32(`dest, pos, value`)`

### `fn writeColorParams(`dest, pos_in, color, background`)`

### `fn styleAttrCode(`index`)`

### `fn stripAnsi(`dest, src`)`

Copy `src` into `dest` with ANSI escape sequences removed (`ESC[...m`
and other CSI sequences are dropped; a trailing incomplete sequence
is dropped too). Returns bytes written (truncated at `dest.len`).


## Enums

### `const ColorKind = enum`

- `.named`
- `.indexed`
- `.rgb`
- `.default`

