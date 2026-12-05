---
title: Formatting and Structured Logging (Design)
description: One comptime template whose destination selects the sink, reflection-derived rendering, typed log records, and injection-safe sinks.
sidebar:
  label: Formatting & Logging
  icon: file-code
  order: 48
---

<div className="flex gap-2 mb-6">
  <Badge variant="warning">Design</Badge>
  <Badge>Stdlib</Badge>
</div>

**Tracking:** [OLA-1441](https://linear.app/olalekan-raheem/issue/OLA-1441) ·
**RFC:** [0022](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0022-formatting-and-logging.mdx))

[RFC 0022](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0022-formatting-and-logging.mdx)) specifies one comptime template
whose destination selects the sink, named and positional fields, reflection
derived default rendering, structured records, and injection-safe,
deterministic output. This note records what the standard library ships today
and exactly which parts wait on compiler support.

---

## One template; the destination selects the sink

`std.text.template` (re-exported as `std.fmt.template`) parses one template and
writes it to any `text.fmt.Sink`. The public entry points select the sink:

| Destination | Entry point |
| ----------- | ----------- |
| `*dyn io.Writer` | `template.formatWriter(writer, tpl, args)` |
| `*const dyn Allocator` | `template.formatAlloc(allocator, tpl, args)` |
| `[]u8` | `template.formatBuf(buf, tpl, args)` |
| a `LogSink`/`Logger` | `log.Logger.emit(level, event, fields)` |

The grammar is `{`, an optional name or index, an optional `:spec`, `}`;
`{{` and `}}` are literal braces. A name binds by `Arg.name`, `{}` binds the
next positional argument, and `{N}` binds argument `N`. The spec body is the
existing `text.fmt` grammar: fill, alignment, sign, `#`, zero padding, width,
precision, the type bytes `b c d e E f g o p s x X`, and dynamic `*`.

```ara
var args: [2]template.Arg = [
    template.named("method", template.string("GET")),
    template.named("status", template.uint(200)),
];
var buf: [32]u8 = [0];
_ = template.formatBuf(buf[0..], "{method} -> {status:>4}", args[0..]) orelse return;
// "GET ->  200"
```

Arguments can also be checked at compile time. `template.validate(tpl, Args)`
parses the compile-time template against the argument struct: an unknown field,
a positional placeholder out of range, an unused field, a malformed brace, or a
spec/type mismatch is a compile error (`A3043`) whose primary span sits on the
placeholder and whose secondary span points at the argument. The runtime
`Arg`-slice entry points still report the same conditions as `template.Error`
for templates that are not compile-time literals.

## Reflection-derived default rendering

`std.text.render` (`std.fmt.render`) renders a value without per-call
boilerplate:

```ara
var buf: [32]u8 = [0];
_ = render.renderBuf(buf[0..], 200);      // "200"
_ = render.renderBuf(buf[0..], -42);      // "-42"
_ = render.renderBuf(buf[0..], true);     // "true"
_ = render.renderBuf(buf[0..], 3.25);     // "3.25"
```

Dispatch uses the foldable `reflect.kind(T)` string plus `reflect.signed(T)`
and `reflect.byte_slice(T)`, and never prints an address. Signedness comes from
the query (not the sign bit), so an unsigned value above `2^63` renders by
magnitude. A type overrides the default by implementing the `Format` interface
and rendering through `render.renderFormat`.

Automatic reflection rendering is shipped and recursive: a struct renders as
`Name { field: value, ... }`, an enum by its active case name (`@tagName`), a
tagged union as `Case: payload` (`@activeTag` + `@payload`), an optional as
`null` or the payload, and an error union/error set by payload or case name. A
field's own type comes from `@TypeOf` inside the `comptime for` walk, and the
walk recurses through a recursive generic call fed by a dynamically named
`@field`. A depth marker bounds self-reference.

`impl Format` witnesses are struct-only. A tagged union that needs custom wire
text (not the structural `Case: payload` default) uses the one-field struct
wrapper convention (OLA-1680): wrap the union in a public struct and attach
`impl Format` to the wrapper. `IpAddr` / `IpAddress` wrap `IpAddrTag` this way,
so `{}` and every sink emit dotted-decimal / canonical IPv6 text.

## Structured logging

`std.log` keeps its original string API and adds typed records:

```ara
var fields: [3]log.Field = [
    log.str("method", "GET"),
    log.str("path", "/"),
    log.uint("status", 200),
];
logger.emitInfo("request", fields[0..]);
// [INFO] request method=GET path=/ status=200
```

Field order is declaration order in every sink. `Record` is `level`, `event`,
and an ordered `[]const Field`; a `LogSink` decides how it renders. The shipped
sinks are:

- `HumanSink` — `[INFO] event field=value ...\n` to a `Console`.
- `JsonSink` — `{"level":"info","event":"...","field":value,...}\n` with a
  deterministic key order.
- `CaptureSink` — a hermetic byte capture for tests.

A console-backed `Logger.new(console, level)` renders records human-style;
`Logger.newWithSink(console, sink, level)` routes structured records and the
string API (`info`/`warn`/`err`/`debug`) to any sink. There is no
global logger and no hidden allocation: a record is rendered into a fixed
stack buffer.

## Injection-safe and deterministic

Every sink escapes control characters before they reach the output. A string
field containing `a\nb\r\tc\x01` renders as `a\nb\r\tc\x01` in the human sink
and as `a\nb\r\tc\u0001` in JSON, so a value can never start a second record or
forge a JSON key. Templates are literal at the call site, so a value is never
re-parsed as format. Output contains no addresses, wall-clock, or entropy
unless a value explicitly carries them.

## Hygienic interpolation (shipped, OLA-1445)

`@captureTemplate(tpl)` is the opt-in spelling that captures named placeholders
from the lexical scope at the call site. It synthesizes
`.{ .name = name, ... }` so the call lowers to the same code as the
explicit-struct form:

```ara
const value: []const u8 = "ada";
const count: u64 = 42;
const n = template.format(
    buf[0..],
    "user={value} n={count}",
    @captureTemplate("user={value} n={count}"),
);
// same bytes as template.format(buf, "...", .{ .value = value, .count = count })
```

A missing name or a positional (`{}` / `{N}`) placeholder is `A3043` with a
span on the placeholder. A captured `Secret` / `@(secret)` value still redacts
through the shared template engine (OLA-1447). Capture resolves at compile
time from the lexical scope — no runtime name lookup.

## Effect-enforced "cannot log here" (shipped, OLA-1446)

Logging is I/O, so every logging path carries the RFC 0019 `io` effect:
`io.Console` methods and `LogSink.emit` declare an `@effects(io)` ceiling, and
the `Logger` entry points reach them through `*const dyn Console` /
`*const dyn LogSink`. A `@effects(no_io)` or `pure` function therefore cannot
log — the call is `A4010` naming `io` with the offending call site as its
primary span. The default human sink's row is exactly `{io}`; the test capture
sink renders through concrete buffer helpers only and declares
`@effects(no_io)`, so an io-free caller may capture into it. The compiler
lowers a row that provably excludes `io` to the MIR `io_free` optimizer fact,
which is what makes a log-free hot path eligible for the readnone-style facts
(see [Effects and Capabilities](/docs/language-reference/effects)).

## Anonymous-struct spelling (shipped, OLA-1441)

Type-directed templates and structured records accept a `.{ .field = value }`
argument record:

```ara
const n = template.format(buf[0..], "{method} {status:>4}", .{
    .method = "GET",
    .status = 200,
});
log.emitInfoRecord(&logger, "request", .{ .method = "GET", .status = 200 });
```

Scalars keep the engine's spec grammar; aggregates and `Secret` values render
through reflection (redaction before any width/align pad). The checked
`Arg`-slice and `Field`-slice surfaces remain for runtime-built lists.

## Secret redaction (shipped)

A move-only `Secret(T)` (OLA-1620), or a `@(secret)` type/field, renders as
`[redacted]` through reflection default rendering, structured log sinks
(`log.secret`), and typed panic routing (`secret.raiseValue` / `raiseSecret`).
`impl Format for Secret(T)` is discovered by `reflect.implements` for every
factory instantiation, so nested rendering redacts without per-type code.
Specs cannot bypass: `Format.format` takes no format spec, so width/padding
only apply to the already-redacted marker. The payload is readable only through
the explicit consuming `raw` unwrap (OLA-1447 / OLA-1620 / RFC 0022 §7).
