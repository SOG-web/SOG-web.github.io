---
title: Paths
description: Where an application keeps its config, cache, and data, and where the running executable lives.
sidebar:
  label: Paths
  icon: folder
  order: 5
---

`runtime.paths` answers two questions: "which directory should my config, cache, or data go in?" and "where is my own executable?".

<Status id="runtime.hosted" />

Reach for it when a program stores per-user files. It does not list or open files; use `std.fs` for that.

```ara
const paths = @import("runtime.paths");
```

## How the directories are chosen

The answer comes from environment variables, so the same code works on Linux, macOS, and Windows with no platform switch. The first variable that is set wins:

| Function | Tries, in order |
| --- | --- |
| `configDir(allocator)` | `$XDG_CONFIG_HOME`, `$APPDATA`, `$HOME/.config` |
| `cacheDir(allocator)` | `$XDG_CACHE_HOME`, `$LOCALAPPDATA`, `$HOME/.cache` |
| `dataDir(allocator)` | `$XDG_DATA_HOME`, `$APPDATA`, `$HOME/.local/share` |
| `exePath(buffer)` | the operating system's record of the running executable |

These are conventional locations. The functions do not create the directory and do not check it exists.

## A first example

```ara
const process = @import("runtime.process");
const paths = @import("runtime.paths");

pub fn main(app: *process.App) u8 {
    const config = paths.configDir(app.allocator) catch return 1;
    if (config) |dir| {
        defer app.allocator.free(u8, dir);
        process.print(dir);
        process.print("\n");
    }
    var buffer: [1024]u8 = [0];
    const length = paths.exePath(buffer[..]) orelse return 2;
    process.print(buffer[0..length]);
    process.print("\n");
    return 0;
}
```

Prints the config directory and the path of the running executable (both depend on the machine) and exits `0`. When none of the variables is set, `configDir` returns `null` and only the executable path is printed. Set `XDG_CONFIG_HOME` to make the first line predictable.

## Key functions

| Name | Returns | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `configDir`, `cacheDir`, `dataDir` | `?[]u8` | `error.OutOfMemory`; `null` when no source variable is set | yes; you own the path, free with `allocator.free(u8, path)` |
| `exePath(buffer)` | `?usize`: the length written | `null` when the path cannot be read or does not fit | no; writes into your buffer, plus a trailing NUL |

The directory functions take an explicit `*const dyn Allocator` and read the environment directly, not through `App`. They work before `App.startup` and in tests.

## Common patterns

- Join your app name onto the result: `<configDir>/myapp/settings.aon`, then create it with `std.fs`.
- Fall back to the working directory when `configDir` returns `null`.

## Pitfalls

- A `null` result is normal in minimal containers with no `HOME`. Handle it.
- Free the owned path. Do not free the `exePath` buffer: you own it as a stack array.
- Do not assume the directory exists.

## Full API

[runtime.paths](/docs/api/generated/runtime/paths).

Related: [Process & App](/docs/api/runtime/process) for `homeDir` and `tempDir`, [std.fs](/docs/api/std/fs).
