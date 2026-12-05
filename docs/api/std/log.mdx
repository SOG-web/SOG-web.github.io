---
title: Logging
description: std.log — leveled and structured log lines written through a Console you pass in, with human, JSON, and test-capture sinks, plus POSIX syslog.
sidebar:
  label: Logging
  icon: scroll-text
  order: 14
---

`std.log` writes one line per event, with a severity level, so you can keep
detailed messages in the code and choose how much to see when the program runs.

## When to reach for it

Use it for messages a program reports about itself while it runs: "server ready",
"disk space low", "request finished". Levels let you hide the chatty ones.

| You need | Use instead |
| --- | --- |
| A throwaway print while debugging | [`std.console`](/docs/api/std/console) (`log`, `dbg`) |
| Output the user asked the program to produce | [`std.io`](/docs/api/std/io) or `process.print` |
| To report a failure to your caller | return an error ([errors and cleanup](/docs/guide/errors-and-cleanup)) |
| Lines delivered to the operating system's log | `std.log.syslog` (POSIX) |

There is **no global logger**. A `Logger` holds a borrowed `*const dyn io.Console`
and a minimum `Level`. A library takes a `*Logger` (or a `*const dyn Console`) as a
parameter instead of reaching for a singleton, which keeps it testable.

## Import

```ara
const log = @import("std.log.log");
const io = @import("std.io.io");
```

## A first example

This program logs at three levels through `OsConsole`. Only the `Info` and `Warn`
lines are written, because the logger's minimum level is `Info`. It exits with `0`.

```ara
const io = @import("std.io.io");
const log = @import("std.log.log");

fn main() u8 {
    const console = io.OsConsole{};
    var logger = log.Logger.new(&console, .Info);

    logger.debug("not emitted at Info");
    logger.info("server ready");
    logger.warn("low disk space");

    if (!logger.enabled(.Error)) return 1;
    return 0;
}
```

Both lines go to **standard error**: `[INFO] server ready` and
`[WARN] low disk space`. Levels run from `Debug` (lowest) through `Info` and `Warn` to `Error`
(highest), and a message is written when its level is at or above the logger's
minimum.

## Key types and functions

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `Level` | `Debug`, `Info`, `Warn`, `Error` | no | no |
| `Logger.new(console, min_level)` | A logger that writes human-readable lines to `console` | no | borrows `console` |
| `Logger.newWithSink(console, sink, min_level)` | A logger that routes records to a `LogSink` | no | borrows both; you keep them alive |
| `debug`, `info`, `warn`, `err`, `log(level, message)` | Write one line if the level passes | no (best-effort) | no |
| `enabled(level)` | Would a message at this level be written? | no | no |
| `emit(level, event, fields)`, `emitDebug`, `emitInfo`, `emitWarn`, `emitErr` | Write a structured record: an event name and ordered fields | no | no |
| `str`, `int`, `uint`, `float`, `bool`, `secret` | Build a `Field` for a record | no | borrows the value |
| `HumanSink` | Sink that renders `[LEVEL] event key=value` to a console's stderr | no | borrows the console |
| `JsonSink` | Sink that writes one JSON object per record, with keys in a fixed order | no | borrows the console |
| `CaptureSink` | Sink that renders into a buffer for tests; `captured(sink)` returns the bytes | a record that does not fit is dropped | you own the buffer |
| `syslog.open`, `syslog.write`, `syslog.info`, `syslog.close`; `syslog.Sink` | POSIX `openlog`/`syslog` | no | no |

Every line is built in a small stack buffer, so logging itself does not allocate.
Thread safety is whatever the underlying console provides.

## Common patterns

### Structured records

A *structured* record has an event name and named fields instead of one
pre-built string. That makes lines searchable: `status=200` is easier to filter than
the words "request returned 200". Fields render in the order you list them.

```ara
const io = @import("std.io.io");
const log = @import("std.log.log");

fn main() u8 {
    const console = io.OsConsole{};
    var logger = log.Logger.new(&console, .Info);

    var fields: [3]log.Field = [
        log.str("method", "GET"),
        log.str("path", "/"),
        log.uint("status", 200),
    ];
    logger.emitInfo("request", fields[0..]);
    // [INFO] request method=GET path=/ status=200
    return 0;
}
```

### Machine-readable JSON lines

Give the logger a `JsonSink` to write one JSON object per record, for a tool that
collects logs.

```text
{"level":"info","event":"request","method":"GET","path":"/","status":200}
```

`Logger.newWithSink(&console, &sink, .Info)` takes any `LogSink`.

### Check the log output in a test

`CaptureSink` writes into a buffer you own, so a test can assert the exact bytes
with no real console involved.

```ara
const io = @import("std.io.io");
const log = @import("std.log.log");
const str = @import("std.text.str");

fn main() u8 {
    const console = io.OsConsole {};
    var length: usize = 0;
    var buffer: [256]u8 = [0];
    var capture = log.CaptureSink { .buffer = buffer[0..], .len_ptr = &length, .json = false };
    var logger = log.Logger.newWithSink(&console, &capture, .Info);

    var fields: [1]log.Field = [log.uint("status", 200)];
    logger.emitInfo("request", fields[0..]);
    logger.emitDebug("hidden", fields[0..]);

    if (!str.eql(log.captured(&capture), "[INFO] request status=200\n")) return 1;
    return 0;
}
```

### Log through the program's console

Inside a `runtime.process.App` program, build the logger from `app.console` (or
`process.console()`), so tests can substitute an in-memory console. Declare the
logger parameter in your library functions and let `main` decide where output goes.

## Pitfalls

- **Logging is best-effort.** A failed write (a closed pipe) is silent. Do not log
  as the only record of something that must not be lost; write it with
  [`std.fs`](/docs/api/std/fs) and check the result.
- **Standard error, not standard output.** The console-backed paths use
  `Console.eprint`, so redirecting standard output does not capture log lines.
- **The logger borrows.** `Logger` keeps pointers to the console and the sink. If
  either goes out of scope first, the logger dangles. See
  [Memory in Àrà](/docs/guide/memory).
- **Field values are borrowed too.** A `Field` points at the string you passed. Keep
  the string alive until `emit` returns (it renders immediately, so a local is fine).
- **Escaping protects the log.** Every sink escapes control characters in event names
  and string values, so a value containing a newline cannot forge or split a record.
  It does not remove secrets: build secret values with `log.secret`, or leave them
  out. A `@(secret)` value renders as `[redacted]`.
- **Records have a size cap.** A line is rendered in a 512-byte buffer. A record that
  does not fit is dropped, never cut mid-field.
- **Do not copy a `CaptureSink` out from under its length.** The captured length lives
  behind the `len_ptr` you pass, so keep that integer alive as long as the sink.

## Status

<Status id="std.core" />

## Full API

[std.log](/docs/api/generated/std/log), with
[log](/docs/api/generated/std/log/log) and
[syslog](/docs/api/generated/std/log/syslog).
