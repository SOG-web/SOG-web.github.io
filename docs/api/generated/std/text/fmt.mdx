---
title: "std.text.fmt"
description: "Generated API reference for std.text.fmt."
sidebar:
  label: "std.text.fmt"
---

# API Reference: `std.text.fmt`

Source: `text/fmt.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Byte formatting into fixed buffers and BytesBuilder.

Writes ASCII for integers, bools, and raw bytes. `formatPattern` substitutes
`{0}`, `{1}`, ... placeholders from a slice of byte-string arguments.

## Where `{}` lives (OLA-1720)

This module is the low-level byte engine: it consumes already-parsed
specifiers and already-boxed argument values, and it is what
`std.text.template` lowers to. It deliberately does **not** carry a second
template parser or a second slot counter — a `{}` placeholder whose
arguments are typed values (rather than pre-stringified byte slices) is
served by `std.text.template`, which parses the template once at compile
time, checks the placeholders against the argument type, and executes a
`@formatPlan` blob. `print("{}", (value,))` is `std.io.printf`'s call into
that engine; the two never scan the same template twice.

---

## Structs

### `const Formatter = struct`

Engine-internal typed argument. Prefer `text.template.Arg`.
The type is visible so `text.template` can name it; constructors are not
public — use `engineArg` / the template API.


**Fields:**

- `kind`
- `s_val`
- `i_val`
- `u_val`
- `f_val`
- `b_val`

**Methods:**

- `fn string(...)`
- `fn int(...)`
- `fn uint(...)`
- `fn float(...)`
- `fn boolean(...)`

### `const FormatSpec = struct`

Legacy pre-breadth spec (`base`, `uppercase`, `width`, `zero_pad`,
`precision`). Kept so existing callers keep compiling; new code uses
`FormatSpecifier` / `FormatOptions`, which add fill, alignment, sign,
alternate form, type bytes, and dynamic width/precision.


**Fields:**

- `base`
- `uppercase`
- `width`
- `zero_pad`
- `precision`

### `const FormatOptions = struct`

Rendering options shared by the integer and float helpers.

Zero padding is represented as data, not a flag: `0` in a spec sets
`fill = '0'` with right alignment, exactly as the grammar spells it.


**Fields:**

- `width`
- `precision`
- `alignment`
- `fill`
- `alternate`
- `sign`

### `const BuilderSink = struct`

**Fields:**

- `builder`

### `const FixedSink = struct`

**Fields:**

- `dest`
- `pos`

### `const WriterSink = struct`

**Fields:**

- `writer`

### `const CountingSink = struct`

**Fields:**

- `inner`
- `count`

### `const FormatSpecifier = struct`

Resolved `[fill][align][sign][#][0][width][.precision][type]` data consumed
by `formatValue`. `kind` is `0` when no type byte was given.


**Fields:**

- `fill`
- `alignment`
- `sign`
- `alternate`
- `width`
- `precision`
- `kind`

### `const ParsedSpecifier = struct`

**Fields:**

- `spec`
- `dynamic_width`
- `dynamic_precision`
- `end`

### `const ParsedSpec = struct`

Parsed spec body plus the dynamic `*` flags, for callers (the template
engine) that resolve dynamic width/precision from their own argument list.


**Fields:**

- `spec`
- `dynamic_width`
- `dynamic_precision`

## Traits & Interfaces

### `const Sink = interface`

## Functions

### `fn writeBytes(`dest, src`)`

### `fn writeU64(`dest, value`)`

### `fn writeBool(`dest, value`)`

### `fn writeF64(`dest, value`)`

### `fn appendLabeledU64(`dest, label, value`)`

### `fn digitValue(`c`)`

### `fn appendByte(`dest, value`)`

### `fn formatPattern(`dest, pattern, args`)`

### `fn formatPatternBuf(`dest, pattern, args`)`

Same as `formatPattern` but into a fixed buffer. Returns bytes written.


### `fn printPattern(`console, pattern, args`)`

Format `pattern` with `args` and print to `console`.


### `fn eprintPattern(`console, pattern, args`)`

Format `pattern` with `args` and print to stderr via `console`.


### `fn labeledU64(`dest, label, value`)`

Format `label=value\n` into `dest`. Returns bytes written, or `null` if
`dest` is too small.


### `fn cloneBytes(`allocator, s`)`

### `fn engineArg(`kind, s, i, u, f, b`)`

Build an engine argument from template parts. The `Formatter`
type itself is no longer part of the public surface.


### `fn emitByte(`sink, value`)`

### `fn emitFill(`sink, value, count`)`

### `fn paddingOf(`text_len, options`)`

### `fn emitPaddedText(`sink, text, options`)`

Emit `text` padded to `options.width` with `options.fill` and
`options.alignment`. With `fill = '0'` and right alignment a leading
`+`/`-`/space sign stays in front of the zero padding, as `printf` does.


### `fn digitAscii(`digit, uppercase`)`

### `fn renderMagnitude(`dest, value, base, uppercase`)`

Render `value` in `base` (2..36) into `dest`, lowercase unless `uppercase`.
Returns the length, or `null` when `dest` is too small or `base` is invalid.


### `fn signByte(`negative, sign`)`

### `fn basePrefix(`base, uppercase, alternate`)`

### `fn emitIntegerCore(`sink, sign, prefix, zero_digits, digits`)`

### `fn emitInteger(`sink, negative, magnitude, base, case, options`)`

### `fn formatInt(`dest, value, base, case, options`)`

Render signed `value` in `base` with the full spec surface. Returns bytes
written, or `null` when `dest` is too small or `base` is outside `2..36`.


### `fn formatIntTo(`sink, value, base, case, options`)`

### `fn formatUint(`dest, value, base, case, options`)`

Render unsigned `value` in `base` with the full spec surface. Returns
bytes written, or `null` when `dest` is too small or `base` is invalid.


### `fn clampPrecision(`precision`)`

### `fn looksSpecialFloat(`text`)`

### `fn renderFloat(`dest, value, format, precision, alternate`)`

Render `value` with `format` (`f` = 102, `e`/`E` = 101/69, `g` = 103) into
`dest`. `alternate` appends a decimal point when the fixed/compact text has
none (NaN and Inf are left alone). Returns the length, or `null` when
`dest` is too small.


### `fn formatFloatTo(`sink, value, precision, format, options`)`

### `fn formatFloatDecimal(`dest, value, precision, options`)`

Render `value` in fixed (`f`) notation with `precision` fractional digits
(default 6). Returns bytes written, or `null` when `dest` is too small.


### `fn formatFloatScientific(`dest, value, precision, uppercase, options`)`

Render `value` in scientific notation; `uppercase` selects `E`.


### `fn formatFloatGeneral(`dest, value, precision, options`)`

Render `value` with `g`: fixed notation with trailing fractional zeros
removed. Unlike C `%g` this never switches to exponent notation for large
magnitudes; `formatFloatScientific` covers that case.


### `fn defaultSpecifier(``)`

### `fn isAlignByte(`c`)`

### `fn alignmentOf(`c`)`

### `fn isTypeByte(`c`)`

### `fn parseSpecifier(`pattern, start`)`

Parse one spec body (the text after `:`). Tolerant: unknown trailing bytes
are left for the caller, so malformed fields degrade to literals instead of
aborting the whole format.


### `fn intValueOf(`arg`)`

### `fn magnitudeOf(`v`)`

Magnitude of `v` as a `usize`, capped so a bogus dynamic width cannot drive
unbounded output.


### `fn baseOf(`kind`)`

### `fn caseOf(`kind`)`

### `fn optionsOf(`spec`)`

### `fn formatEngineValue(`sink, arg, spec`)`

Format one `arg` with `spec` into `sink`. Type bytes: `d` decimal, `b`
binary, `o` octal, `x`/`X` hex, `e`/`E` scientific, `g` compact, `f`
fixed, `s` string, `c` byte char, `p` address-ish hex (the numeric value
for int/uint args, the byte-data address for string args).


### `fn formatValue(`sink, arg, spec`)`

### `fn formatInner(`sink, pattern, args`)`

The positional-argument walk shared by every string form.

A `*` width or precision consumes the next positional argument (an `int` or
`uint` `Formatter`): a negative width selects left alignment, a negative
precision restores the type default. Explicit `{2:...}` indices do not
advance the automatic argument cursor.


### `fn formatToSink(`sink, pattern, args`)`

Run the spec engine over `pattern`, writing every rendered field to `sink`.
Returns the number of bytes written.


### `fn parseSpec(`spec`)`

Parse one spec body (the text after `:` in a placeholder).


### `fn formatWithSpec(`sink, arg, spec`)`

Render one `arg` with the spec body `spec` (the text after `:` in a
placeholder, without the colon). Used by the template engine, which parses
the surrounding template itself. Dynamic `*` width/precision resolve to the
spec defaults here; the template engine consumes those arguments.


### `fn specIsDynamic(`spec`)`

True when the spec body contains a dynamic `*` width or precision, so the
template engine knows whether to consume the next positional argument.


### `fn formatAlloc(`allocator, pattern, args`)`

Format `pattern` with `args` into a freshly allocated buffer. Caller owns
the result; free it with `allocator.rawFree(result.ptr, 1)` (or
`allocator.free(u8, result)` when the type round-trips).


### `fn allocPrint(`allocator, args`)`

Allocating format in the Zig `allocPrint` shape. `fmt` must be comptime
known; use `formatAlloc` for a runtime pattern. Caller owns the result.


### `fn bufPrint(`dest, pattern, args`)`

Fixed-buffer format: returns bytes written, or `null` when `dest` is too
small.


### `fn format(`writer, pattern, args`)`

Stream format through any `io.Writer`; returns bytes written.


## Enums

### `const FormatterKind = enum`

- `.string`
- `.int`
- `.uint`
- `.float`
- `.boolean`

### `const Alignment = enum`

- `.left`
- `.center`
- `.right`

### `const Case = enum`

- `.lower`
- `.upper`

### `const Sign = enum`

- `.none`
- `.plus`
- `.space`

