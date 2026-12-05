---
title: Meta & build APIs
description: std.meta — the typed build graph for build.ara, SemVer versions and ranges, a small flag parser, identifier scanning, and enum decoding by name.
sidebar:
  label: Meta & build
  icon: braces
  order: 16
---

`std.meta` holds helpers for build scripts and for tools that read text about
programs: version numbers, command-line flags, and the build graph a `build.ara`
file produces. It is not a serialization layer for application data.

## When to reach for it

| You need | Use |
| --- | --- |
| Describe how a package is built (modules, C modules, executables, tests) | `std.meta.build` in `build.ara` |
| Compare or match version numbers such as `1.2.3-alpha.1` or `^1.2` | `std.meta.semver` |
| Parse `--name=value` flags in a small tool | `std.meta.flag` |
| Count or find identifiers in source text | `std.meta.lex` |
| Turn a name or a number from a wire format into an enum value | `std.meta.enums` |
| A full command-line framework with subcommands | [`std.cli`](/docs/api/std/cli) |

## Import

```ara
const build_api = @import("std.meta.build");
const enums = @import("std.meta.enums");
const flag = @import("std.meta.flag");
const lex = @import("std.meta.lex");
const semver = @import("std.meta.semver");
```

Bind the build module under a name other than `build`. The runner that executes a
`build.ara` already defines a function called `build`, so `const build = ...`
would clash with it.

## A first example

This program parses two versions, orders them, and checks one against a range.
It exits with `0` when every check holds.

```ara
const semver = @import("std.meta.semver");

fn main() u8 {
    const a = semver.parse("1.2.3-alpha.1") catch return 1;
    const b = semver.parse("1.2.3") catch return 2;

    // A prerelease sorts before the release it leads up to.
    if (!semver.lessThan(a, b)) return 3;

    const range = semver.parseRange("^1.2") catch return 4;
    if (!semver.satisfies(b, range)) return 5;
    return 0;
}
```

A *semantic version* has three numbers, `major.minor.patch`, an optional
prerelease tag after `-`, and optional build metadata after `+`. Build metadata
is kept but never affects ordering.

## Key types and functions

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `semver.parse(text)` | Read `major.minor.patch[-pre][+build]` into a `Version` | `ParseError.Invalid` | no; `pre_release` and `build` borrow `text` |
| `semver.tryParse(text)` | Same, returning `?Version` | `null` on bad input | no |
| `semver.compare(a, b)` | Precedence as `i32` (negative, zero, positive) | no | no |
| `semver.eql`, `lessThan`, `greaterThan` | Precedence comparisons | no | no |
| `semver.parseRange(text)` | Build a `Range` from `^`, `~`, `>=`, `>`, `<=`, `<`, `=`, `*`, and comma-joined parts | `ParseError.Invalid` | no; keeps `text`, which must outlive the range |
| `semver.satisfies(version, range)` | Does the version meet every comparator | no | no |
| `flag.newSet(program)` | An empty `FlagSet` (at most 16 flags) | no | no |
| `flag.defBool`, `defString`, `defInt` | Declare a flag with a default and help text | no (extra flags past 16 are ignored) | no |
| `flag.parse(set, args, positionals)` | Read flags, store leftovers, return how many leftovers | `ParseError`: `UnknownFlag`, `MissingValue`, `InvalidValue`, `Help` | no |
| `flag.boolValue`, `stringValue`, `intValue` | Read a flag after parsing | no (unknown name gives `false`, `""`, `0`) | no |
| `flag.writeHelp(set, dest)` | Write a usage listing into your buffer | `null` if too small | no |
| `lex.isIdentStart`, `isIdentContinue`, `isSpace`, `skipSpace` | Character classes and whitespace skipping | no | no |
| `lex.nextIdentEnd(source, index)` | End of the identifier that starts at `index` | `null` if none starts there | no |
| `lex.countIdents(source)` | Count identifiers, skipping `//` comments and quoted text | no | no |
| `enums.enumFromName(E, name)` | Enum case with that exact name | `null` if unknown | no |
| `enums.enumFromInt(E, tag)` | Enum case with that tag | `null` if out of range | no |
| `build_api.Build` | The typed build graph (see below) | `BuildError` | the graph owns its nodes |

## Common patterns

### Decode an enum from text or a number

Formats such as JSON store an enum as its case name or its numeric tag. These
helpers walk the enum's cases and return `null` for anything unknown. They are
for decoding values, not for creating new types.

```ara
const enums = @import("std.meta.enums");

const State = enum {
    idle,
    running,
    stopped,
};

fn main() u8 {
    const running = enums.enumFromName(State, "running") orelse return 1;
    if (running != .running) return 2;
    if (enums.enumFromInt(State, 99) != null) return 3;
    return 0;
}
```

`enumFromName` compares the bytes exactly, so case matters. The compiler
builtin `@enumFromInt` is still the right tool when the result type is already
known from context.

### Parse flags

`std.meta.flag` is deliberately small: only `--long` flags, no short options, no
subcommands, and at most 16 flags in a set. A bool flag is `--verbose` or
`--verbose=false`. String and int flags take `--count=3` or `--count 3`. A
bare `--` ends flag parsing, and `--help` makes `parse` return `error.Help`.

```ara
const flag = @import("std.meta.flag");

fn main() u8 {
    var set = flag.newSet("tool");
    flag.defBool(&set, "verbose", false, "print more");
    flag.defInt(&set, "count", 1, "how many");

    var args: [3][]const u8 = ["--verbose", "--count=3", "input.txt"];
    var rest: [4][]const u8 = ["", "", "", ""];
    const n = flag.parse(&set, args[0..], rest[0..]) catch return 1;

    if (n != 1) return 2;
    if (!flag.boolValue(&set, "verbose")) return 3;
    if (flag.intValue(&set, "count") != 3) return 4;
    return 0;
}
```

### Describe a build in `build.ara`

A `build.ara` file declares a public `build` function. The configure runner
calls it, then calls `finalize` to validate the graph and `encode` to produce the
bytes the compiler's make step reads. Neither writes a file: the runner decides
where the result goes. Everything you declare returns a typed handle, and passing
a handle from one `Build` to another is rejected with `ForeignHandle`.

```ara
const build_api = @import("std.meta.build");

const Build = build_api.Build;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("main.ara") });
    const util = try b.addCModule(.{
        .name = "util",
        .headers = [b.path("util.h")],
        .sources = [b.path("util.c")],
    });
    try b.addCModuleImport(.{ .module = root, .c_module = util });
    try b.exportModule("$root", root);
}
```

The main `Build` methods are grouped below. Every path argument is a typed
`Path` made by `b.path`, `workspacePath`, `dependencyPath`, `declaredInput`,
`outputPath`, `cachePath`, or `systemPath`; there is no plain-string path form.

| Group | Methods |
| --- | --- |
| Context | `Build.new`, `package`, `workspace`, `host`, `target`, `profile`, `features`, `rawOptions`, `dependency`, `buildDependency` |
| Modules | `addModule`, `addCModule`, `addCModuleImport`, `addModuleDep` |
| Artifacts | `addExecutable`, `add_shared_library`, `add_artifact_dependency`, `addTest` |
| Steps and tools | `addSystemTool`, `addDependencyTool`, `addSystemCommand`, `addCustomStep`, `runCustomStep`, `addGlob` |
| Sharing | `exportModule`, `exportArtifact`, `exportResource`, `importExport` |
| Options | `optionBool`, `optionInt`, `optionString`, `optionPath`, `optionTarget`, `optionProfile`, `optionList` |
| Finish | `finalize`, `encode` |

`BuildError` includes `OutOfMemory` plus the graph errors: duplicate or unknown
modules, artifacts, tests, options, steps, and tools; `InvalidPath`;
`CyclicModuleDependency`; `NoExecutable`; and `GraphFinalized`. After
`finalize`, the graph cannot change.

## Pitfalls

- **`Range` borrows its text.** `parseRange` keeps the string you gave it, and
  prerelease slices point into it. Keep that string alive while you use the
  range.
- **A prerelease only matches a range that names one.** `^1.2.0` does not admit
  `1.3.0-beta`, while `>=1.3.0-alpha` does.
- **Build metadata is ignored when comparing.** `1.0.0+a` and `1.0.0+b` are equal
  in order.
- **A range holds at most 8 comparators**, and a flag set at most 16 flags.
- **`flag` has no short flags and no subcommands.** For those, use
  [`std.cli`](/docs/api/std/cli).
- **`lex` is not a language lexer.** It finds identifiers and skips `//` comments
  and quotes. It has no token type and does not handle escapes inside strings.
- **Name the enum type.** `enumFromName(State, "idle")` needs the `State`
  argument; it is not inferred.

## Status

<Status id="std.core" />

The build graph is also covered by <Status id="tooling.build" />.

## Full API

[std.meta](/docs/api/generated/std/meta), with the leaves
[build](/docs/api/generated/std/meta/build),
[enums](/docs/api/generated/std/meta/enums),
[flag](/docs/api/generated/std/meta/flag),
[lex](/docs/api/generated/std/meta/lex), and
[semver](/docs/api/generated/std/meta/semver).

For compression, datatypes, pools, randomness, and the event bus, see
[Tooling](/docs/api/std/tooling).
