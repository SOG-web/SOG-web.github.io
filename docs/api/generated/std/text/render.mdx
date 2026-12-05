---
title: "std.text.render"
description: "Generated API reference for std.text.render."
sidebar:
  label: "std.text.render"
---

# API Reference: `std.text.render`

Source: `text/render.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Reflection-derived default rendering and log-safe escaping for the
formatting/logging surfaces.

`render` writes a deterministic, address-free description of a value to a
`text.fmt` sink. A struct may override the default by implementing the
`Format` trait and passing the value through `renderFormat`; the escaping
helpers are shared by every log sink so a value can never forge a record.

## What the compiler intrinsics provide

Dispatch keys off the foldable `reflect.kind(T)` string, `reflect.signed(T)`
and `reflect.byte_slice(T)`; the active enum/union case comes from
`@tagName`/`@activeTag`, the payload from `@payload`, and a field's own type
from `@TypeOf`. Structs render as `Name { field: value, ... }`, enums and
error sets by their active case name, tagged unions as `Case: payload`,
optionals as `null` or the payload, and error unions by payload or
`error.<case>`. The walk recurses through a recursive generic call fed by a
dynamically named `@field`; `max_render_depth` bounds self-reference. An
explicit `impl Format for T` overrides the default: the struct arm tests the
foldable `reflect.implements(V, Format)` witness query in a
`comptime if` and routes through `renderFormat`, so the override is applied
automatically and through nested fields. Bare tagged unions cannot carry
`impl Format` (witnesses are struct-only); wrap the union in a one-field
struct when wire text must override the structural `Case: payload` default
(e.g. `IpAddr` / `IpAddress`).

---

## Structs

### `const FixedSink = struct`

Fixed-buffer sink: `renderBuf` returns the byte count, or `null` when the
buffer is too small.


**Fields:**

- `dest`
- `pos`

### `const BuilderSink = struct`

**Fields:**

- `builder`

### `const WriterSink = struct`

**Fields:**

- `writer`

### `const CountingSink = struct`

**Fields:**

- `inner`
- `count`

## Traits & Interfaces

### `const Format = interface`

## Functions

### `fn render(`sink, value`)`

Render `value` with its reflection-derived default.

Dispatch keys off the foldable `reflect.kind(T)` string and the foldable
`reflect.signed`/`reflect.byte_slice` queries; each arm is pruned before
analysis and is exact for the types it names. The type-specific work is
inlined so no generic helper is instantiated for the wrong `V`. Structs
render as `Name { field: value, ... }`, tagged unions as `Case: payload`,
optionals as `null` or the payload, and errors by case name. The walk
recurses through aggregate fields (`@field` inference), terminated by a
depth bound for self-reference.


### `fn renderAt(`sink, value, depth`)`

### `fn renderSigned(`sink, wide`)`

Render a signed integer, including `i128` whose negation would overflow.


### `fn renderU128(`sink, value`)`

### `fn renderFloatValue(`sink, value`)`

### `fn renderBuf(`dest, value`)`

Render `value` into a fixed buffer; returns bytes written or `null`.


### `fn renderAlloc(`allocator_ptr, value`)`

Render `value` into a fresh allocation; caller owns the result.


### `fn renderToSink(`sink, value`)`

### `fn renderWriter(`writer, value`)`

Render `value` to any `io.Writer`; returns bytes written.


### `fn renderFormat(`sink, value`)`

Render through an explicit `Format` implementation.


### `fn writeJsonString(`sink, bytes_in`)`

Escape and write `bytes` between double quotes for the JSON log sink.
Control characters (including newlines) and the quote/backslash are
escaped so no value can terminate or forge a record.


### `fn writeHumanString(`sink, bytes_in`)`

Escape and write `bytes` for the human sink. A value may not contain a raw
newline or other control character; those are rendered as `\x` escapes so
no value can start a second log line.


### `fn writeHexByte(`sink, value`)`

### `fn writeByte(`sink, value`)`

