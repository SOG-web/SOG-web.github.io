---
title: Native Plugins
description: Design space for Ara native plugins — shared-library artifacts, typed plugin ABIs, host capability tables, and ergonomic loading.
sidebar:
  label: Native Plugins
  icon: puzzle
  order: 20
---

<Badge variant="success">Shipped</Badge>

Status: shipped under OLA-480. The [Native Plugins guide](/docs/guide/native-plugins)
is the user-facing contract; this page keeps the design rationale and the three
descriptor strategies (hand-written, `@(plugin_export)`, `build.ara` generator).
The generator path (`add_plugin_abi`) remains optional for C-first projects.

---

## Principles

1. **No hidden runtime.** A plugin is an ordinary native shared library with a C
   ABI. There is no interpreter, no runtime type metadata, and no dynamic
   dispatch the compiler did not already model.
2. **Explicit edges.** Loading, symbol resolution, and every call through a
   foreign pointer are explicit; failures are error values, never silent nulls
   or ambient search behavior.
3. **Declared authority.** Library paths and include/search roots come from the
   build graph, not `LD_LIBRARY_PATH`, the working directory, or the
   environment.
4. **Affine ownership across the boundary.** Handles and buffers belong to one
   side at a time; transfers are explicit (`move` at the Ara edge, documented
   conventions on the C edge). Nothing is refcounted or finalized implicitly.
5. **The artifact graph is typed.** Host and plugin are nodes in `build.ara`; the
   build knows the dependency, the output location, and the ABI version.

## Current state (shipped)

| Capability | Status |
| --- | --- |
| `std.os.dl` loader (`dlopen`/`sym`/`dlerror`, RAII `DlHandle`) | Works (POSIX) |
| Zero-argument and argument-carrying indirect C-ABI calls | Works (OLA-1560) |
| Non-C-callconv indirect calls with parameters | Works |
| `export(.c)` + variadics + `araba emit-h` | Works |
| Ara source → shared library (`--shared` / `add_shared_library`) | Works |
| Typed descriptor MVP + `loadPlugin` + `@(plugin_export)` | Works |

## P0 — Indirect C-callconv calls must deliver arguments

The call instruction for an indirect call does not honor the C calling
convention of the pointer's type, so arguments are read from the wrong
locations. Zero-argument calls cannot expose this, which is why `getpid()` via
`dlsym` works while `abs(-42)` returns garbage.

Investigation direction: verify that the MIR call node carries the callee type's
`callconv_c` into LLVM emission for indirect calls (direct C calls and C→Ara
callbacks already work). Regression coverage must include both a `dlsym`'d libc
function with arguments and an Ara `export(.c)` function called through a
pointer, plus the C host control.

## P1 — First-class shared-library artifacts

Proposed surface:

```ara
// build.ara (proposed API)
const build_api = @import("std.meta.build");

pub fn build(b: *build_api.Build) void {
    const plugin_module = b.addModule(.{ .name = "plugin", .root = .{ .root_relative = "src/plugin.ara" } });
    const plugin = b.add_shared_library(.{ .name = "plugin", .root_module = plugin_module });
    const host_module = b.addModule(.{ .name = "host", .root = .{ .root_relative = "src/main.ara" } });
    const host = b.addExecutable(.{ .name = "host", .root_module = host_module });
    host.add_artifact_dependency(plugin);
}
```

- `araba --shared src/plugin.ara out/libplugin.dylib` for the single-file case:
  entry-point checks and the synthesized hosted `main` are disabled, and the
  link step uses the platform's shared-object mode.
- `araba build <lib>` builds the library; `install` copies it to
  `<prefix>/lib`; `check` covers it.
- A host artifact depending on a plugin artifact fixes build order and yields a
  stable, graph-derived load path. The host receives that path through a
  generated constant or an option — never by guessing.
- Optional `emit_h` output generated beside the artifact so the C ABI header and
  the library ship together.

## P2 — Typed plugin ABI

One exported descriptor accessor per plugin replaces string-by-string lookup at
the call site. The invariant across every generation strategy is:

> **one exported accessor symbol, one `extern struct` layout, one
> `abi_version` field.**

```ara
// shared ABI module (source of truth for plugin and host)
pub const PluginApi = extern struct {
    abi_version: u32,
    name: [*c]const c_char,
    add: *const export(.c) fn(c_int, c_int) c_int,
    answer: *const export(.c) fn() c_int,
};
```

Current C-ABI rules shape this:

- `export(.c)` applies to free functions only, so the descriptor is fetched
  through an exported accessor returning the struct by value; there is no
  exported global.
- Bare string literals do not convert to C string pointers; `std.mem.cstr`
  (`stringPtr` / `stringPtrUnchecked`) converts at the boundary.
- Optional pointers are not C-ABI-safe in exported signatures today
  (`validateCAbiType` has no `.optional` case), so entries are always present
  and new optional behavior arrives as a version bump, not a null slot.

The host resolves the accessor once, validates `abi_version`, and receives the
table:

```ara
// proposed loader shape; today the accessor fetch and call are written by hand
const dl = @import("std.os.dl");
const plugin = try dl.loadPlugin(PluginApi, "./libplugin.dylib");
if (plugin.add(20, 22) != 42) {
    return 1;
}
```

- `HostApi` carries `alloc`/`free`/`log`/`panic` function pointers so plugins do
  not allocate through an ambient allocator; whoever allocates frees.
- Version policy: `abi_version` is bumped on any layout or signature change;
  the loader refuses unknown versions with a typed error naming both versions.

The generation strategy is decided below; the runtime ABI does not change with
it.

## Descriptor generation — options and decision

### A. Hand-written `extern struct` (verified shape)

The shared ABI module is the source of truth; plugin and host import it. This
shape compiles and runs against the current compiler (a real plugin still needs
P1's shared-library artifact).

```ara
// plugin_api.ara
pub const PluginApi = extern struct {
    abi_version: u32,
    name: [*c]const c_char,
    add: *const export(.c) fn(c_int, c_int) c_int,
    answer: *const export(.c) fn() c_int,
};

pub const PluginAbiVersion: u32 = 1;
```

```ara
// plugin.ara — `export(.c)` only applies to free functions, so the descriptor
// is fetched through an accessor.
const cstr = @import("std.mem.cstr");
const api = @import("plugin_api");

export(.c)
fn plugin_add(a: c_int, b: c_int) c_int {
    return a + b;
}

export(.c)
fn plugin_descriptor() api.PluginApi {
    return api.PluginApi {
        .abi_version = api.PluginAbiVersion,
        .name = @ptrCast([*c]const c_char, cstr.stringPtrUnchecked("math")),
        .add = &plugin_add,
        .answer = &plugin_answer,
    };
}
```

```ara
// host.ara
const dl = @import("std.os.dl");
const api = @import("plugin_api");

fn main() u8 {
    var handle = dl.dlopen("./libplugin.dylib", false) catch { return 1; };
    const raw = handle.sym("plugin_descriptor") catch { return 2; };
    const descriptor_fn: *const export(.c) fn() api.PluginApi =
        @ptrCast(*const export(.c) fn() api.PluginApi, raw);
    const plugin = descriptor_fn();
    if (plugin.abi_version != api.PluginAbiVersion) { return 3; }
    handle.close();
    return 42;
}
```

Costs: manual version bumps, and `emit-h` cannot yet print function-pointer
fields correctly (it emits `const void** add;` instead of
`int (*add)(int, int);`), so C consumers need a hand-maintained header until P4.

### B. `@(plugin_export)` on an interface (sugar over A)

The interface becomes the source of truth and the compiler emits A's struct and
accessor unchanged:

```ara
@(plugin_export, version = 1)
pub const Math = interface {
    const Self = @This();
    fn add(a: c_int, b: c_int) c_int;
    fn init(host: *const HostApi) c_int;
};
```

Host side:

```ara
const plugin = try dl.loadPlugin(math.Math, "./libmath.dylib");
if (plugin.add(20, 22) != 42) {
    return 1;
}
```

Compiler surface required: a member attribute (parser + sema, like
`c_handle(...)`), generated exported shims and one descriptor symbol,
C-ABI validation of interface methods with clear rejection of generics/`dyn`/
slices, `emit-h` integration, a single-impl rule (or `@(plugin_export)` on the
impl), and `dl.loadPlugin` in std. Payoff: signature checking at plugin compile
time and one version source.

### C. `build.ara` generator (for C-first and polyglot projects)

A structured ABI description in the build graph emits the Ara module, the C
header, and optionally export shims:

```ara
// build.ara
const build_api = @import("std.meta.build");

pub fn build(b: *build_api.Build) void {
    const abi = b.add_plugin_abi(.{
        .name = "math",
        .version = 1,
        .methods = .{
            .{ .name = "add", .params = .{ c_int, c_int }, .result = c_int },
        },
    });
    abi.emit_ara("src/generated/plugin_api.ara");
    abi.emit_c("include/plugin_api.h");
}
```

No new syntax; the ABI description participates in cache identity; best when
the C header matters most. Costs: generated files (IDE/navigation crosses a
generation boundary), and shim generation drifts toward B once the generator
must know implementation symbols.

### Comparison and decision

| | A: hand-written | B: `@(plugin_export)` | C: build.ara generator |
| --- | --- | --- | --- |
| Compiler work | none | attribute + codegen + emit-h + loader | none (build-library work) |
| Source of truth | shared `.ara` module | `interface` declaration | `build.ara` description |
| Drift risk | manual version bumps; manual C header | eliminated in-Ara; C via generated header | eliminated if the description is authoritative |
| C-first plugins | manual header | generated header | generated header (best) |
| Signature checking | no | yes, at plugin compile time | at generation time only |
| IDE/navigation | direct | direct | generated files |
| Fits the tree today | yes | no | partially (new build API) |

**Decision:** ship **A** as the P2 MVP once P0 (call correctness) and P1
(artifacts) land; make **P4** generate the C header from the same `extern
struct` so only one side is hand-written; then implement **B** as sugar that
emits A's symbol and layout unchanged; use **C** where build-time generation is
genuinely needed (C-first plugins, generated headers for polyglot projects).
Because all three emit the same accessor symbol, struct layout, and version
field, the mechanism is reversible.

## P3 — Loader ergonomics

- `DlError` should carry the failing symbol name (today it is a bare error
  value), and `dlerror()` text should be attached when available.
- `symOrNull` for probing optional entry points; `sym(comptime T, name)` to
  resolve and cast in one step under `trust`.
- `RTLD_LOCAL` (default) and `RTLD_GLOBAL` selection per open.
- Diagnostics for the common failure classes: missing dependency, wrong
  architecture, version mismatch, and duplicate plugin name.

## P4 — `emit-h` completeness

- Emit `#include` or forward declarations for imported C types used in exported
  signatures (today the c_export oracle's `Big` appears in the header without a
  declaration).
- Function-pointer parameters as typedefs rather than `void*`.
- Opaque handle typedefs (`typedef struct ArabaDatabase ArabaDatabase;`) and
  enum typedefs.
- An `ARABA_EXPORT` visibility macro so Windows builds export deliberately.

## P5 — Tests, CI, and docs

- A bootstrap fixture that `araba build`s a plugin and a host, loads the plugin
  through the typed loader, and exercises an argument-carrying call, a
  missing-symbol failure, and a version mismatch.
- Golden snapshot for generated headers.
- The guide is compile-checked in CI alongside the fixture so documented
  behavior cannot drift.

## Open questions

1. **Accessor symbol name:** the decision fixes one accessor and one layout;
   whether it is spelled `plugin_descriptor`, `araba_plugin_v1`, or
   `<name>_plugin_v1` is still open.
2. **Unload safety:** refuse `close` while handles or loans are live (needs a
   generation counter), or document a strict "drop everything first" rule?
3. **Verification:** should the loader optionally check a content hash or
   signature declared by the build graph before `dlopen`?
4. **Windows:** unify `packages/win32` `LoadLibraryA` behind `std.os.dl` (same
   error set and handle type), or keep the platform package explicit?
5. **Static archives:** should `build.ara` also produce `.a`/`.lib` outputs with
   the same descriptor convention, for statically linked plugins?

## Non-goals

Runtime loading of Ara modules, interpretation, hot reload, state migration, and
cross-version ABI compatibility beyond explicit descriptor versions.
