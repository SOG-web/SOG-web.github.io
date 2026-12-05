---
title: "std.os.tty"
description: "Generated API reference for std.os.tty."
sidebar:
  label: "std.os.tty"
---

# API Reference: `std.os.tty`

Source: `os/tty.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Terminal / TTY helpers and ANSI escape styling for hosted programs.

---

## Structs

### `const Size = struct`

**Fields:**

- `rows`
- `cols`

### `const OsTerminal = struct`

### `const Key = struct`

**Fields:**

- `kind`
- `byte`
- `consumed`

### `const RawMode = struct`

Terminal raw mode over a file descriptor. `enter` saves the current
attributes (`cfmakeraw` + 1-byte reads); `leave` restores them and is
idempotent, so the implicit `drop` is safe.


**Fields:**

- `fd`
- `original`
- `active`

**Methods:**

- `fn enter(...)`

  Returns null when `fd` is not a terminal or termios fails.

- `fn leave(...)`

## Traits & Interfaces

### `const Terminal = interface`

## Functions

### `fn isatty(`fd`)`

True when file descriptor `fd` refers to a terminal.


### `fn stdinIsTty(``)`

### `fn stdoutIsTty(``)`

### `fn stderrIsTty(``)`

### `fn colorEnabled(``)`

True when ANSI color should be used for stdout: tty and `NO_COLOR` unset.


### `fn fdSize(`fd`)`

Query terminal size for a given file descriptor; `null` if not a tty or ioctl fails.


### `fn windowSizeRequest(``)`

The `TIOCGWINSZ` request number for the build target. Selected at compile
time so `fdSize` does not probe both platform values at runtime.


### `fn size(``)`

Terminal size for stdout when available; `null` if not a tty or ioctl fails.


### `fn paint(`dest, code, text`)`

Format `text` with ANSI escape sequence `code` into `dest`.
If `colorEnabled()` is false, copies raw `text` without escape sequences.
Returns number of bytes written, or `null` if `dest` is too small.


### `fn format(`dest, code, text`)`

Convenience formatting function returning the written slice.


### `fn decodeKey(`input`)`

Decode one key from the front of `input`. Returns null when more bytes are
needed to complete an escape sequence. Unknown escape sequences decode as
`.Escape` consuming one byte so callers always make progress.


### `fn contains(`text, needle`)`

### `fn colorDepthFor(`no_color, is_tty, term, colorterm`)`

Pure capability decision: `NO_COLOR` wins, non-TTY yields None, then
`COLORTERM`/`TERM` decide between true color, 256, and basic.


### `fn colorDepth(``)`

Best-effort ambient color depth from the environment and stdout TTY-ness.


## Enums

### `const KeyKind = enum`

- `.Char`
- `.Enter`
- `.Tab`
- `.Backspace`
- `.Escape`
- `.Ctrl`
- `.Up`
- `.Down`
- `.Left`
- `.Right`
- `.Home`
- `.End`
- `.PageUp`
- `.PageDown`
- `.Insert`
- `.Delete`

### `const ColorDepth = enum`

- `.None`
- `.Basic`
- `.Ansi256`
- `.TrueColor`

