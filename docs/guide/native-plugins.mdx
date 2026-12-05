---
title: Native plugins
description: Load native shared libraries from Ara with std.os.dl, build an Ara shared library, check a plugin's ABI version at load time, and keep ownership clear across the boundary.
sidebar:
  label: Native plugins
---

<ChapterHeader part="Part V · Systems" minutes={14} status="c.interop" needs="Editor setup" needsHref="/docs/guide/editor-setup" />

A **plugin** is code that a program loads while it is running, instead of linking it in
when the program is built. Ara has no interpreter and no hidden runtime metadata, so a
plugin here is an ordinary native shared library with a C interface. The **host** opens the
library, looks up functions by name, and calls them through C function pointers. The plugin
can be written in C, C++, Rust, Zig, or Ara.

<Objectives>
  <li>load a shared library and call a function in it</li>
  <li>call a C function that takes arguments</li>
  <li>build an Ara shared library and generate its C header</li>
  <li>check a plugin's ABI version when it loads</li>
  <li>keep ownership and allocation on one side of the boundary</li>
</Objectives>

This works today on POSIX hosts: loading a library, indirect C-ABI calls with arguments,
`export(.c)`, and Ara shared libraries as first-class `araba build` artifacts. It builds on
<Status id="c.interop" />. If you need the C side first, read
[Calling C](/docs/guide/c-interop) and [Exporting to C](/docs/guide/c-interop-exporting).

## Load a library

`std.os.dl` wraps the POSIX loader (`dlfcn.h`).

| API | Meaning |
| --- | --- |
| `dl.dlopen(path, lazy) DlError!DlHandle` | Open a library. `null` opens the current executable. `lazy = false` resolves everything now (`RTLD_NOW`), and `true` is `RTLD_LAZY`. |
| `handle.sym(name) DlError!*anyopaque` | Look up an exported symbol. |
| `handle.close()` | Close explicitly. `DlHandle` is drop-managed and closes at scope exit, and closing twice is safe. |
| `dl.dlerror() ?[:0]const u8` | The loader's last error text. |

This host loads a function that takes no arguments. The address that `sym` returns is an
untyped `*anyopaque`, so you cast it to the callable type before you use it:

```ara
const dl = @import("std.os.dl");

fn main() u8 {
    var handle = dl.dlopen("./libplugin.dylib", false) catch {
        return 1;
    };
    const raw = handle.sym("plugin_answer") catch {
        return 2;
    };
    const answer: *const export(.c) fn() c_int = @ptrCast(*const export(.c) fn() c_int, raw);
    if (answer() != 42) {
        return 3;
    }
    handle.close();
    return 42;
}
```

- The library path is a runtime string. Keep it a configured value (a `build.ara` option or an argument). Ara has no ambient library search path on purpose.
- A C-calling-convention function pointer is written `*const export(.c) fn(Args...) Return`.
- Casting the loader's `*anyopaque` to that typed pointer with `@ptrCast` is ordinary. No surrounding `trust` is needed.

### Calls with arguments

An indirect call through `*const export(.c) fn(...)` passes scalar arguments and returns
using the target's C ABI. That holds for a function resolved with `sym` and for an Ara
`export(.c)` function called through a pointer:

```ara
const raw = handle.sym("plugin_add") catch return 2;
const add_fn: *const export(.c) fn(c_int, c_int) c_int =
    @ptrCast(*const export(.c) fn(c_int, c_int) c_int, raw);
const value = add_fn(20, 22); // 42
```

A C shim is no longer needed to deliver parameters. It can still help when a third-party
API uses a nonstandard calling convention, but that is a wrapper concern.

## The plugin side

### A C plugin

Any C-ABI toolchain works:

```sh
# Linux
clang -shared -fPIC plugin.c -o libplugin.so

# macOS
clang -dynamiclib -fPIC plugin.c -o libplugin.dylib

# Windows (mingw-compatible)
zig cc -shared -fPIC plugin.c -o plugin.dll
```

```c
#include <stdint.h>

int32_t plugin_answer(void) { return 42; }
int32_t plugin_add(int32_t a, int32_t b) { return a + b; }
```

The host above loads `plugin_answer` and gets `42`.

### An Ara plugin

`export(.c)` gives a free function the C ABI. Variadic functions are supported:

```ara
export(.c, name = "araba_add")
fn add(a: c_int, b: c_int) c_int {
    return a + b;
}

export(.c, name = "araba_sum")
fn sum(count: c_int, ...) c_int {
    var ap: c.va_list = undefined;
    @vaStart(ap, count);
    var total: c_int = 0;
    var i: c_int = 0;
    while (i < count) {
        total = total + @vaArg(ap, c_int);
        i = i + 1;
    }
    @vaEnd(ap);
    return total;
}
```

`araba emit-h` writes a C header for a source file:

```sh
araba emit-h --output=engine.h src/engine.ara
```

When the C code is part of the same program, declare it as a typed C module in `build.ara`
(headers, sources, include directories, defines, libraries), so `araba build` compiles and
links both halves. `tests/bootstrap/c_export/` is the working reference: Ara exports
`araba_add` and a variadic `araba_sum`, a C program calls them, and the built program exits
`42`.

### Build an Ara shared library

A shared library is a first-class artifact. On the command line, use
`araba plugin.ara libplugin.so --shared`. When the plugin and its host build together, use
`add_shared_library` in `build.ara`. `--shared` implies freestanding, so there is no hosted
`main`, and the link step gets `-shared` (or `-dynamiclib` on macOS). `.emit_h = true`
writes the C header next to the artifact.

```ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;

pub fn build(b: *Build) anyerror!void {
    const api_mod = try b.addModule(.{ .name = "plugin_api", .root = b.path("plugin_api.ara") });
    const plugin_mod = try b.addModule(.{ .name = "plugin", .root = b.path("plugin.ara") });
    try b.addModuleDep(.{ .module = plugin_mod, .name = "plugin_api", .dep = api_mod });
    const plugin = try b.add_shared_library(.{
        .name = "plugin",
        .root_module = plugin_mod,
        .emit_h = true,
    });
    try b.exportModule("plugin", plugin_mod);
    _ = plugin;
}
```

An Ara plugin has a plain C surface, so its public types follow the same rules as any
exported Ara function: `c_int`, `bool`, `f32`, `?*anyopaque`, and `extern struct`. No fat
slices, no error unions, and no Ara resource crosses the boundary.

## A versioned contract

Looking up a symbol by string is the basic tool. On top of it you can build a contract that
is checked when the library loads. Both sides share one `extern struct` whose **first field
is `abi_version: u32`** and whose other fields are function pointers:

```ara
pub const PluginAbiVersion: u32 = 1;

pub const PluginApi = extern struct {
    abi_version: u32,
    name: [*c]const c_char,
    add: *const export(.c) fn(c_int, c_int) c_int,
    answer: *const export(.c) fn() c_int,
};
```

The plugin exports a function named `plugin_descriptor` that returns that struct. You can
write it by hand, or put `@(plugin_export, version = N)` on an `interface` with a single
`impl`, and the compiler generates the descriptor. The host then calls `dl.loadPlugin`:

```ara
const dl = @import("std.os.dl");
const api = @import("plugin_api");

fn main() u8 {
    var plugin = dl.loadPlugin(api.PluginApi, "./libplugin.dylib", api.PluginAbiVersion)
        catch return 1;
    if (plugin.api.answer() != 42) return 2;
    plugin.close();
    return 42;
}
```

`loadPlugin` resolves `plugin_descriptor`, calls it to get the struct by value, and
compares `abi_version` with the version you expect. A missing descriptor is
`error.SymbolMissing`, and a wrong version is `error.VersionMismatch`. Both record the
failing symbol for `dl.dlerror()`. A renamed export or an ABI change is therefore a
load-time error with a name attached, not a call through a mistyped pointer.
`tests/bootstrap/native_plugin/` is the reference: a host that succeeds, a host that expects
the wrong version, and a host pointed at a library with no descriptor.

## ABI and ownership rules

- **Keep the public surface C-safe.** Use `c_int`, `c_uint`, and similar, `bool`, `f32`, `f64`, `?*T`, `?*anyopaque`, `extern struct`, and `*const export(.c) fn(...) R`.
- **No raw C pointers in public Ara APIs.** Convert at the boundary with an explicit `@ptrCast` (or a `trust fn` claim when you manufactured the address). Keep `[*c]T` inside the call and use `?*anyopaque` handles in signatures.
- **Ownership is explicit.** A handle you pass into a plugin transfers responsibility by convention. A handle returned to the host is the host's to `drop`. There is no hidden copy, reference count, or finalizer.
- **Allocate and free on one side.** Never free across the boundary with an ambient allocator. Pass a capability or function table in, or keep allocation entirely in the host.
- **Keep C entry points total.** Return status codes or null, and lift them into Ara error sets at the call site.
- **Callbacks.** Pass `*const export(.c) fn(...)` values to C. C calling back into Ara is fully supported.

| Platform | Loader | Suffix | Notes |
| --- | --- | --- | --- |
| Linux | `std.os.dl` (`dlopen`) | `.so` | build with `-shared -fPIC` |
| macOS | `std.os.dl` (`dlopen`) | `.dylib` | build with `-dynamiclib -fPIC`. Signing and hardened-runtime rules apply |
| Windows | `packages/win32/src/dl.ara` (`LoadLibraryA`) | `.dll` | `std.os.dl` is POSIX-only, so use the win32 package |

## Limits

1. The descriptor is one contract per library. `loadPlugin` checks `abi_version` and returns a typed struct of function pointers, but plain `handle.sym(name)` is still by string, so an entry point outside the descriptor is checked only when called.
2. There is no plugin search path or install layout. The host names the path.
3. Header generation has gaps. Imported C structs used in exported signatures are referenced but not declared or included, so include the original header before the generated one or hand-maintain the plugin-facing header. Function-pointer parameters print as `void*`, so prefer opaque handles (`?*anyopaque`) in public signatures. A function-pointer field in an `extern struct` also prints as a plain pointer, so a C consumer of a struct of callbacks writes that declaration by hand. The guard and header name come from the source file name, and `--output` controls the location.
4. Hot reload and state migration are out of scope. Unload a library only when no live handles, loans, or callbacks point into it.

## Where the pieces live

- `std/src/os/dl.ara`: the POSIX loader (`DlHandle`, `dlopen`, `sym`, `dlerror`).
- `packages/win32/src/dl.ara`: the Windows loader over `LoadLibraryA` and `GetProcAddress`.
- `tools/emit_h/` and `araba emit-h`: C header generation for `export(.c)`.
- `tests/bootstrap/c_export/`: Ara exports consumed by a C program through `araba build`.

<Recap>
- A plugin is a native shared library with a C interface. `dl.dlopen` opens it and `sym` finds a function.
- Cast the `*anyopaque` from `sym` to `*const export(.c) fn(...)` with `@ptrCast` before calling.
- `--shared` or `add_shared_library` builds an Ara library, and `.emit_h = true` writes its header.
- `dl.loadPlugin` checks a descriptor's `abi_version` at load time and reports `SymbolMissing` or `VersionMismatch`.
- Allocate and free on the same side, and keep Ara resources off the boundary.
</Recap>

<QuickCheck
  question="A host expects `abi_version` 2 but the library was built with version 1. What does `dl.loadPlugin` do?"
  options={[
    "Calls the functions anyway",
    "*Returns error.VersionMismatch and records the failing symbol for dl.dlerror()",
    "Panics at load time",
  ]}
  explain="loadPlugin compares abi_version before it hands back the typed struct, so ABI drift is a named error value at load time."
  hint="A missing descriptor and a wrong version are both error values."
/>

<NextUp prev="Editor setup" prevHref="/docs/guide/editor-setup" next="CLI reference" nextHref="/docs/guide/cli-reference" />
