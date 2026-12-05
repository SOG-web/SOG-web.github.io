---
title: Platform detection
description: std.platform — facts about the compile target and the selector that picks the matching platform package.
sidebar:
  label: Platform
  icon: cpu
  order: 20
---

`std.platform` tells a program which machine it is being built for: the operating
system, the processor family, the pointer width. It also chooses the *platform
package* for that target (`posix`, `linux`, `macos`, or `win32`), so one source file
can hold platform-specific code without a C-style `#ifdef`.

It is the standard-library front end for the compiler-provided
`@import("builtin")`. The facts are about the target being compiled for, which can
differ from the machine doing the compiling when you cross-compile.

## When to reach for it

| You need | Use |
| --- | --- |
| Different code on Windows and Unix | `comptime if (platform.isWindows())` |
| The pointer size, or the target triple for a log line | `pointerBitWidth()`, `targetTriple()` |
| The last OS error without caring which OS | `ambientErrorCode()` |
| The POSIX, Linux, macOS, or Win32 API itself | the [platform packages](/docs/api/packages/platform) |
| The value of an environment variable or the process id | [`std.os`](/docs/api/std/os) |
| Which targets are supported, and at what tier | [`CAPABILITIES.md`](../../../CAPABILITIES.md) |

## Import

```ara
const platform = @import("std.platform");
```

## A first example

This program reads a few target facts and checks that they agree with each other. It
exits with `0` on every supported target.

```ara
const platform = @import("std.platform");
const str = @import("std.text.str");

fn main() u8 {
    if (platform.pointerBitWidth() < 32) return 1;
    if (str.eql(platform.targetTriple(), "")) return 2;
    if (platform.isUnix() and platform.isWindows()) return 3;
    if (platform.isMacos() and !platform.isUnix()) return 4;
    return 0;
}
```

## Key types and functions

*Comptime-known* means the compiler knows the value while compiling, so it can drop
the code that does not apply. A function such as `isMacos()` is a trivial test that
the compiler can also fold at compile time inside `comptime if`.

| Name | Kind | Meaning |
| --- | --- | --- |
| `Os`, `Arch`, `Abi`, `Endian` | type | The generated enums behind `builtin.Os` and friends. |
| `os`, `arch`, `abi`, `endian` | comptime value | The active target's tags. Compare directly: `platform.os == .macos`. |
| `pointerBitWidth()` | `u16` | `32`, `64`, and so on. |
| `targetTriple()` | string | The normalized target triple, useful in diagnostics and cache keys. |
| `isFreestanding()`, `isDebug()` | `bool` | Build mode. |
| `single_threaded`, `isSingleThreaded()` | comptime `bool` | Hosted builds are multi-threaded unless compiled with `--single-threaded`. |
| `is_wasm`, `isWasm()` | comptime `bool` | True for a WebAssembly architecture. |
| `isUnix()`, `isWindows()`, `isMacos()`, `isLinux()` | `bool` | Coarse classification that folds inside `comptime if`. |
| `family()` | `Family` | `.unix` (Linux, macOS, and the BSDs), `.windows`, or `.other`. |
| `package()`, `packageName()` | `Package`, string | The package selected for the target: `.macos`, `.linux`, `.posix` (other Unixes), `.win32`, or `.none`. The name is `"macos"`, `"linux"`, `"posix"`, `"win32"`, or `""`. |
| `ambientErrorCode()` | `i32` | The thread's last OS error: `errno` on Unix, `GetLastError` on Windows. `0` means the last call succeeded. |
| `kernelEventConstantsMatch()` | `bool` | Checks the kqueue constants (macOS) or epoll constants (Linux) against expected values. A selector self-test. |

`family()` returns an enum value, so it is a runtime-style call. When a condition
must remove code, compare `os` or call `isUnix()` or `isWindows()` inside
`comptime if`.

## Common patterns

### One file, several platforms

Put platform code in a `comptime if` over the comptime facts. The compiler analyzes
only the branch that applies, so the other branch's imports, types, and declarations
are never resolved.

```ara
const platform = @import("std.platform");

fn main() u8 {
    // No dedicated package for this target.
    if (!platform.isUnix() and !platform.isWindows()) {
        return 0;
    }

    // `comptime if` over a comptime-known fact or a trivial `is*` predicate
    // prunes the untaken branch: its import is never resolved.
    comptime if (platform.isWindows()) {
        const win32 = @import("win32");
        if (win32.GENERIC_READ() == 0) {
            return 1;
        }
    } else {
        const posix = @import("posix");
        if (posix.getpid() <= 0) {
            return 2;
        }
    }

    // Or let the selector choose the package.
    if (platform.ambientErrorCode() != 0) {
        return 3;
    }
    return 42;
}
```

On a supported Unix or Windows target this program exits with `42`.

### Let the selector choose

`ambientErrorCode()` and `kernelEventConstantsMatch()` each import only the target's
package inside a `comptime if`. Use them as models for your own helpers: write one
function per concern, with the platform branches inside it, and call that function
from portable code.

## Pitfalls

- **Nested imports must be `const` bindings.** Inside a `comptime if` branch, write
  `const m = @import("module");` and then call `m.fn()`. A function-local `@import`
  binds a module alias, not a runtime value, and a `var` with a non-comptime
  initializer is rejected inside the pruned branch.
- **The other platform's package must still translate.** The loader finds every
  branch's imports up front, because it cannot know which branch applies, and it
  type-checks the C modules of each loaded package on the build host.
  `packages.linux`, `packages.macos`, and `packages.win32` ship small cross-host
  header fallbacks for this reason. The compiler still resolves and emits only the
  branch that applies.
- **Target is not host.** `platform.os` is the system you compile for. A test that
  inspects the machine at run time should use [`std.os`](/docs/api/std/os).
- **Prefer `os` or `isUnix()` when pruning.** Branching on the value of `family()`
  does not remove the other branch.
- **`.other` and `.none` exist.** A target that is not Linux, macOS, a BSD, or Windows
  has no platform package. Handle it, or return early as the example does.

## Status

<Status id="std.core" />

Target tiers (which operating systems are stable, preview, or experimental) are in
[`CAPABILITIES.md`](../../../CAPABILITIES.md).

## Full API

[std.platform](/docs/api/generated/std/platform). The packages the selector chooses
between are described in [Platform packages](/docs/api/packages/platform).
