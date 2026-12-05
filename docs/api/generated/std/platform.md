---
title: "std.platform"
description: "Generated API reference for std.platform."
sidebar:
  label: "std.platform"
---

# API Reference: `std.platform`

Source: `platform.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Compile-time platform detection and the supported platform selector.

`@import("builtin")` exposes the selected compilation target as ordinary
comptime constants. This module is the supported std-level front end: it
renames those facts in std vocabulary, classifies the target, and — the
important part — **selects the platform package per target**. Each
selection function imports only the package for the active target inside a
`comptime if`, so sema resolves the names, types, and bodies of the taken
branch alone. (The loader still discovers a nested import for every branch
and type-checks a loaded package through its bundled cross-host header
fallbacks, so the non-target package must remain translatable on the host;
`packages.linux`, `packages.macos`, and `packages.win32` all ship those
fallbacks.)

This is the single-file platform pattern:

```ara
const platform = @import("std.platform");

fn main() u8 {
comptime if (platform.isWindows()) {
// Windows-only code, resolved only for a Windows target.
} else comptime if (platform.isMacos()) {
if (platform.kernelEventConstantsMatch()) return 42;
}
return 1;
}
```

Branch pruning accepts either form:
`comptime if (platform.os == .macos) { ... }` or
`comptime if (platform.isMacos()) { ... }`. The `is*` helpers are trivial
predicates whose bodies are a single comptime-known `return`, so a
`comptime if` folds the call and eliminates the untaken branch before sema
resolves its imports. Prefer the comparison form when the condition is an
enum/tag equality; use the predicates when that reads clearer. `family()`
returns an enum and is for runtime classification (or compare
`platform.os` directly when pruning).

The package-selection helpers below (`ambientErrorCode`,
`kernelEventConstantsMatch`) show that form: each imports only the
target's package.

Nothing here allocates, owns, or opens a resource.

---

## Functions

### `fn pointerBitWidth(``)`

Pointer width in bits for the active target (`32`, `64`, ...).


### `fn targetTriple(``)`

The normalized triple string for the active target (for diagnostics and
cache keys; do not branch on the spelling — use `os`/`arch`).


### `fn isFreestanding(``)`

True for a freestanding build (`--freestanding`, no host runtime).


### `fn isDebug(``)`

True for the checked (debug) build mode.


### `fn isSingleThreaded(``)`

Predicate form of `single_threaded`.


### `fn isWasm(``)`

Predicate form of `is_wasm`.


### `fn family(``)`

Classify the active target.


### `fn isUnixTarget(``)`

### `fn isUnix(``)`

True when the target is a POSIX/Unix system (`posix` applies).


### `fn isWindows(``)`

True when the target is Windows (`win32` applies).


### `fn isMacos(``)`

True when the target is macOS.


### `fn isLinux(``)`

True when the target is Linux.


### `fn package(``)`

Pick the platform package for the active target: `macos`/`linux` (which
layer over `posix`) on those systems, `posix` on the other Unixes, `win32`
on Windows, `none` elsewhere.


### `fn packageName(``)`

The import name of `package()` (`"posix"`, `"linux"`, `"macos"`,
`"win32"`, or `""`).


### `fn ambientErrorCode(``)`

The thread's current OS error code: POSIX `errno` on Unix, the Win32
`GetLastError` code on Windows (`0` means the last call succeeded). The
`posix`/`win32` package is chosen at compile time; the other is never
resolved.


### `fn kernelEventConstantsMatch(``)`

True when the active target's kernel-event constants are the expected
values, chosen from `packages.macos` (kqueue) or `packages.linux` (epoll).
This is the selector choosing between two OS packages; the non-target one
is never resolved. The imported package's C modules load lazily, so
`packages.linux` (Linux-only headers) does not break a macOS build even
without relying on host stubs for the untaken branch.


## Enums

### `const Family = enum`

- `.unix`
- `.windows`
- `.other`

### `const Package = enum`

- `.posix`
- `.linux`
- `.macos`
- `.win32`
- `.none`

