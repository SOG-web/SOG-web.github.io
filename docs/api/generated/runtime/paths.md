---
title: "runtime.paths"
description: "Generated API reference for runtime.paths."
sidebar:
  label: "runtime.paths"
---

# API Reference: `runtime.paths`

Source: `paths.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Hosted path conventions and executable location.

Only ambient/environment-derived paths live here: XDG-style config, cache,
and data directories plus the running executable's path. General filesystem
traversal stays in `std.fs`. Every returned path is owned by the passed
allocator.

These helpers do not read the ambient `context`; they take an explicit
`*const dyn Allocator` and read the environment directly through
`std.os.environment`. That keeps them usable before `App.startup` and from
tests, at the cost of the caller always naming the allocator. The returned
directories are not created and their contents are not validated — they are
the conventional locations only.

Platform defaults are environment-driven (XDG variables first, then `HOME`
with the conventional fallback), so the same code works on Linux, macOS,
and Windows without a compile-time platform switch. `exePath` uses the
runtime C module because resolving `/proc/self/exe`, `_NSGetExecutablePath`,
and `GetModuleFileNameA` is unavoidable multi-step glue.

## Complete example

```ara
const process = @import("runtime.process");
const paths = @import("runtime.paths");

fn main(app: *process.App) u8 {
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

Prints the resolved config directory and the path of the running executable
(both machine-dependent), then exits with status `0`. Set `XDG_CONFIG_HOME`
to make the first line deterministic.

---

## Functions

### `fn validateTemplateChars(``)`

Reject path templates that contain `NUL` or unpaired `{`/`}` at comptime.
Returns `true` when every brace is balanced and no NUL appears.


### `fn copyOut(`allocator, text`)`

### `fn fromEnv(`allocator, name`)`

### `fn homeJoined(`allocator, suffix`)`

### `fn configDir(`allocator`)`

The conventional per-user configuration directory.

`allocator` is a borrowed `*const dyn Allocator` that owns the result.
Resolution order: `$XDG_CONFIG_HOME`, else `$APPDATA` (Windows), else
`$HOME/.config`. Returns `?[]u8`: an owned path the caller frees with
`allocator.free(u8, dir)`, or `null` when none of the sources is set. Fails
only with `error.OutOfMemory`. The directory is not created or checked.


### `fn cacheDir(`allocator`)`

The conventional per-user cache directory.

`allocator` is a borrowed `*const dyn Allocator` that owns the result.
Resolution order: `$XDG_CACHE_HOME`, else `$LOCALAPPDATA` (Windows), else
`$HOME/.cache`. Returns `?[]u8`: an owned path the caller frees with
`allocator.free(u8, dir)`, or `null` when none of the sources is set. Fails
only with `error.OutOfMemory`. The directory is not created or checked.


### `fn dataDir(`allocator`)`

The conventional per-user data directory.

`allocator` is a borrowed `*const dyn Allocator` that owns the result.
Resolution order: `$XDG_DATA_HOME`, else `$APPDATA` (Windows), else
`$HOME/.local/share`. Returns `?[]u8`: an owned path the caller frees with
`allocator.free(u8, dir)`, or `null` when none of the sources is set. Fails
only with `error.OutOfMemory`. The directory is not created or checked.


### `fn exePath(`buffer`)`

Copy the path of the running executable into `buffer` (no trailing NUL).
Returns `Some(length)` on success, or `null` when unavailable or `buffer` is too small.


