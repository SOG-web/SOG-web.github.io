---
title: "std.text.template"
description: "Generated API reference for std.text.template."
sidebar:
  label: "std.text.template"
---

# API Reference: `std.text.template`

Source: `text/template.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

The comptime template engine.

One template string; the destination entry point selects the sink. A
placeholder is `{`, an optional name or index, an optional `:spec`, `}`;
`{{` and `}}` are literal braces. The spec body is exactly the grammar the
low-level `text.fmt` engine already implements (fill, align, sign, `#`,
zero pad, width, precision, the type bytes `b c d e E f g o p s x X`, and
dynamic `*` width/precision).

```ara
var args: [1]template.Arg = [template.named("x", template.int(3))];
const n = template.formatBuf(buf[0..], "x = {x}", args[0..]);
```

## Compile-time checking

`validate(tpl, Args)` asks the compiler to parse the template and check its
placeholders against the argument struct, so unknown/unused/arity/spec
mismatches are compile errors (`A3043`) with a span on the placeholder.
Typed `format` /
`formatAllocTyped` / `formatWriterTyped` also lower through `@formatPlan`
so a static template executes a bytecode plan without rescanning the
source string at runtime. The runtime `Arg`-slice entry points
remain for templates that are not compile-time literals and report the
same conditions as `template.Error`.

## Typed anonymous-struct entry points

`format` / `formatAllocTyped` / `formatWriterTyped` take a `.{ .field = value }`
(or any struct) argument record. Placeholders bind by name or position,
compile-time `validate` rejects unknown/unused fields, and each value
renders through reflection (`text.render`) — scalars still honor the
existing spec grammar via the low-level engine. The `Arg`-slice entry
points remain for runtime-built argument lists.

## Positional tuple arguments (OLA-1720)

The same three entry points also take a positional **tuple** — `(a, b, c)`,
`(a,)` for exactly one argument, `()` for a placeholder-free template — which
is the spelling behind `print("{}", (value,))`:

```ara
const template = @import("std.text.template");
const printf = @import("std.io.printf");
const ip: u32 = 12345;
const up: bool = true;
printf.print("ip = {} up={}\n", (ip, up));   // "ip = 12345 up=true"
```

A tuple argument is one type through the *same* view a struct record is:
`reflect.fields` synthesizes one descriptor per element named `"0" .. "N-1"`
carrying the element's layout, `@field(args, "0")` lowers to the tuple's own
index place, and `validate` checks arity, index, and spec against that view.
A `{}` therefore binds the Nth element in order, an out-of-range `{N}` and a
named placeholder on a tuple are compile errors, and one implementation
covers both. The packed loop below is the only place that walks the argument
list — it is not duplicated per argument shape.

## Hygienic interpolation

Pass `@captureTemplate(tpl)` as the argument struct to capture named
placeholders from the lexical scope at the call site:

```ara
template.format(buf[0..], "x = {x}", @captureTemplate("x = {x}"));
```

That call lowers to the same code as `format(buf, "x = {x}", .{ .x = x })`.
A missing or positional placeholder is `A3043` with a span on the
placeholder; a captured `Secret` / `@(secret)` value still redacts.
The `@captureTemplate` spelling is the opt-in so capture is
visible at the call site.

The compiler folds a dynamic-free template to a rodata constant through
`renderStatic` (`@renderStaticTemplate`); folding a template whose parts
are all comptime-known end-to-end remains gated on the comptime
interpreter's dynamic-call limits.

---

## Structs

### `const Value = struct`

A typed template argument. The struct shape mirrors the
engine-internal formatter argument (rather than a tagged union) because a
tagged union with a slice payload currently trips the LLVM backend.


**Fields:**

- `kind`
- `s`
- `i`
- `u`
- `f`
- `b`

### `const Arg = struct`

A named template argument. A name of `""` marks an argument that can only
be reached positionally.


**Fields:**

- `name`
- `value`

### `const CountSink = struct`

A sink that forwards to `inner` and counts the bytes written.


**Fields:**

- `inner`
- `count`

### `const FixedSink = struct`

**Fields:**

- `dest`
- `pos`

### `const BuilderSink = struct`

**Fields:**

- `builder`

### `const WriterSink = struct`

**Fields:**

- `writer`

## Functions

### `fn make(`kind, s, i, u, f, b`)`

### `fn named(`name, value`)`

### `fn positional(`value`)`

### `fn string(`value`)`

### `fn int(`value`)`

### `fn uint(`value`)`

### `fn float(`value`)`

### `fn boolean(`value`)`

### `fn isDigit(`c`)`

### `fn isNameByte(`c`)`

### `fn allDigits(`text`)`

### `fn parseIndex(`text`)`

### `fn validate(``)`

Validate `tpl` against the field set of the argument struct `Args` at
compile time. The compiler parses the template, so an unknown field, a
positional placeholder out of range, an unused field, a malformed brace,
or a spec/type mismatch is a compile error whose primary span sits on the
placeholder and whose secondary span points at the argument.

```ara
const Request = struct { method: []const u8, status: u64 };
template.validate("{method} {status}", Request);
```


### `fn renderStatic(``)`

Fold a dynamic-free (placeholder-less) template literal into a `[]const u8`
rodata constant at compile time. `{{`/`}}` unescape to a single brace; a
template that still has a real `{name}`/`{}`/`{0}` placeholder is a compile
error, because it is not dynamic-free. This is the compile-time counterpart
of the runtime engine's dynamic-free path (which already avoids allocating):
the whole call collapses to a constant, so a static message costs nothing at
runtime.

```ara
const banner = template.renderStatic("welcome {{beta}}"); // "welcome {beta}"
```


### `fn findNamed(`args, name`)`

### `fn renderArg(`sink, arg, spec, dyn_width, dyn_precision`)`

Render `arg` into `sink` with `spec` and any resolved dynamic `*`
width/precision. Applying the dynamic values here is what makes `{:*}` and
`{:*.*f}` behave exactly like the low-level pattern engine.


### `fn renderArgSpec(`sink, arg, spec, dyn_width, dyn_precision`)`

### `fn araba_fmt_runtime_scan_marker(``)`

### `fn planReadU16(`plan, at`)`

### `fn planReadU32(`plan, at`)`

### `fn planReadI32(`plan, at`)`

### `fn alignmentFromPlan(`code`)`

### `fn signFromPlan(`code`)`

### `fn executePlan(`sink, plan, args`)`

Execute a compile-time `@formatPlan(tpl)` bytecode blob. Does not scan the
original template for braces; literals and pre-parsed specs come from the
plan, so the scan is skipped at runtime.


### `fn toFormatter(`arg`)`

### `fn magnitudeOf(`v`)`

Magnitude of `v` as a `usize`, capped so a bogus dynamic width cannot drive
unbounded output.


### `fn intOf(`arg`)`

The integer value of a dynamic width/precision argument, if it is an
integer.


### `fn formatToSink(`sink, tpl, args`)`

Render `tpl` into `sink`. Returns the number of bytes written.

Named placeholders bind by `Arg.name`; `{}` binds the next positional
argument; `{N}` binds argument `N`. `{{`/`}}` are literal braces.

This is the **runtime** scanner path for Arg-slice callers whose template
is not a compile-time literal. Typed `format` / `formatAllocTyped` /
`formatWriterTyped` use `@formatPlan` + `executePlan` instead so a static
template never re-parses here.


### `fn formatBuf(`dest, tpl, args`)`

Format `tpl` into `dest`; returns bytes written, or `null` when `dest` is
too small or the template is invalid.


### `fn formatAlloc(`allocator_ptr, tpl, args`)`

Format `tpl` into a fresh allocation; caller owns the result.


### `fn formatWriter(`writer, tpl, args`)`

Format `tpl` through any `io.Writer`; returns bytes written.


### `fn packArg(`name, value, scratch, scratch_at`)`

Pack a typed field into a template `Arg`. Scalars keep their engine kind so
specs (`{status:>4}`, `{:x}`, …) still apply; aggregates and secrets render
through reflection into `scratch` (redaction stays a property of the value).


### `fn formatPacked(`dest, plan, args`)`

### `fn formatAllocPacked(`allocator_ptr, plan, args`)`

### `fn formatWriterPacked(`writer, plan, args`)`

### `fn format(`dest, args`)`

Type-directed format into a stack buffer. `args` is an
anonymous struct literal (or any struct), or a positional tuple
`(a, b, c)` / `(a,)`; placeholders bind by name or position and render
through reflection.

`const n = template.format(buf[0..], "x = {x}", .{ .x = 3 });`
`const m = template.format(buf[0..], "x = {}", (3,));`
Hygienic form: `template.format(buf, tpl, @captureTemplate(tpl))`.

Returns `null` when `dest` cannot hold the whole message — a loud overflow
the caller must handle, never a silent truncation.

Validates at compile time and executes a `@formatPlan` bytecode
blob so the source template is not rescanned at runtime.


### `fn formatAllocTyped(`allocator_ptr, args`)`

Type-directed allocating format; caller owns the result.


### `fn formatWriterTyped(`writer, args`)`

Type-directed format through any `io.Writer`.


## Enums

### `const Kind = enum`

- `.string`
- `.integer`
- `.unsigned`
- `.float`
- `.boolean`

