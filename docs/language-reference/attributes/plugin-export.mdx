---
title: "@(plugin_export)"
description: Generate a versioned native-plugin descriptor from an interface and its single implementation.
sidebar:
  label: "@(plugin_export)"
---

<RefHeader kind="Attribute · Interface" />

## Syntax

```ara
@(plugin_export, version = 1)
pub const MathPlugin = interface {
    fn add(a: c_int, b: c_int) c_int;
    fn answer() c_int;
};

const MathImpl = struct {
    const Self = @This();
};

impl MathPlugin for MathImpl {
    fn add(a: c_int, b: c_int) c_int { return a + b; }
    fn answer() c_int { return 42; }
}
```

## Rules

<Rules>
  <Rule n="R1">`@(plugin_export, version = N)` goes on an `interface` binding. The compiler emits the same descriptor as the hand-written form: a `PluginApi` struct and a `plugin_descriptor` accessor, which is the C symbol a host looks up.</Rule>
  <Rule n="R2">`version = N` is the plugin ABI version written into the descriptor's `abi_version` field. If you leave out the version, the compiler uses 1.</Rule>
  <Rule n="R3">The interface needs one `impl` for the concrete type. The generated shims call that impl's methods.</Rule>
  <Rule n="R4">Methods use C-compatible types such as `c_int`. Plugin methods are an ABI boundary: prefer plain integers, opaque handles, and `extern` structs over slices or `dyn`.</Rule>
  <Rule n="R5">If the module already exports a function named `plugin_descriptor` with the C calling convention, the compiler generates nothing. The hand-written descriptor wins.</Rule>
  <Rule n="R6">A host loads the library with `dl.loadPlugin(api.PluginApi, path, api.PluginAbiVersion)`. A missing descriptor is `error.SymbolMissing`, and a version mismatch is `error.VersionMismatch`.</Rule>
  <Rule n="R7">Build the plugin as a shared library (`--shared`, or `add_shared_library` in `build.ara`).</Rule>
</Rules>

## Example: the host side

A plugin has no `main`, so there is no single-file program to run. The host below loads it and checks the results. The test in `tests/bootstrap/native_plugin_sugar/` builds both sides.

```ara
const dl = @import("std.os.dl");
const api = @import("plugin_api");
const paths = @import("plugin_paths");

pub fn main() u8 {
    var plugin = dl.loadPlugin(api.PluginApi, paths.plugin_path, api.PluginAbiVersion) catch {
        return 1;
    };
    if (plugin.api.answer() != 42) {
        return 2;
    }
    if (plugin.api.add(20, 22) != 42) {
        return 3;
    }
    plugin.close();
    return 0;
}
```

## Diagnostics

`@(plugin_export)` has no diagnostic of its own. A malformed argument (for example a key other than `version`) is a parse error.

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/native-plugins">Native plugins</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/interface">interface and dyn</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/impl">impl</RelatedLink>
</Related>
