---
title: "std.debug"
description: "Generated API reference for std.debug."
sidebar:
  label: "std.debug"
---

# API Reference: `std.debug`

Source: `debug.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

## Structs

### `const StackCapture = struct`

A bounded capture of return addresses from the current call stack.
`len == 0` means the walk was unavailable or hit its first
invalid link; the first recorded frame is the caller of `captureStack`.


**Fields:**

- `frames`
- `len`

### `const StackBounds = struct`

The calling thread's stack range.


**Fields:**

- `base`
- `end`

### `const ResolvedFrame = struct`

One DWARF-resolved frame. `name` borrows the runtime's cached
mmap of `.debug_str` / DIE strings and is valid for the process lifetime;
`offset` is the byte offset from the function's link-time start.


**Fields:**

- `name`
- `offset`

## Functions

### `fn allocSite(``)`

The caller's return address, as an allocation-site token. This is
the `@returnAddress()` builtin wrapped so callers do not spell a builtin at
the allocation site; it lowers to `llvm.returnaddress(0)`.


### `fn queryThreadStackBounds(``)`

### `fn currentStackBounds(``)`

The calling thread's stack range, or `null` when the host cannot report it
(freestanding, or a platform without a stack-query API) — the walk then
keeps its pre-OLA-2611 link checks without the range validation.


### `fn captureStack(``)`

Capture up to `MAX_STACK_FRAMES` return addresses by walking the frame
pointer chain from `@frameAddress()`. This is deliberately the naive
frame-pointer walk Zig documents as "very simple, but typically
unreliable": it is bounded, and it validates every link (alignment,
monotonic increase, non-null return address, and — where the host reports
the stack range — that the whole frame record lies inside the calling
thread's stack) before dereferencing, so a missing or stale frame pointer
yields a shorter capture rather than a bogus one. The range check is what
stops the walk at a frameless C boundary: libc's thread trampoline leaves
the saved frame pointer unspecified, so following it past the entry frame
used to dereference an unrelated address. Naming the captured addresses is
`resolveFrame` / `formatStackSymbolized`; a build that omits frame pointers
gets an empty capture.


### `fn hexDigit(`nibble`)`

One lowercase hex digit for `nibble` (0..=15).


### `fn writeHex(`value, out`)`

Write `value` as zero-padded lowercase hex digits (one per 4 bits of the
pointer width) into `out` and return the count written.


### `fn formatStack(`capture, out`)`

Format `capture` as space-separated `0x` addresses into `out`, returning
the written slice. This is the structural raw form of a capture:
it never consults DWARF. Prefer `formatStackSymbolized` when a
report should name frames. Output truncates at a frame boundary when `out`
is too small, so a short buffer never yields a partial address.


### `fn resolveFrame(`address`)`

Resolve `address` through the hosted DWARF reader. Returns `null`
on freestanding builds, when debug data is absent/stripped without an
adjacent artifact, when the PC is uncovered, or when a nested runtime
report already holds the reentrancy guard — callers then print the
hex-address fallback. Never allocates.


### `fn formatFrame(`address, out`)`

Write one address as `name+0xoff` when DWARF resolves it, else as a
zero-padded `0x` hex address. Truncates at a token boundary: a buffer too
short for the whole token yields `0` rather than a partial name or address.


### `fn formatStackSymbolized(`capture, out`)`

Format `capture` with per-frame symbolization: each frame is
`name+0xoff` when the shared DWARF reader resolves it, otherwise the same
`0x` hex form `formatStack` writes. Truncates at a frame boundary.


### `fn formatRawAddress(`address, out`)`

Write `address` as `0x` + zero-padded lowercase hex; returns 0 when `out`
cannot hold a whole token (`0x` + one digit per nibble of the pointer).


### `fn assert(`cond, message`)`

Abort with `message` if `cond` is false, when assertions are enabled.


### `fn assertAt(`cond, file_line_message`)`

Abort with `file_line_message` if `cond` is false, when assertions are
enabled. Pass a literal like `"src/main.ara:42: expected non-empty"` until
`@src()` lands.


### `fn assertTrue(`cond`)`

Abort with a fixed assert failure string, when assertions are enabled.


### `fn todo(`message`)`

Mark unfinished code. Always aborts.


### `fn todoAt(`file_line_message`)`

Mark unfinished code with an explicit source location string. Always aborts.


### `fn unreachable(`message`)`

Mark a path that must never execute. Always aborts.


### `fn unimplemented(``)`

Convenience: abort with `"unimplemented"`.


## Submodules

- [`std.debug.elf`](/docs/api/generated/std/debug/elf)
- [`std.debug.macho`](/docs/api/generated/std/debug/macho)
- [`std.debug.pe`](/docs/api/generated/std/debug/pe)

