---
title: Command Line
description: std.cli — describe a program's flags, positionals, and subcommands as data, then parse argv into typed values and generated help.
sidebar:
  label: Command Line
  icon: terminal
  order: 12
---

`std.cli` turns the words after a program's name (`tool --verbose build -j 8 src`)
into typed values, and writes the `--help` text for you.

## When to reach for it

Use it for any program that takes flags, positional arguments, or subcommands.
If you only need a single argument, read it from the process arguments directly
(see [OS capabilities](/docs/api/std/os) and `runtime.process`).

`std.cli` has no reflection and no global state. You describe each flag by calling
a function, you put the descriptions in a `Command`, and you call `parse`. Nothing
is printed on its own: help and error messages are written into a buffer you
supply, and you decide where they go.

## Import

```ara
const cli = @import("std.cli.cli");
```

## A first example

This program defines a boolean flag `--verbose` (short form `-v`), parses one
argument list, and checks the result. It exits with `0` when every check holds.

```ara
const cli = @import("std.cli.cli");
const alloc = @import("std.mem.alloc");

fn main() u8 {
    const verbose = cli.flagBool("verbose", "v", "chatty output");
    const flags: [1]cli.Flag = [verbose];

    var command = cli.newCommand("tool", "example tool");
    command.flags = flags[0..];

    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    const args: [1][]const u8 = ["--verbose"];
    var outcome = cli.parse(&command, allocator, args[0..]) catch return 1;
    defer outcome.deinit();

    if (!outcome.ok) return 2;
    if (!outcome.parsed.getBool("verbose")) return 3;
    return 0;
}
```

The steps are always the same: build a `Command`, call `parse`, check
`outcome.ok`, then read values from `outcome.parsed`.

## Key types and functions

A *flag* is a named option such as `--output out.bin` or `-o out.bin`. A
*positional* is an argument identified by its place rather than a name. A
*subcommand* is a word that selects a nested command, as `build` does in
`cargo build`.

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `newCommand(name, description)` | An empty `Command`; assign `flags`, `positionals`, `subcommands`, `version`, `run` as needed | no | no |
| `flagBool`, `flagString`, `flagInt` | Declare a flag: `(name, short, description)`; either spelling may be `""` | no | no |
| `flagBoolDefault`, `flagStringDefault`, `flagIntDefault` | Same, with a default value | no | no |
| `flagStringList`, `flagIntList` | A flag that may repeat | no | no |
| `required(flag)` | Mark a flag required; a missing one is a usage error | no | no |
| `positional`, `optionalPositional`, `variadicPositional` | Declare a positional (required before optional; variadic last) | no | no |
| `Command.find(name)` | Look up a descendant subcommand | `null` if absent | no |
| `parse(command, allocator, args)` | Parse `[]const []const u8` tokens | yes, `alloc.AllocError` only | allocates the occurrence lists |
| `parseZ(command, allocator, args)` | Parse `[]const [:0]const u8` tokens | yes, allocation only | allocates |
| `parseArgv(command, allocator, argv)` | Like `parseZ`, but `argv[0]` is the program name | yes, allocation only | allocates |
| `ParseOutcome.deinit()` | Release the lists, on success and on failure | no | frees |
| `getBool`, `getString`, `getInt` | Typed read: the last occurrence, or the default | `getString`/`getInt` give `null` if absent | borrows from argv |
| `has`, `count`, `getStringAt`, `getIntAt`, `collectStrings` | Inspect repeated flags | no | borrows |
| `positional(index)`, `positionalCount()` | Read positional arguments | `null` if absent | borrows |
| `help`, `usage`, `helpFor`, `formatUsageError` | Render text into your buffer; return the length or `null` if the buffer is too small | `null` | writes to your buffer |
| `execute(parsed)` | Run the resolved command's `run` callback, or return `0` for help and version | no | no |

A usage problem is a *value*, not an error. A mistyped flag does not make `parse`
fail: it returns an outcome with `ok == false` and a `UsageError` in
`outcome.usage` (kinds `UnknownFlag`, `MissingValue`, `InvalidValue`,
`MissingFlag`, `MissingPositional`). Only running out of memory is an error.
`--` ends flag parsing; every later token is a positional.

## Common patterns

### Typed flags and positionals

```ara
const cli = @import("std.cli.cli");
const alloc = @import("std.mem.alloc");

fn main() u8 {
    const flags: [2]cli.Flag = [
        cli.flagBool("verbose", "v", "chatty output"),
        cli.flagIntDefault("jobs", "j", "parallel jobs", 4),
    ];
    const positionals: [1]cli.Positional = [cli.positional("input", "file to read")];

    var command = cli.newCommand("tool", "example tool");
    command.flags = flags[0..];
    command.positionals = positionals[0..];

    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    const args: [3][]const u8 = ["-j", "8", "notes.txt"];
    var outcome = cli.parse(&command, allocator, args[0..]) catch return 1;
    defer outcome.deinit();
    if (!outcome.ok) return 2;

    const jobs = outcome.parsed.getInt("jobs") orelse return 3;
    if (jobs != 8) return 4;
    if (outcome.parsed.getBool("verbose")) return 5;
    const input = outcome.parsed.positional(0) orelse return 6;
    if (input.len != 9) return 7;
    return 0;
}
```

`getInt` returns `?i64`. With a default and no occurrence it returns the default.

### Report a usage error

```ara
const cli = @import("std.cli.cli");
const alloc = @import("std.mem.alloc");

fn main() u8 {
    const flags: [1]cli.Flag = [cli.flagBool("verbose", "v", "chatty output")];
    var command = cli.newCommand("tool", "example tool");
    command.flags = flags[0..];

    var gpa = alloc.SmpAllocator {};
    const allocator = &gpa;

    const args: [1][]const u8 = ["--verbos"];
    var outcome = cli.parse(&command, allocator, args[0..]) catch return 1;
    defer outcome.deinit();
    if (outcome.ok) return 2;

    var message: [256]u8 = [0];
    const n = cli.formatUsageError(&command, &outcome.usage, message[0..]) orelse return 3;
    if (n == 0) return 4;
    // Write message[0..n] to stderr, then exit with a non-zero code.
    return 0;
}
```

An `UnknownFlag` error carries a "did you mean" suggestion when a declared flag is
close.

### Subcommands and help

Subcommands are `*const Command` values placed in `command.subcommands`. A token
that matches a subcommand name descends into it, and later tokens are parsed
against it. `--help`, `-h`, or the word `help` sets `parsed.help`. Render the text
with `cli.help(&command, buffer)`.

Give a command a `run` callback (`fn(*const Command, *const Parsed) u8`) and call
`cli.execute(&outcome.parsed)` to run whichever command the tokens selected. Its
return value is the exit code. Setting a non-empty `version` turns on the built-in
`--version` flag for that command.

### Parse the real program arguments

`parseArgv` takes the argument list in the shape `runtime.process` provides, with
`argv[0]` as the program name (kept in `parsed.program`). The `Parsed` result holds
views into that list, so the list must stay alive as long as the result.

## Pitfalls

- **Always call `outcome.deinit()`**, including when `outcome.ok` is false. The
  outcome owns the occurrence lists either way. See
  [Memory in Àrà](/docs/guide/memory).
- **Borrowed text.** `getString` and `positional` return slices into your
  original argument list. They are valid only while that list is alive. Copy a
  value if it must outlive `argv`.
- **Allocation is the only error.** Do not `catch` a bad command line:
  check `outcome.ok`. A missing required flag or an unparseable integer is a
  usage error value.
- **Order of positionals.** Declare required positionals before optional ones,
  and put a variadic positional last.
- **Nothing prints.** `help` and `formatUsageError` return the written length, or
  `null` when your buffer is too small. A `null` is not an empty string: enlarge
  the buffer.
- **Last occurrence wins.** `getString` and `getInt` return the last time a flag
  appeared. Use `collectStrings` or `getStringAt` for every occurrence.

## Status

<Status id="std.core" />

## Full API

[std.cli](/docs/api/generated/std/cli) and
[std.cli.cli](/docs/api/generated/std/cli/cli) list every declaration.
