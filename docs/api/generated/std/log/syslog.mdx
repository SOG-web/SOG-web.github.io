---
title: "std.log.syslog"
description: "Generated API reference for std.log.syslog."
sidebar:
  label: "std.log.syslog"
---

# API Reference: `std.log.syslog`

Source: `log/syslog.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Syslog sink over the POSIX `syslog(3)` interface.

POSIX keeps one process-global syslog connection: `openlog` names it,
`syslog` writes to it, and `closelog` tears it down. `Sink` is therefore a
level-aware view over that single connection (identity, facility,
minimum severity), not an independent handle — opening a second sink
reconfigures the same connection. Nothing is written until a connection
has been opened: module-level `write`/`info`/`errorMsg` and `Sink.emit`
are all no-ops on a closed connection.

On Linux, journald normally consumes the syslog socket, so this
`%s`-safe libc path is what reaches the journal; a native
`sd_journal_send` path (structured fields, no libc formatting) is a
follow-up and is deliberately not implemented here.

Messages longer than `chunk_bytes` are emitted as consecutive records so
no bytes are silently dropped; each chunk stays safely under the libc
line limit. User text is always passed as data for a `%s` format, never
as a format string.

---

## Structs

### `const Sink = struct`

Level-aware view over the process-global syslog connection.

`min_severity` admits that severity and everything more severe (lower
`Severity.code()`), e.g. `.Warning` admits Emergency…Warning and drops
Notice/Info/Debug. The sink borrows its identity string and does not own
an OS handle, so it needs no `drop fn`; `close` is explicit and
double-close is safe.


**Fields:**

- `facility`
- `min_severity`
- `ident`
- `opened`

**Methods:**

- `fn new(...)`

  Sink for `facility` that emits `Info` and anything more severe.

- `fn withMinSeverity(...)`

  Sink for `facility` with an explicit severity floor.

- `fn setMinSeverity(...)`

  Move the severity floor after construction, e.g. to `.Debug`.

- `fn open(...)`

  Open (or reconfigure) the process-global connection under `ident` and
  this sink's facility. `ident` is borrowed and must outlive the
  connection.

- `fn close(...)`

  Close the process-global connection. Idempotent, and safe after the
  connection was closed directly through the module-level `close`.

- `fn enabled(...)`

  True when `emit(severity, …)` would write: this sink must be open, the
  process-global connection must still be open, and `severity` must be
  at least as severe as the floor.

- `fn emit(...)`

  Emit `message` at `severity` when `enabled(severity)`, otherwise drop
  it. Messages longer than `chunk_bytes` are written as consecutive
  records so nothing is silently truncated.

- `fn emitLevel(...)`

  Emit at the severity matching a leveled-logger level.

- `fn debug(...)`
- `fn info(...)`
- `fn warn(...)`
- `fn err(...)`

## Functions

### `fn severityCode(`severity`)`

POSIX severity code for `severity` (0..7). Module-level spelling of the
`Severity.code` accessor for callers that do not name the enum type.


### `fn facilityCode(`facility`)`

POSIX facility code for `facility` (0..23, with 12–15 unassigned).
Module-level spelling of the `Facility.code` accessor for callers that do
not name the enum type.


### `fn priority(`facility, severity`)`

POSIX priority value: `(facility << 3) | severity`.


### `fn severityFor(`level`)`

Maps a leveled-logger level onto the matching syslog severity, so a
`log.Logger`-style call site can drive a `Sink`.


### `fn openConnection(`ident, facility`)`

### `fn closeConnection(``)`

### `fn writeLine(`priority_value, message`)`

Emit one record, chunking `message` so every byte is written. Callers must
have checked that a connection is open.


### `fn open(`ident`)`

Open the process-global connection under `ident` with the default
`Facility.User`. `ident` is borrowed, not copied: it must stay alive until
the connection is closed.


### `fn close(``)`

Close the process-global connection. Idempotent; sinks opened against the
same connection stop writing afterwards.


### `fn write(`priority_value, message`)`

Emit one record at the raw POSIX `priority` (`facility << 3 | severity`)
when a connection is open. A severity-only value such as 6 lets the
connection's `openlog` facility apply.


### `fn info(`message`)`

Emit at `Info` severity; the connection's facility applies.


### `fn errorMsg(`message`)`

Emit at `Error` severity; the connection's facility applies.


## Enums

### `const Severity = enum`

- `.Emergency`
- `.Alert`
- `.Critical`
- `.Error`
- `.Warning`
- `.Notice`
- `.Info`
- `.Debug`

### `const Facility = enum`

- `.Kern`
- `.User`
- `.Mail`
- `.Daemon`
- `.Auth`
- `.Syslog`
- `.Lpr`
- `.News`
- `.Uucp`
- `.Cron`
- `.AuthPriv`
- `.Ftp`
- `.Local0`
- `.Local1`
- `.Local2`
- `.Local3`
- `.Local4`
- `.Local5`
- `.Local6`
- `.Local7`

