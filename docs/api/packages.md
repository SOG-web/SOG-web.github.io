---
title: Packages
description: Optional libraries for the operating system and for databases, separate from std, added through araba.aon.
sidebar:
  label: Overview
  icon: package
  order: 1
---

A *package* is a library that ships with the toolchain repository but is not part of `std`: it binds something the language core does not, such as an operating-system interface, a bundled C library, or a network protocol.

Reach for a package when `std` does not cover what you need. Most programs need none: use `std` first, and use a platform package only for a raw operating-system call `std` hides.

There are two families:

- **Platform packages** wrap an operating system's own interface: `posix`, `linux`, `macos`, `win32`.
- **Database packages** talk to a data store: `sqlite`, `pg`, `redis`.

## Adding a package to your program

Packages are not injected like `std` and `runtime`. Declare each one in your `araba.aon` with a path, then import it by name:

```text
.{
    .manifest_version = 1,
    .package = .{
        .name = "my_app",
        .version = "0.1.0",
    },
    .dependencies = .{
        .sqlite = .{
            .path = "../path/to/araba/packages/sqlite",
        },
    },
}
```

```ara
const sqlite = @import("sqlite");
```

`araba.aon` is literal data: no code runs when it is read.

## What is in the box

| Package | Family | Backed by | Page |
| --- | --- | --- | --- |
| `sqlite` | database | the SQLite library, bundled inside the package | [Databases](/docs/api/packages/databases) |
| `pg` | database | pure Ara, PostgreSQL wire protocol v3 | [Databases](/docs/api/packages/databases) |
| `redis` | database | pure Ara, Redis RESP2 protocol | [Databases](/docs/api/packages/databases) |
| `posix` | platform | libc headers (Linux and macOS) | [Platform](/docs/api/packages/platform) |
| `linux` | platform | Linux kernel interface headers and raw syscalls | [Platform](/docs/api/packages/platform) |
| `macos` | platform | Darwin headers and a small shim | [Platform](/docs/api/packages/platform) |
| `win32` | platform | Win32 and NT interfaces | [Platform](/docs/api/packages/platform) |

## How packages treat C

Every package that calls into C follows the same rules, so you can read any of them the same way:

- **No C pointers in public signatures.** A raw `[*c]` pointer may appear inside an implementation, but what you call takes and returns Ara types: slices, integers, handles, and the package's own structs.
- **Every unsafe step is marked.** Calls that pass opaque pointers or C structs sit inside `trust { ... }`, so a reviewer can find them.
- **Errors are typed and closed.** Each package declares a small error set (`SqlError`, `PgError`, `RedisError`, `Errno`, `Win32Error`) rather than leaking `errno` or `GetLastError` codes.
- **Owned resources clean up after themselves.** `Db`, `Statement`, `Connection`, `Client`, `Socket`, and `DlHandle` have an idempotent `close()` (or `finalize()`) and a `drop fn` that calls it, so leaving a scope closes them. Views into library memory say how long they stay valid.

Native code lives inside the package that uses it, never in `std`. `sqlite` carries its C source under `packages/sqlite/vendor/` and builds it through a `build.ara`; `posix` and `win32` carry the smallest C shim they need; `pg` and `redis` are pure Ara.

## Which package for which platform

`std.platform` picks `posix`, `linux`, `macos`, or `win32` for the compile target, so portable code does not import a platform package unconditionally. See [Platform detection](/docs/api/std/platform).

## Smallest complete example

```ara
const sqlite = @import("sqlite");

pub fn main() u8 {
    var db = sqlite.Db.open(":memory:") catch return 1;
    db.exec("CREATE TABLE t(x INTEGER, label TEXT);") catch return 2;
    db.exec("INSERT INTO t(x, label) VALUES (41, 'answer');") catch return 3;
    const x = db.queryInt64("SELECT x FROM t;") catch return 4;
    db.close();
    if (x != 41) return 5;
    return 42;
}
```

Opens an in-memory database, inserts a row, reads it back, and exits `42`.

## Pitfalls

- The package must be listed in `araba.aon`. Without it `@import("sqlite")` fails with `A4001`, module not found.
- `posix.errnoError` and `win32.lastError` return a bare error value; bind it to an error union (`const r: posix.Errno!u8 = posix.errnoError();`) before using `catch`.
- A package being available on a target does not mean the hosted runtime is. The experimental Windows target has the `win32` package, but the hosted `App` runtime is not validated on a native Windows machine.

## Full API

The generated declaration pages live under [Generated reference](/docs/api/generated): [sqlite](/docs/api/generated/packages/sqlite), [pg](/docs/api/generated/packages/pg), [redis](/docs/api/generated/packages/redis), [posix](/docs/api/generated/packages/posix), [linux](/docs/api/generated/packages/linux), [macos](/docs/api/generated/packages/macos), [win32](/docs/api/generated/packages/win32).
