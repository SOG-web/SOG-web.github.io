---
title: "Build scripts with build.ara"
description: "Declare executables, modules, C code, tests, options and generated files in a typed build.ara program, and learn when a package does not need one at all."
sidebar:
  label: build.ara
---

<ChapterHeader part="Build" minutes={10} status="tooling.build" />

Most packages never need a build script. `araba build` looks at the folders
you already have and builds what they describe. You write a `build.ara` when
you want something the folder layout cannot say: a C file compiled into your
program, a cross-compiled binary, a generated source file, or a custom option
set from the command line.

<Objectives>
  <li>tell when a package needs a `build.ara` and when it does not</li>
  <li>declare an executable and a module in `build.ara`</li>
  <li>add C code to a program</li>
  <li>control target, options and sandbox permissions for a step</li>
</Objectives>

## Start with the folder layout

Without a `build.ara`, `araba build` follows a fixed set of conventions:

<FileTree tree={`src
  lib.ara              # the default module, imported by the package name
  main.ara             # an executable named after the package
tests
  units.ara            # one test suite per file
examples
  hello
    main.ara           # one executable per example folder
benches
  speed.ara            # one benchmark executable per file`} />

```sh
araba build           # build the default executable into out/bin
araba build run       # build it and run it
araba build test      # run every test suite
```

Files whose names start with a dot are skipped. If two products end up with the
same name, the build fails and says which two they are, so names stay unique.

## Write a build.ara

A `build.ara` sits at the package root. It is an ordinary Ara program that
declares the products of the package. The trusted runner compiles it, calls
`pub fn build`, and stores the result. Your build code never writes cache files
itself.

```ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    _ = try b.addExecutable(.{ .name = "app", .root_module = root });
}
```

Two rules shape the top of the file:

- Bind the build API to a name other than `build`. The runner already defines a
  function called `build`, so `const build = ...` would collide with it.
- Name the root module `$root`. That is the conventional name for the package's root module.

When you use `build.ara`, it replaces the folder conventions completely. It does
not merge with them. Declare every product you need in the file.

## Read the package from build code

The build function receives a read-only view of the package. Ask it for facts
rather than hard-coding them:

| Call | Returns |
| --- | --- |
| `b.package()` | The package's name, version and metadata. |
| `b.workspace()` | The workspace this package belongs to. |
| `b.target()` | The target triple the build is for. |
| `b.profile()` | The profile, such as `debug`. |
| `b.features()` | The features selected for this build. |
| `b.dependency(alias)` | A handle to a dependency, by its alias. |

Build code can read this information, but it cannot change the package identity,
its dependencies or its features.

## Add a C module

Put C code into a program when you have a header and a source file you want to
compile with it. Declare the C module, then bind it to the module that imports
it:

```ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;
const Define = build_api.Define;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    const addon = try b.addCModule(.{
        .name = "addon",
        .headers = [b.path("addon.h")],
        .sources = [b.path("addon.c")],
        .defines = [Define { .name = "ANSWER", .value = "42" }],
    });
    try b.addCModuleImport(.{ .module = root, .c_module = addon, .name = "addon" });
    _ = try b.addExecutable(.{ .name = "app", .root_module = root });
}
```

The Ara source then imports the C module by the name you bound:

```ara
const addon = @import("addon");

pub fn main() u8 {
    return @truncate(u8, addon.answer());
}
```

The `.name` on `addCModuleImport` is the spelling your source uses in `@import`.
If you leave it out, the C module's own name is used.

<Program
  kind="fragment"
  file="build.ara"
  code={`const build_api = @import("std.meta.build");
const Build = build_api.Build;
const Define = build_api.Define;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    const addon = try b.addCModule(.{
        .name = "addon",
        .headers = [b.path("addon.h")],
        .sources = [b.path("addon.c")],
        .defines = [Define { .name = "ANSWER", .value = "42" }],
    });
    try b.addCModuleImport(.{ .module = root, .c_module = addon, .name = "addon" });
    _ = try b.addExecutable(.{ .name = "app", .root_module = root });
}`}
/>

## Cross-compile one product

Every executable can name its own target. The `--target` flag on the command
line wins over the name in the file, so one `build.ara` can produce a host tool
and a cross-compiled binary side by side:

```ara
_ = try b.addExecutable(.{ .name = "gen", .root_module = root });
_ = try b.addExecutable(.{ .name = "fw", .root_module = root, .target = "x86_64-linux-gnu" });
```

Cross-linked binaries use `zig cc -target` for the link step. Install `zig` on
your `PATH` first.

## Add tests as a suite

A test suite is a product too. Declare it with `addTest` and run it by name:

```ara
try b.addTest(.{ .name = "unit", .root = b.path("src/units.ara") });
```

```sh
araba build unit      # build and run only this suite
araba build test      # run every declared suite, in a fixed order
```

See [Testing with test blocks](/docs/build/testing) for how the test blocks
themselves are written.

## Take an option from the command line

Options replace string lookups. Declare one with a typed function, and the
value comes from `-D` on the command line or from the default:

```ara
const tracing = try b.optionBool(.{ .name = "tracing", .description = "Enable trace events", .default = false });
const mode = try b.optionInt(.{ .name = "mode", .description = "Mode selector", .default = 1, .min = 0, .max = 3 });
```

```sh
araba build -Dtracing=true -Dmode=2
araba build --list    # shows every artifact, test, step and option
```

An option name you did not declare is an error. So is a value outside the
bounds you set. `araba build --list` prints each option next to the line in
`build.ara` that declared it.

## Generate a file

A command step runs a program you declare, with the arguments, environment and
time limit you give it. It must list every file it produces. Use this for code
generation:

<Program
  kind="fragment"
  file="build.ara"
  code={`const build_api = @import("std.meta.build");
const Build = build_api.Build;
const Path = build_api.Path;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    _ = try b.addExecutable(.{ .name = "app", .root_module = root });

    // A declared tool: the shell, authorized explicitly.
    const shell = try b.addSystemTool(.{ .name = "shell", .path = b.systemPath("/bin/sh") });
    const generated: Path = .{ .category = .generated_file, .root_relative = "generated/table.ara" };
    _ = try b.addSystemCommand(.{
        .name = "generate",
        .tool = shell,
        .args = ["-c", "printf 'pub fn table() u8 { return 42; }\\n' > generated/table.ara"],
        .outputs = [generated],
        .timeout_ms = 30000,
    });
}`}
/>

```sh
araba build generate
```

A step is run by its name. A step that declares an output must produce it. If the
file is missing afterwards, the build fails and names the step and the line that
declared it. A program is never found through a `PATH` lookup: you declare it as
a tool, so the build can see exactly what runs. Another step that reads the
generated file runs after this one.

Use `araba build --graph` to see the tools, generated files and steps, and which
step produces each file.

## Set sandbox permissions

A step cannot reach the network, spawn programs, or read and write outside its
own folders unless you declare that it needs to. Declared permissions are denied
by default. A step that declares one is refused unless you pass `--allow-sandbox`:

| Permission | Lets the step |
| --- | --- |
| `read_any` | Read files anywhere. |
| `write_any` | Write files anywhere. |
| `network` | Open network connections. |
| `spawn` | Start other programs. |

```sh
araba build --allow-sandbox generate
```

The operating system enforces the sandbox. Linux uses Landlock, which limits file
and TCP access. macOS uses `sandbox-exec`. On any other host, a step that needs the
sandbox fails unless you pass `--allow-unsafe-build`. Steps run that way are not
cached.

<Recap>
- A package without a `build.ara` builds from its folders: `src/`, `tests/`, `examples/` and `benches/`.
- A `build.ara` exports `pub fn build(b: *Build) anyerror!void` and binds the build API under a name other than `build`.
- C code, cross targets, test suites and generated files are all declared in the same file.
- Options come from `-D` flags, and `araba build --list` shows everything the file declares.
- Steps run in a sandbox with no permissions. Grant one with its declaration and `--allow-sandbox`.
</Recap>

<NextUp prev="Packages & araba.aon" prevHref="/docs/build/packages" next="Testing" nextHref="/docs/build/testing" />
