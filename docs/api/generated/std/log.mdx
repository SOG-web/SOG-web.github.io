---
title: "std.log"
description: "Generated API reference for std.log."
sidebar:
  label: "std.log"
---

# API Reference: `std.log`

Source: `log.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Leveled logging through a `Console` capability, plus structured
records and pluggable sinks.

## API contract

- Ownership: field slices and message text borrow caller storage for the
duration of `emit*` / `log`; sinks must not retain them.
- Allocation: none by default; sinks that buffer document their own.
- Blocking: inherits from the `Console` / sink (typically blocking stdio).
Every logging write carries the RFC 0019 `io` effect: `io.Console`
methods and `LogSink.emit` declare an `@effects(io)` ceiling, so a
`@effects(no_io)` (or `pure`) function cannot log — the compiler
rejects it with `A4010`. `CaptureSink.emit` declares `@effects(no_io)`.
- Thread safety: a logger is same-thread unless the sink is `Sync` and
shared behind the `Send`/`Sync` rules; there is no global logger.
- Trust: none. Network telemetry is never enabled by default.

The legacy surface (`Logger.new(console, level)`, `log(level, message)`,
and `debug`/`info`/`warn`/`err` with a pre-built string) is unchanged, so
existing call sites keep working. The structured surface adds a typed
record — an event name plus an ordered field set — and sinks that decide
how it renders:

```ara
var fields: [2]log.Field = [
log.str("method", "GET"),
log.uint("status", 200),
];
logger.emitInfo("request", fields[0..]);
// [INFO] request method=GET status=200
```

Field order is declaration order. Every sink escapes control characters
(including newlines) in the event name, field names, and string values, so
a value can never forge or split a record. There is no global
logger and no hidden allocation.

## Typed anonymous-struct records

`emitInfoRecord` / `emitWarnRecord` / `emitErrRecord` / `emitDebugRecord` /
`emitRecord` take a `.{ .method = method, ... }` record. Scalar fields box
into the typed `Value` kinds; a `Secret` or `@(secret)` value redacts
without exposing the payload; other aggregates render through reflection
into a stack scratch buffer for the duration of the emit. Hygienic
interpolation uses `@captureTemplate` at the call site; effect-enforced
"cannot log here" is `@effects(no_io)` / `pure` on the caller
(RFC 0019 / OLA-1446).

`log.emitInfoRecord(&logger, "request", .{ .method = "GET", .status = 200 });`
`log.logf(&logger, .Info, "request {} -> {}", (method, status));`
`logger.info` after `template.format(buf, tpl, @captureTemplate(tpl))`.

---

## Structs

### `const Value = struct`

A typed field value. The struct shape (rather than a tagged union) matches
`text.fmt.Formatter`; a union with a slice payload currently trips the LLVM
backend.


**Fields:**

- `kind`
- `s`
- `i`
- `u`
- `f`
- `b`

### `const Field = struct`

A named, typed log field.


**Fields:**

- `name`
- `value`

### `const Record = struct`

A typed log record: level, event name, and ordered fields.


**Fields:**

- `level`
- `event`
- `fields`

### `const BufSink = struct`

A byte sink for rendering a record into a caller buffer or console.


**Fields:**

- `dest`
- `pos`

### `const HumanSink = struct`

Default human sink: renders to a `Console` capability (stderr).


**Fields:**

- `console`

### `const JsonSink = struct`

JSON sink: one deterministic object per record to stderr.


**Fields:**

- `console`

### `const CaptureSink = struct`

Test capture sink: renders each record into `buffer` with the selected
format, so tests can assert the exact bytes hermetically. A record that
does not fit is dropped (never truncated), keeping assertions exact. The
captured length lives behind a pointer so the sink stays `*const Self` like
every other `LogSink`.


**Fields:**

- `buffer`
- `len_ptr`
- `json`

### `const NullSink = struct`

A no-op sink, used by console-backed loggers that render directly.


### `const Logger = struct`

Leveled logger.

`new` keeps the original console-backed behavior. `newWithSink` routes
structured records to any `LogSink`.


**Fields:**

- `console`
- `sink`
- `has_sink`
- `min_level`

**Methods:**

- `fn new(...)`

  Console-backed logger. Structured records render human-style to
  `console`.

- `fn newWithSink(...)`

  Sink-backed logger. The caller owns `sink` for the logger's lifetime.

- `fn enabled(...)`
- `fn log(...)`

  Original string API: `[LEVEL] message\n`. Console-backed loggers write
  directly to `console`; sink-backed loggers route through the sink as a
  field-less record so `CaptureSink` (and every other `LogSink`) sees the
  same bytes — the `template.format` + `logger.info` path.

- `fn debug(...)`
- `fn info(...)`
- `fn warn(...)`
- `fn err(...)`
- `fn emit(...)`

  Structured emit: render `event` and `fields` through the logger's sink,
  or human-style to the console when the logger is console-backed.

- `fn emitDebug(...)`
- `fn emitInfo(...)`
- `fn emitWarn(...)`
- `fn emitErr(...)`

## Traits & Interfaces

### `const LogSink = interface`

## Functions

### `fn levelRank(`level`)`

### `fn isSecretTypeName(`name`)`

True for the `Secret` type-factory template or a monomorph (`Secret$…`).


### `fn levelLabel(`level`)`

### `fn levelJsonName(`level`)`

### `fn makeValue(`kind, s, i, u, f, b`)`

### `fn str(`name, s`)`

### `fn int(`name, i`)`

### `fn uint(`name, u`)`

### `fn float(`name, f`)`

### `fn bool(`name, b`)`

### `fn secret(`name, value`)`

A named log field carrying a `Secret(T)`. The payload is never read here, so a
secret cannot reach the human or JSON sink; the field renders the redaction
marker. The value stays readable only through
the `Secret`'s own explicit `raw` unwrap at the call site — never through a log
record. Taking `*const Secret(T)` (rather than the bytes) keeps redaction a
property of the value, so a raw string cannot be mislabeled as a secret.


### `fn writeIntValue(`sink, v`)`

### `fn writeUintValue(`sink, v`)`

### `fn writeFloatValue(`sink, v`)`

### `fn writeBoolValue(`sink, b`)`

### `fn renderHumanValue(`sink, v`)`

### `fn renderJsonValue(`sink, v`)`

### `fn renderHuman(`sink, record`)`

Human rendering: `[INFO] event name=value ...\n`.


### `fn renderJson(`sink, record`)`

JSON rendering: one object per record, deterministic key order
(`level`, `event`, then declaration order).


### `fn bufPutByte(`sink, value`)`

### `fn bufHexDigit(`value`)`

### `fn bufHexByte(`sink, value`)`

### `fn bufPut(`sink, data`)`

### `fn bufHumanString(`sink, bytes_in`)`

Escapes for the human sink — identical to `render.writeHumanString`.


### `fn bufJsonString(`sink, bytes_in`)`

Escapes for the JSON sink — identical to `render.writeJsonString`.


### `fn bufIntValue(`sink, v`)`

### `fn bufUintValue(`sink, v`)`

### `fn bufFloatValue(`sink, v`)`

### `fn bufBoolValue(`sink, b`)`

### `fn bufHumanValue(`sink, v`)`

### `fn bufJsonValue(`sink, v`)`

### `fn renderHumanBuf(`sink, record`)`

Buffer-only twin of `renderHuman` (see section header).


### `fn renderJsonBuf(`sink, record`)`

Buffer-only twin of `renderJson` (see section header).


### `fn captured(`sink`)`

Bytes captured so far.


### `fn capturedContains(`sink, needle`)`

True when the capture contains `needle`.


### `fn packScalarField(`name, value, scratch, scratch_at`)`

### `fn emitStruct(`logger, level, event, fields`)`

### `fn emitRecord(`logger, level, event, fields`)`

Typed anonymous-struct emit. `fields` is a
`.{ .name = value, ... }` record; scalars box into `Value`, secrets redact,
and other aggregates render through reflection. Free functions (not methods)
because generic type parameters are not witnessed on struct methods yet.


### `fn emitDebugRecord(`logger, event, fields`)`

### `fn emitInfoRecord(`logger, event, fields`)`

### `fn emitWarnRecord(`logger, event, fields`)`

### `fn emitErrRecord(`logger, event, fields`)`

### `fn logf(`logger, level, args`)`

Leveled comptime format-string emit (OLA-1720) — the logging analog of
`std.io.printf`'s `print("{}", (value,))`. The template is validated and
lowered at compile time by the same `std.text.template` engine, so a
`{}`-slot/argument-arity mismatch, an out-of-range `{N}`, or a spec/type
mismatch is a compile error (`A3043`) rather than a runtime surprise. The
rendered message is then fed into the existing `log()` path, so the level
filter, the `[LEVEL] ` prefix, and the sink contract are unchanged.

```ara
log.logf(&logger, .Info, "listening on {}:{}", (host, port));
```

`args` is a positional tuple — `(a, b)`, `(a,)`, or `()`. It is a free
function rather than a `Logger` method for the same reason `emitRecord` is:
a generic type parameter is not witnessed on a struct method yet.

## Buffer policy

Unlike `std.io.printf`'s streaming console writes, a `LogSink` takes one
materialized `event` string, so the message is rendered into a fixed stack
buffer first. A message that does not fit is **not** silently truncated: the
visible `logf_truncated` line is emitted in its place. A caller that needs a
guaranteed complete record renders into its own buffer with
`std.io.printf.format` and passes the bytes to `log()`.

The effect row is the engine's, and it contains `io`: a `@effects(pure)` /
`@effects(no_io)` function cannot call `logf`, and the compiler rejects it
with `A4010`. No `@effects(...)` ceiling is declared here for the same reason
as in `std.io.printf` — the engine dispatches through unannotated `dyn` sink
interfaces, so the only ceiling that would cover the inferred row is the full
set, which promises nothing.


## Enums

### `const Level = enum`

- `.Debug`
- `.Info`
- `.Warn`
- `.Error`

### `const ValueKind = enum`

- `.string`
- `.integer`
- `.unsigned`
- `.float`
- `.boolean`
- `.secret`

## Submodules

- [`std.log.syslog`](/docs/api/generated/std/log/syslog)

