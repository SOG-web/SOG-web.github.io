---
title: "sqlite"
description: "Generated API reference for sqlite."
sidebar:
  label: "sqlite"
---

# API Reference: `sqlite`

Source: `sqlite/src/lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Embedded SQL over the vendored SQLite amalgamation (`SQLITE_THREADSAFE=1`,
`SQLITE_OMIT_LOAD_EXTENSION=1`).

Import the `sqlite` package in your app's `araba.aon` dependencies, then
bind a connection with `Db.open`. The SQLite C API is translated directly
from the package's `sqlite3.h` C module (no hand-written shim): every call
that hands pointers across the boundary goes through `...`, and
the public surface exposes only Ara types — never a raw `[*c]` pointer
(the repository FFI boundary rule). The opaque `?*anyopaque` handles in
`Db`/`Statement` are private state, not an API for callers to dereference.

Platform scope: any hosted target the C frontend can build the amalgamation
for. The package uses no platform API of its own.

Ownership / RAII:
- `Db` owns the connection. `close()` is idempotent and `drop fn` calls it;
close with `sqlite3_close_v2`, so outstanding statements defer teardown.
- `Statement` owns a prepared statement. `finalize()` is idempotent and
`drop fn` calls it. Finalize every statement before `Db.close()`.
- `columnText`/`columnBlob`/`columnName`/`lastError` return zero-copy views
into SQLite-owned memory. Column views stay valid until the next
`step`/`reset` on the statement; error text until the next call on the
connection.
- `bindText`/`bindBlob` copy their bytes (`SQLITE_TRANSIENT`), so a
temporary argument is safe.

Complete runnable example (`araba main.ara out && ./out`, exit code `42`):

```ara
const sqlite = @import("sqlite");

fn main() u8 {
var db = sqlite.Db.open(":memory:") catch {
return 1;
};
db.exec("CREATE TABLE t(x INTEGER, label TEXT);") catch {
return 2;
};
db.exec("INSERT INTO t(x, label) VALUES (41, 'answer');") catch {
return 3;
};
const x = db.queryInt64("SELECT x FROM t;") catch {
return 4;
};
db.close();
if (x != 41) {
return 5;
}
return 42;
}
```

---

## Structs

### `const Db = struct`

An open SQLite connection. `Db` owns the underlying `sqlite3 *`; the
handle is opaque and never exposed as `[*c]`.

Create with `Db.open` (or `open(":memory:")` for a private in-memory
database), run statements with `exec`/`prepare`, and release with `close`
(idempotent; `drop fn` also calls it). `prepare` hands out a `Statement`
that borrows this connection, so finalize statements before `close`.


**Fields:**

- `handle`

**Methods:**

- `fn open(...)`

  Open a connection to `path`.

  - `path` (borrowed `[:0]const u8`, NUL-terminated): a filesystem path,
  or `":memory:"` for a private in-memory database. It only needs to
  stay alive for this call.

  Returns an owned `Db`; the caller closes it with `close` or lets `drop`
  run at scope exit. Fails with `error.OpenFailed` when SQLite cannot
  hand back a usable handle (a handle returned alongside a failure is
  released here); `error.Busy`, `error.NoMemory`, and the other
  condition variants come from the shared result-code mapping.

- `fn close(...)`

  Close the connection. Idempotent: a second call, or `drop` after an
  explicit close, is a no-op. Finalize every `Statement` first; the
  connection uses `sqlite3_close_v2`, so a late close defers teardown
  until outstanding statements are finalized.

- `fn exec(...)`

  Run one or more SQL statements, discarding any result rows.

  - `sql` (borrowed `[:0]const u8`, NUL-terminated): one or more
  `;`-terminated statements.

  Returns nothing on success. Fails with `error.ExecFailed`, or with the
  condition variant SQLite reports (`error.Constraint`, `error.Busy`,
  `error.NoMemory`, ...). Call `lastError` for the message text. No
  statement is left to finalize.

- `fn prepare(...)`

  Prepare `sql` for repeated binding and stepping.

  - `sql` (borrowed `[:0]const u8`, NUL-terminated): a single statement.

  Returns an owned `Statement` that borrows this connection; finalize it
  before closing the `Db`. Fails with `error.PrepareFailed` on a syntax
  error, or the condition variant. A partially prepared statement is
  finalized internally, so a failure never leaks.

- `fn queryInt64(...)`

  Compile and run a one-shot query, returning the first column of the
  first row as `i64` (SQLite converts other numeric storage classes).

  - `sql` (borrowed `[:0]const u8`, NUL-terminated): a single statement.

  The temporary `Statement` is finalized before returning. Fails with
  `error.QueryFailed` when the query produces no row, `error.PrepareFailed`
  for a syntax error, or a condition variant.

- `fn begin(...)`

  Start a deferred transaction (`BEGIN DEFERRED`). Pair with `commit` or
  `rollback`; the transaction is not tracked by the `Db`, so a missed
  commit stays open until the connection closes.

- `fn commit(...)`

  Commit the open transaction (`COMMIT`). Fails with `error.ExecFailed`
  when there is no open transaction.

- `fn rollback(...)`

  Roll back the open transaction (`ROLLBACK`). Fails with
  `error.ExecFailed` when there is no open transaction.

- `fn lastInsertRowId(...)`

  Rowid of the most recent successful INSERT on this connection, or `0`
  when the connection is closed. Not a failure signal — `0` is also a
  possible rowid, so check `lastError` after a failed INSERT.

- `fn changes(...)`

  Number of rows changed by the most recent INSERT/UPDATE/DELETE, or `0`
  when the connection is closed or the last statement changed no rows.

- `fn lastError(...)`

  The connection's last error text (`sqlite3_errmsg`), borrowed from
  SQLite. The view stays valid until the next call on this connection; it
  is `""` when the connection is closed.


### `const Statement = struct`

A prepared statement, owned by the value. Bind values with
`bindInt`/`bindText`/`bindBlob`/`bindNull`, read rows with `step` and the
`column*` accessors, and `finalize` (or let `drop` run) when done.

The statement borrows its `Db`, so finalize it before the connection
closes. `finalize` is idempotent, and `drop fn` calls it. All column
accessors return SQLite-owned views valid until the next `step`/`reset`.
No method exposes a raw `[*c]` pointer.

Complete runnable example (bind, step, iterate, finalize; exit code `42`):

```ara
const sqlite = @import("sqlite");

fn main() u8 {
var db = sqlite.Db.open(":memory:") catch {
return 1;
};
db.exec("CREATE TABLE items(id INTEGER PRIMARY KEY, label TEXT);") catch {
return 2;
};

var insert = db.prepare("INSERT INTO items(id, label) VALUES (?, ?);") catch {
return 3;
};
insert.bindInt(1, 1) catch {
return 4;
};
insert.bindText(2, "caf\xc3\xa9") catch {
return 5;
};
const outcome = insert.step() catch {
return 6;
};
switch (outcome) {
.Row => {
return 7;
}
.Done => {}
}
insert.finalize();

var scan = db.prepare("SELECT id, label FROM items;") catch {
return 8;
};
var rows: usize = 0;
var done = false;
while (!done) {
const next = scan.step() catch {
return 9;
};
switch (next) {
.Done => {
done = true;
}
.Row => {
rows = rows + 1;
if (scan.columnInt(0) != 1) {
return 10;
}
const label = scan.columnText(1) orelse return 11;
if (label.len == 0) {
return 12;
}
}
}
}
scan.finalize();

db.close();
if (rows != 1) {
return 13;
}
return 42;
}
```


**Fields:**

- `handle`
- `db_handle`

**Methods:**

- `fn prepare(...)`

  Prepare `sql` against `db` (same as `db.prepare(sql)`). The statement
  borrows `db`; finalize it before closing the connection.

- `fn finalize(...)`

  Release the statement. Idempotent: finalizing twice, or `drop` after an
  explicit finalize, is a no-op.

- `fn bindInt(...)`

  Bind `value` as a 64-bit integer to the 1-based parameter `index`
  (`index` is passed by value; `value` by value). Other numeric or
  boolean values are converted by SQLite. Fails with `error.Misuse` when
  the statement is finalized and `error.Range` for an out-of-range index.

- `fn bindText(...)`

  Bind `value` as UTF-8 text to the 1-based parameter `index`
  (`index` by value, `value` borrowed for the call only). SQLite copies
  the bytes (`SQLITE_TRANSIENT`), so `value` may be a temporary and need
  not be NUL-terminated. Fails with `error.Misuse` when the statement is
  finalized, and `error.Range` when `index` or `value.len` exceeds
  `c_int`'s range — the value is never truncated to fit.

- `fn bindBlob(...)`

  Bind `value` as a blob to the 1-based parameter `index` (`index` by
  value, `value` borrowed for the call only). Binary-safe; SQLite copies
  the bytes (`SQLITE_TRANSIENT`), so `value` may be a temporary. Fails
  with `error.Misuse` when the statement is finalized, and `error.Range`
  when `index` or `value.len` exceeds `c_int`'s range.

- `fn bindNull(...)`

  Bind SQL NULL to the 1-based parameter `index` (passed by value).
  Fails with `error.Misuse` when the statement is finalized and
  `error.Range` for an out-of-range index.

- `fn step(...)`

  Advance the statement by one row.

  Returns `.Row` when a row is available (read it with the `column*`
  accessors before the next `step`/`reset`) and `.Done` when the
  statement has finished. Fails with `error.Misuse` when finalized, or
  the condition variant (`error.Constraint`, `error.Busy`, ...).

- `fn reset(...)`

  Reset the statement so it can be stepped again, keeping the current
  bindings. Call `reset` before reusing a statement, and re-bind any
  parameters that changed. Fails with `error.Misuse` when finalized.

- `fn columnCount(...)`

  Number of result columns (known after `prepare`), or `0` for a
  finalized statement or a statement that returns no rows.

- `fn parameterCount(...)`

  Number of bindable parameters in the statement (the highest `?`/`:name`
  index), or `0` for a finalized statement.

- `fn columnType(...)`

  Storage class of result column `index` (0-based, passed by value) in
  the current row. Returns `.Unknown` for a finalized statement, an
  out-of-range column, or an `index` that cannot be expressed as a
  `c_int`; never fails.

- `fn columnInt(...)`

  Value of result column `index` (0-based, by value) as `i64`; SQLite
  converts numeric storage classes. Returns `0` for a finalized statement,
  an out-of-range column, or an `index` that cannot be expressed as a
  `c_int`; never fails.

- `fn columnText(...)`

  Value of result column `index` (0-based, by value) as UTF-8 text, or
  `null` for SQL NULL, for a finalized statement, and for an `index` that
  cannot be expressed as a `c_int`. The view is owned by SQLite and valid
  until the next `step`/`reset`; it never exposes a raw `[*c]` pointer.

- `fn columnBlob(...)`

  Value of result column `index` (0-based, by value) as a blob, or
  `null` for SQL NULL, for a finalized statement, and for an `index` that
  cannot be expressed as a `c_int`. Binary-safe. The view is owned by
  SQLite and valid until the next `step`/`reset`.

- `fn columnName(...)`

  Name of result column `index` (0-based, by value; declared or
  SQLite-assigned). Borrowed from SQLite; valid while the statement
  lives. Returns `""` for a finalized statement, an out-of-range column,
  and an `index` that cannot be expressed as a `c_int`.

- `fn lastError(...)`

  The connection's last error text (`sqlite3_errmsg`), borrowed from
  SQLite; `""` once the statement is finalized.

- `fn raw(...)`

## Functions

### `fn toCInt(`value`)`

Convert an Ara `usize` to the `c_int` SQLite's C API takes, or
`error.Range` when the value cannot be expressed.

This exists because the conversion used to be a bare `@truncate`. In the
default (unchecked) build `@truncate` wraps silently, so a length between
2 GiB and 4 GiB reached `sqlite3_bind_text` as a **negative** `c_int`; in a
checked build the same expression trapped. Neither is the documented
`error.Range`, and neither is attributable to the caller, who passed a
perfectly ordinary `[]const u8`.

The check is deliberately before the conversion rather than after it: a
check on the truncated result would have to distinguish "wrapped" from
"genuinely negative", which is exactly the information the conversion
destroys.

Public because it is the whole of the contract, and a caller (or a test)
that wants to know whether a length can cross the boundary should ask this
rather than re-deriving the ceiling. It is the step `bindText`/`bindBlob`
call; nothing else should.


### `fn columnTypeName(`ty`)`

Case name of `ty` for diagnostics and structured logs.


### `fn stepResultName(`result`)`

Case name of a step outcome for diagnostics and structured logs.


### `fn failure(`code, kind`)`

Maps a SQLite result code to a focused variant. Statuses that describe the
condition itself (`Busy`, `Constraint`, ...) win over the operation
fallback.


### `fn transientDestructor(``)`

SQLite's `SQLITE_TRANSIENT` sentinel: a `-1` destructor pointer tells
`sqlite3_bind_text`/`sqlite3_bind_blob` to copy the bytes instead of
retaining the caller's buffer. The macro is not a translatable integer
constant, so the pointer is rebuilt here.


### `fn bytesAsSlice(`ptr, len`)`

A `[*c]const u8` region of `len` bytes as an Araba slice (no copy).

SQLite's accessors return `const unsigned char *` / `const void *`; the
parameters are const so the imported declarations coerce here.


### `fn opaqueAsSlice(`ptr, len`)`

A `[*c]const void` region of `len` bytes as an Araba slice (no copy).


### `fn dbHandle(`raw`)`

Borrowed `sqlite3 *` connection as the opaque handle the public API uses.


### `fn stmtHandle(`raw`)`

Borrowed `sqlite3_stmt *` as the opaque handle the public API uses.


## Enums

### `const StepResult = enum`

- `.Row`
- `.Done`

### `const ColumnType = enum`

- `.Integer`
- `.Float`
- `.Text`
- `.Blob`
- `.Null`
- `.Unknown`

### `const OpKind = enum`

- `.Open`
- `.Exec`
- `.Query`
- `.Prepare`
- `.Bind`
- `.Step`
- `.Column`

