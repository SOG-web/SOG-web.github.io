---
title: "std.cli.cli"
description: "Generated API reference for std.cli.cli."
sidebar:
  label: "std.cli.cli"
---

# API Reference: `std.cli.cli`

Source: `cli/cli.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Command-line parsing: named flags with short/long spellings, typed values
(bool / string / int), defaults, positionals, subcommands, a structured
usage error with a "did you mean" suggestion, and generated help text.

The module is pure Ara and has no globals: `Command` values are plain data
the caller assembles (struct literals or `newCommand`), and every parse
allocates its result through the allocator the caller passes in. Nothing
prints; `help` / `usage` / `formatUsageError` render into caller-owned
buffers and the caller decides where to write them.

## API contract

- Ownership: parsed flag/positional slices borrow argv; only occurrence
lists are allocated (`ParseOutcome.deinit`).
- Allocation: caller allocator only; no ambient allocator.
- Blocking / cancellation: pure CPU — no I/O, no cancellation points.
- Thread safety: parse results are same-thread unless the caller moves
owned lists under `Send` rules; the command description is
immutable data (`Sync`).
- Trust: none.

Accepted argument shapes (all three entry points share one parser):
- `parse(allocator, args)` for `[]const []const u8` token slices
(`[][]const u8`),
- `parseZ(allocator, args)` for NUL-terminated token slices
(`[]const [:0]const u8`),
- `parseArgv(allocator, argv)` for a full `runtime.process`-shaped argv
where `argv[0]` is the program name.

Every token borrowed from the argument slice stays borrowed: `Parsed`
stores `[]const u8` views, never copies, so the caller's argv must outlive
the `ParseOutcome`. Only the occurrence lists and the positionals slice are
allocated; `ParseOutcome.deinit` releases exactly those.

---

## Structs

### `const Flag = struct`

One named option. Build with `flagBool` / `flagString` / `flagInt` and the
`*Default` / `*List` variants, then tweak fields such as `required` in
place when needed. `name` is the long spelling (without `--`), `short` the
single-character spelling (without `-`); either may be empty.

Every occurrence of a flag is recorded in `Parsed.values` in command-line
order; the typed getters (`getBool` / `getString` / `getInt`) return the
last occurrence (or the default when absent), while `count`,
`getStringAt` / `getIntAt`, and `collectStrings` expose the earlier ones.


**Fields:**

- `name`
- `short`
- `kind`
- `description`
- `default_text`
- `default_int`
- `default_bool`
- `has_default`
- `collect`
- `required`

### `const Positional = struct`

One declared positional argument. Required positionals must be declared
before optional ones; `variadic` may only be set on the last declaration
and lets a single entry absorb every remaining token.


**Fields:**

- `name`
- `description`
- `required`
- `variadic`

### `const Command = struct`

A command definition: name, description, flags, positionals, optional
subcommands, and the callback `execute` runs on the resolved command.

`run` receives the resolved `Command` and the `Parsed` result; its return
value is the process exit code. `version` enables the built-in
`--version` flag when non-empty, on that command; subcommands carry their
own `version` (or none).


**Fields:**

- `name`
- `description`
- `version`
- `usage`
- `flags`
- `positionals`
- `subcommands`
- `run`

**Methods:**

- `fn find(...)`

  Every descendant command (depth-first) whose name is `name`.


### `const UsageError = struct`

Structured usage failure: machine-readable `kind` plus the offending
`token` / `flag_name` and an optional suggestion. All strings are borrowed
from the command definition or the argument slice.


**Fields:**

- `kind`
- `command`
- `token`
- `flag_name`
- `suggestion`
- `suggestion_short`
- `position`

### `const Value = struct`

One recorded flag occurrence. `text` is the raw token text (or the default
text for defaults returned by `getString`); `integer` and `boolean` hold
the parsed value for `Int` / `Bool` flags.


**Fields:**

- `flag`
- `text`
- `boolean`
- `integer`

### `const Parsed = struct`

Outcome of a successful parse (or of a usage failure, when `ok` is false).
The `Parsed` value always owns allocated occurrence/positional storage, so
`deinit` is safe and required in both cases.


**Fields:**

- `allocator`
- `root`
- `command`
- `program`
- `values`
- `positionals`
- `help`
- `version`
- `help_target`

**Methods:**

- `fn deinit(...)`

  Release the occurrence and positional lists. Always safe.

- `fn count(...)`

  Number of recorded occurrences of the flag named `name` (long or
  short spelling).

- `fn has(...)`

  True when the flag was provided at least once (defaults do not count).

- `fn last(...)`

  Last recorded occurrence of `name`, or the first occurrence for
  single-value flags (identical result); null when absent.

- `fn at(...)`

  Occurrence `ordinal` (0-based) of `name`, in command-line order.

- `fn getBool(...)`

  Last value of a `Bool` flag; the declared default (or false) when the
  flag is absent.

- `fn getString(...)`

  Last value of a `String` flag; the declared default when the flag is
  absent; null when there is no value and no default.

- `fn getInt(...)`

  Last value of an `Int` flag; the declared default when the flag is
  absent; null when there is no value and no default.

- `fn getStringAt(...)`

  `ordinal`-th value of a `String` flag (for repeated / collect flags).

- `fn getIntAt(...)`

  `ordinal`-th value of an `Int` flag (for repeated / collect flags).

- `fn collectStrings(...)`

  Copy every `String` value of `name` into `out` in command-line order.
  Returns the total number of occurrences, which may exceed `out.len`
  (callers must reject truncation to keep the count observable).

- `fn positional(...)`

  Positional token `index`, in command-line order. Values from before a
  subcommand name are included.

- `fn positionalCount(...)`

  Number of positional tokens captured by the parse.


### `const ParseOutcome = struct`

Parse result envelope: exactly one of "parsed ok" or "usage error".


**Fields:**

- `ok`
- `parsed`
- `usage`

**Methods:**

- `fn deinit(...)`

  Release the parsed occurrence/positional storage (valid in both the
  success and failure cases).

- `fn usageError(...)`

  The usage error when `ok` is false, null otherwise.


### `const Step = struct`

**Fields:**

- `ok`
- `next`
- `usage`

### `const TokenSplit = struct`

**Fields:**

- `long`
- `name`
- `value`

### `const Suggestion = struct`

**Fields:**

- `name`
- `short`
- `distance`

### `const Text = struct`

Bounded text builder over a caller buffer. Overflow flips `ok` to false;
renderers return null when that happened.


**Fields:**

- `dest`
- `length`
- `ok`

**Methods:**

- `fn init(...)`
- `fn write(...)`
- `fn writeByte(...)`
- `fn spaces(...)`

## Functions

### `fn newCommand(`name, description`)`

Build a command with no flags, positionals, or subcommands.


### `fn flagBool(`name, short, description`)`

Declare a boolean flag.

`name` is the long spelling without `--`, `short` the single-character
spelling without `-` (either may be empty), and `description` is shown by
`help`. A boolean flag consumes no value: its presence means true, and
`getBool` returns it (default false unless `flagBoolDefault`).


### `fn flagBoolDefault(`name, short, description, value`)`

Boolean flag with an explicit default returned by `getBool` when the flag is
absent.


### `fn flagString(`name, short, description`)`

Declare a string flag, accepted as `--name=value` or `--name value`.


### `fn flagStringDefault(`name, short, description, value`)`

String flag with a default returned by `getString` when the flag is absent.


### `fn flagStringList(`name, short, description`)`

String flag intended to be repeated. `getString` returns the last occurrence;
`collectStrings` (or `count` + `getStringAt`) exposes every one.


### `fn flagInt(`name, short, description`)`

Declare an integer flag parsed with `strconv.parseI64`; a non-numeric value
is a `ParseOutcome` usage error, not a panic.


### `fn flagIntDefault(`name, short, description, value`)`

Integer flag with a default returned by `getInt` when the flag is absent.


### `fn flagIntList(`name, short, description`)`

Integer flag intended to be repeated; `getInt` returns the last occurrence
and `getIntAt`/`count` expose the rest.


### `fn required(`definition`)`

Mark `definition` as required (a missing occurrence is `MissingFlag`).


### `fn positional(`name, description`)`

Declare a required positional argument. Required positionals must be
declared before optional ones.


### `fn optionalPositional(`name, description`)`

Declare an optional positional argument (it may be absent).


### `fn variadicPositional(`name, description`)`

Declare a variadic positional that absorbs every remaining token; it may only
be the last positional declaration.


### `fn execute(`parsed`)`

Run the resolved command callback. Help and version requests do not invoke
it; commands without a callback return 0.


### `fn parse(`self, allocator, args`)`

Parse `args` (`[][]const u8`-shaped: a mutable slice coerces) with no
program name. Flags and positionals may be interleaved; `--` terminates
flag parsing; a token matching a subcommand name descends into that
subcommand and later tokens are parsed against it.


### `fn parseZ(`self, allocator, args`)`

Parse NUL-terminated `args` (`[]const [:0]const u8`) with no program name —
the shape `runtime.process.arg(i)` returns.


### `fn parseArgv(`self, allocator, argv`)`

Parse a full argv: `argv[0]` is the program name, kept in
`Parsed.program` and skipped for parsing. Accepts the exact type
`runtime.process.arg(i)` returns.


### `fn parseTokens(`self, allocator, program, tokens`)`

### `fn okOutcome(`parsed`)`

### `fn noUsageError(``)`

### `fn applyFlag(`parsed, command, tokens, index`)`

### `fn okStep(`next`)`

### `fn failedStep(`usage`)`

### `fn missingValueStep(`command, token, definition, index`)`

### `fn unknownFlagError(`command, token, index`)`

### `fn requiredFlagError(`parsed, command`)`

### `fn requiredPositionalError(`parsed, command`)`

### `fn isFlagToken(`token`)`

### `fn splitFlagToken(`token`)`

### `fn findFlag(`command, name, long`)`

### `fn findSubcommand(`command, token`)`

### `fn valueMatchesName(`value, name`)`

### `fn findFlagDecl(`parsed, name`)`

### `fn parseBoolText(`text`)`

### `fn boolText(`value`)`

### `fn toView(`allocator, args`)`

### `fn freeView(`allocator, view`)`

### `fn suggestFlag(`command, name, long`)`

Closest declared or built-in flag to `name`, or null when nothing is close
(edit distance <= 2 for long spellings, <= 1 for single-character shorts,
or one spelling is a prefix of the other).


### `fn matchScore(`name, candidate, limit`)`

0 when `name` and `candidate` are unrelated; otherwise a positive score
(lower is closer). Prefix matches score 1, edit distance scores d + 1 so
the result stays non-zero and comparable.


### `fn editDistance(`a, b`)`

Levenshtein distance over the first 64 bytes of each spelling, computed
with two fixed-size rows so no allocation is needed.


### `fn flagLeftColumn(`definition, dest`)`

### `fn positionalLeftColumn(`definition, dest`)`

### `fn usage(`command, dest`)`

The usage expression for `command`: `tool [flags] <input> [rest...]
[command]`, or the command's `usage` override when set.


### `fn help(`command, dest`)`

Full help text: description, `Usage:` line, aligned positional table,
aligned flag table (built-in `-h, --help` / `--version` included), and the
subcommand list. Always null-terminated-free; returns bytes written, or
null when `dest` is too small.


### `fn helpFor(`command, target, dest`)`

Help for `target` (searched among the command and its subcommands); the
command's own help when `target` is empty. Returns null when the buffer is
too small or `target` is unknown.


### `fn formatUsageError(`command, error_value, dest`)`

Render a structured usage error, followed by the command's usage line:

error: unknown flag '--vertbose'
did you mean '--verbose'?
Usage: tool [flags] <input>

Returns bytes written, or null when `dest` is too small.


### `fn writeFlagSpelling(`out, name`)`

### `fn writeAlignedText(`out, left, description, width`)`

## Enums

### `const FlagKind = enum`

- `.Bool`
- `.String`
- `.Int`

### `const UsageErrorKind = enum`

- `.UnknownFlag`
- `.MissingValue`
- `.InvalidValue`
- `.MissingFlag`
- `.MissingPositional`

