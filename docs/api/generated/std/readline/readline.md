---
title: "std.readline.readline"
description: "Generated API reference for std.readline.readline."
sidebar:
  label: "std.readline.readline"
---

# API Reference: `std.readline.readline`

Source: `readline/readline.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Line editing over a byte stream, plus an interactive `readLine` wrapper.

`Editor` is a self-contained state machine: feed it bytes (`feedByte` /
`feed`) and it maintains the edit buffer, the cursor, and an in-memory
history ring (`historySize` entries, oldest replaced first). It never
touches a terminal or a file descriptor, so it is exercised deterministically
by tests and by callers that already own the byte source.

Supported input: printable bytes, UTF-8 continuation bytes (passed through
unvalidated), backspace (`0x08` / `0x7f`), delete (`ESC [ 3 ~`),
left/right/home/end (arrow keys, `ESC O` variants, `ESC [ 1 ~` / `ESC [ 4 ~`),
ctrl-a / ctrl-e (`0x01` / `0x05`), ctrl-u (`0x15`), ctrl-w (`0x17`),
ctrl-k (`0x0b`), ctrl-d (`0x04`, delete under cursor), enter (`CR`, `LF`,
or `CRLF` collapsed to one line), history up/down (`ESC [ A` / `ESC [ B`),
and tab (`0x09`, ignored). One `ESC` followed by an unrecognized byte drops
the `ESC` and processes the byte as ordinary input.

`render` / `renderRedraw` write the prompt + current line into a
caller-owned buffer; nothing is written to the terminal unless
`readLine` runs the interactive loop.

`readLine` switches stdin to raw mode (termios `ICANON`/`ECHO` cleared,
`VMIN=1`, `VTIME=0`, signals still enabled) and restores the original
settings on every exit path. When stdin is not a terminal it falls back to
a plain byte read with no termios call, so pipes, files, and test harnesses
behave identically. The fallback strips a trailing `CR` from CRLF input.

C interop: `termios.h` / `unistd.h` are imported directly and every call
crosses the boundary inside `trust`, lifting `-1`/`errno` through
`std.mem.c`'s `check` / `checkSize` bridge. Public APIs expose no raw C
pointer types; the module adds no C shims.

---

## Structs

### `const Editor = struct`

Line-editing state over a byte stream.


**Fields:**

- `allocator`
- `buffer`
- `cursor_pos`
- `history`
- `history_head`
- `history_count`
- `history_limit`
- `nav`
- `draft`
- `last_line`
- `has_line`
- `state`
- `csi`
- `csi_len`
- `pending_lf`

**Methods:**

- `fn new(...)`

  `history_size` is the number of retained lines; 0 disables history.

- `fn deinit(...)`

  Release the edit buffer, the draft, the last completed line, and every
  history entry. Safe to call more than once.

- `fn line(...)`

  The line being edited (not the last completed line).

- `fn cursor(...)`
- `fn clearLine(...)`

  Drop the current edit buffer and any history navigation.

- `fn completedLine(...)`

  The most recently completed line. Valid until the next completion.

- `fn hasCompletedLine(...)`
- `fn clearCompleted(...)`

  Clear the "a line completed" flag without touching the edit buffer.

- `fn historyCount(...)`
- `fn historyCapacity(...)`
- `fn historySize(...)`

  Alias of `historyCapacity`, matching the `history_size` constructor
  parameter.

- `fn historyAt(...)`

  History entry `index` (0 = oldest retained). Null past the end.

- `fn historyClear(...)`

  Drop every retained history entry.

- `fn feedByte(...)`

  Feed one byte. Returns the completed line when this byte finished one
  (`null` otherwise); the same text is available from `completedLine`
  until the next completion. Empty lines complete too but are not
  appended to history.

- `fn feed(...)`

  Feed a byte slice; returns the last line completed within it (or null
  when the slice completed none). Every completion is also recorded in
  `completedLine` / history.

- `fn render(...)`

  Render `prompt` followed by the current line into `dest` (no escape
  sequences, no newline). Returns bytes written, or null when `dest` is
  too small.

- `fn renderRedraw(...)`

  Render a full terminal redraw: `CR`, prompt, current line, clear to end
  of line, then reposition the cursor. Returns bytes written, or null
  when `dest` is too small.

- `fn feedGround(...)`
- `fn feedEscape(...)`
- `fn feedCsi(...)`
- `fn feedSsi(...)`
- `fn feedTilde(...)`
- `fn insertByte(...)`
- `fn byteBeforeCursor(...)`
- `fn deletePrevious(...)`
- `fn deleteUnderCursor(...)`
- `fn killToStart(...)`
- `fn killToEnd(...)`
- `fn killWord(...)`
- `fn moveLeft(...)`
- `fn moveRight(...)`
- `fn moveHome(...)`
- `fn moveEnd(...)`
- `fn historyUp(...)`

  Save the in-progress line (once) and step one entry back in history.

- `fn historyDown(...)`

  Step one entry forward; stepping past the newest restores the saved
  draft.

- `fn replaceLine(...)`
- `fn completeLine(...)`
- `fn historyPush(...)`

  Append `text` to the ring, replacing the oldest entry when full.


### `const Text = struct`

Bounded text builder used by `renderRedraw`.


**Fields:**

- `dest`
- `length`
- `ok`

**Methods:**

- `fn init(...)`
- `fn write(...)`
- `fn writeByte(...)`
- `fn writeDecimal(...)`

  Decimal digits, most significant first (0 for zero).


## Functions

### `fn isWordSpace(`byte`)`

### `fn readLine(`allocator, prompt, dest, history_size`)`

Read one line from stdin into `dest` and return its length, or null when
end-of-input arrives before any byte.

With a terminal on stdin the terminal is switched to raw mode and `prompt`
is rendered through an `Editor` (`history_size` retained lines); termios is
restored on every return path, including read errors. Without a terminal
the read is a plain byte loop, so redirected input, pipes, and test
harnesses never touch termios.


### `fn readLinePlain(`dest`)`

A line longer than `dest` is truncated at `dest.len`; the remaining bytes
of that line are consumed so the next call starts at the following line.


### `fn readLineInteractive(`allocator, prompt, dest, history_size`)`

### `fn interactiveLoop(`editor, prompt, dest`)`

### `fn writeAll(`fd, data`)`

### `fn mapCError(`err`)`

Lift the shared errno bridge into this module's focused error set.


## Enums

### `const EscapeState = enum`

- `.Ground`
- `.Escape`
- `.Csi`
- `.Ssi`

