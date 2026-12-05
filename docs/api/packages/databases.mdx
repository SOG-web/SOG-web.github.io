---
title: Database clients
description: Talk to SQLite, PostgreSQL, and Redis from Ara with the sqlite, pg, and redis packages.
sidebar:
  label: Databases
  icon: database
  order: 2
---

Three packages let a program store and fetch data: `sqlite` (a database in a file or in memory), `pg` (a PostgreSQL client), and `redis` (a Redis client).

Reach for `sqlite` when the data lives with the program and needs no server. Reach for `pg` or `redis` when the data lives on another machine.

Add the package to `araba.aon` first (see [Packages](/docs/api/packages)), then import it by name:

```ara
const sqlite = @import("sqlite");
const pg = @import("pg");
const redis = @import("redis");
```

## Words you need

- *SQL* is the text language relational databases understand: `SELECT x FROM t;`.
- A *prepared statement* is SQL compiled once and run many times with different values filled into `?` placeholders. It is faster than building SQL strings and it prevents SQL injection, where user text is mistaken for SQL.
- A *wire protocol* is the byte format a client and a server speak over a network connection. `pg` and `redis` implement theirs directly, in Ara.
- *Owned* memory is yours to free. *Borrowed* memory belongs to someone else and is only valid for a limited time.

| Package | Backed by | Needs a server | Error set |
| --- | --- | --- | --- |
| `sqlite` | the SQLite C library, bundled in the package | no | `SqlError` |
| `pg` | pure Ara, PostgreSQL protocol v3 | yes | `PgError` |
| `redis` | pure Ara, RESP2 protocol over `std.net.TcpStream` | yes | `RedisError` |

All three keep raw C pointers out of their public signatures.

## SQLite

`Db` is an open database. `Statement` is a prepared statement. Both close themselves at the end of their scope, and `close()` / `finalize()` is safe to call twice.

### A first example

```ara
const sqlite = @import("sqlite");

pub fn main() u8 {
    var db = sqlite.Db.open(":memory:") catch return 1;
    db.exec("CREATE TABLE t(x INTEGER, label TEXT);") catch return 2;
    db.exec("INSERT INTO t(x, label) VALUES (41, 'answer');") catch return 3;
    const x = db.queryInt64("SELECT x FROM t;") catch return 4;
    db.close();
    if (x != 41) return 5;
    return 42;
}
```

Opens a throwaway in-memory database, creates a table, inserts one row, reads it back, and exits `42`. Pass a file path instead of `":memory:"` to keep the data on disk.

### Prepared statements

```ara
const sqlite = @import("sqlite");

pub fn main() u8 {
    var db = sqlite.Db.open(":memory:") catch return 1;
    db.exec("CREATE TABLE items(id INTEGER PRIMARY KEY, label TEXT);") catch return 2;

    var insert = db.prepare("INSERT INTO items(id, label) VALUES (?, ?);") catch return 3;
    insert.bindInt(1, 1) catch return 4;
    insert.bindText(2, "cafe") catch return 5;
    _ = insert.step() catch return 6;
    insert.finalize();

    var scan = db.prepare("SELECT id, label FROM items;") catch return 7;
    var rows: usize = 0;
    var done = false;
    while (!done) {
        const next = scan.step() catch return 8;
        switch (next) {
            .Done => {
                done = true;
            },
            .Row => {
                rows = rows + 1;
                if (scan.columnInt(0) != 1) return 9;
                const label = scan.columnText(1) orelse return 10;
                if (label.len == 0) return 11;
            },
        }
    }
    scan.finalize();
    db.close();
    return if (rows == 1) 42 else 12;
}
```

Binds values to the two `?` placeholders (numbered from 1), steps once to run the insert, then steps through the rows of a `SELECT` until `step` reports `.Done`. Exits `42`.

### Key API

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `Db.open(path)` | open a file or `":memory:"` | `SqlError` (`OpenFailed`) | the `Db` owns the connection |
| `Db.exec(sql)` | run SQL, discard rows | `SqlError` | no |
| `Db.queryInt64(sql)` | first column of the first row as `i64` | `SqlError` | no |
| `Db.prepare(sql)` | compile a `Statement` | `SqlError` | the `Statement` owns it |
| `Db.begin` / `commit` / `rollback` | transactions | `SqlError` | no |
| `Db.lastInsertRowId()` / `changes()` | row id of the last insert / rows changed | no | no |
| `Db.lastError()` | message from SQLite | no | borrowed |
| `Db.close()` | close the connection; idempotent | no | releases it |
| `Statement.bindInt` / `bindText` / `bindBlob` / `bindNull` | fill a placeholder (1-based); text and blobs are copied | `SqlError` | no |
| `C_INT_MAX`, `toCInt(value)` | checked `usize` → SQLite `c_int` conversion | `error.Range` | no |
| `Statement.step()` | run to the next row: `.Row` or `.Done` | `SqlError` | no |
| `Statement.columnInt` / `columnText` / `columnBlob` / `columnName` | read the current row (0-based) | no | **borrowed**: valid until the next `step` or `reset` |
| `Statement.columnCount` / `parameterCount` / `columnType` | metadata; `ColumnType` is `Integer`, `Float`, `Text`, `Blob`, `Null`, `Unknown` | no | no |
| `Statement.reset()` / `finalize()` | rerun / release; `finalize` is idempotent | `reset` can fail | releases it |

`SqlError` is `OpenFailed`, `ExecFailed`, `QueryFailed`, `PrepareFailed`, `BindFailed`, `StepFailed`, `ColumnFailed`, `Busy`, `Constraint`, `Misuse`, `Range`, `NoMemory`, or `Error`. A specific condition beats the generic one, so inserting a duplicate key gives `error.Constraint`.

**Integer range checks.** SQLite measures lengths and indexes with a C `int`, which is smaller than Ara's `usize`. Every binding converts through `sqlite.toCInt`: a value above `sqlite.C_INT_MAX` (`2147483647`) returns `error.Range` before SQLite is called, so a huge length is never silently cut down to a different number. If the bad value is known at compile time, the compiler reports `A4025` instead. Column accessors check their index the same way; an index that is too large gives the neutral value (`0`, `null`, or an empty name) without calling SQLite. `tests/bootstrap/stdfix_sqlite_range` covers this.

### Pitfalls

- Text and blobs you read are views into SQLite memory. Copy them if you need them after the next `step`.
- Bind user input with `bindText`, never by pasting it into the SQL string.
- Statement parameters count from 1, columns from 0.
- Forgetting `finalize` is harmless at scope end, but a statement held open can keep a table locked meanwhile.

## PostgreSQL

`pg` is a client for the PostgreSQL protocol. It supports password authentication (cleartext, MD5, SCRAM-SHA-256 and the channel-bound `SCRAM-SHA-256-PLUS`), simple queries, and parameterized queries with text values. You may supply an existing `std.net.tls.TlsStream` through `ConnectOptions.tls`; the connection borrows it and never closes it.

### A first example

```ara
const process = @import("runtime.process");
const pg = @import("pg");

pub fn main(app: *process.App) u8 {
    var conn = pg.connect("127.0.0.1", 5432, "app", "appdb", null, null) catch return 1;
    var result = conn.query(app.allocator, "SELECT 1 AS one") catch return 2;
    defer result.deinit(app.allocator);
    if (result.rows.len != 1) return 3;
    const cell = result.rows[0][0] orelse return 4;
    process.print(cell);
    process.print("\n");
    return 0;
}
```

Connects to a local server (arguments: host, port, user, database, password, timeout; `null` means no password and no timeout), runs a query, and prints the first cell. Needs a running server that accepts that user.

### Key API

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `connect(host, port, user, database, password, timeout)` | open a connection, channel binding off | `PgError` | the `Connection` owns the socket |
| `connectWithOptions(options)` | same, with `ConnectOptions` (`channel_binding`, `tls`, ...) | `PgError` | same |
| `Connection.query(allocator, sql)` | simple query, returns a `Result` | `PgError` | **owned** `Result` |
| `Connection.queryParams(allocator, sql, params)` | `$1`, `$2` placeholders with text parameters | `PgError` | owned `Result` |
| `Connection.exec` / `execParams` | run, return only the command tag | `PgError` | tag borrowed from the connection |
| `Connection.parameter(name)` | a server setting such as `server_version` | no | borrowed |
| `Connection.lastError()` / `clearError()` | SQLSTATE and message of the last failure | no | borrowed |
| `Connection.close()` | close; idempotent | no | releases it |
| `Result.rows` | `rows[row][column]`, each cell `?[]u8`; `null` is SQL NULL | n/a | owned |
| `Result.columns`, `Result.tag` | column metadata, command tag such as `INSERT 0 1` | n/a | owned |
| `Result.columnIndex(name)` | column position by name | `null` if absent | no |
| `Result.deinit(allocator)` | free every byte; pass the allocator used for the query | no | frees it |

`PgError` is `ServerError`, `Connect`, `Protocol`, `Closed`, `OutOfMemory`, `Timeout`, `UnsupportedAuth`, `UnsupportedSaslMechanism`, `PasswordRequired`, or `ScramError`. After `ServerError`, call `lastError()` for the server's message.

`channel_binding` is `.disable` (plain SCRAM, the default), `.prefer` (use `-PLUS` when the server offers it and binding data exists, else fall back), or `.require` (fail with `UnsupportedAuth` rather than downgrade).

### Pitfalls

- Free every `Result` with the allocator that made it, once.
- Values arrive as text. Parse integers and dates yourself.
- `null` and an empty string are different cells.

## Redis

`redis` is a client for the Redis RESP2 protocol. A *command* is an array of byte strings (`SET`, `key`, `value`); a *reply* is one of five shapes: simple string, error, integer, bulk string (which may be null), or an array of replies.

### A first example

```ara
const process = @import("runtime.process");
const redis = @import("redis");

pub fn main(app: *process.App) u8 {
    var client = redis.Client.connect("127.0.0.1", 6379, null) catch return 1;
    client.set(app.allocator, "greeting", "hello") catch return 2;
    const value = client.get(app.allocator, "greeting") catch return 3;
    if (value) |text| {
        process.print(text);
        process.print("\n");
        if (text.len > 0) {
            app.allocator.free(u8, text);
        }
    }
    client.quit();
    return 0;
}
```

Stores a key, reads it back, prints `hello`, and says goodbye. Needs a Redis server on the default port.

### Key API

| Name | What it does | Can fail | Allocates / owns |
| --- | --- | --- | --- |
| `Client.connect(host, port, timeout)` | open a connection | `RedisError` | the `Client` owns the socket |
| `get` / `set` / `del` / `incr` | typed helpers; `get` returns `?[]u8`, `del` and `incr` return `i64` | `RedisError` | `get` result is owned |
| `auth` / `selectDb` / `ping` | session setup (`select` is a reserved word, so `selectDb`) | `RedisError` | no |
| `command(allocator, argv)` and `commandArgv2` / `3` / `4` | send one command, read its `Reply` | `RedisError` | owned `Reply` |
| `send` / `send2` / `send3` / `send4`, then `readReply` | pipelining: write many, then read in order | `RedisError` | `Reply` owned |
| `Reply.kind()`, `text()`, `asBulk()`, `asInt()`, `asArray()` | inspect a reply | no | borrowed views |
| `Reply.deinit(allocator)` | free a reply and everything in it | no | frees it |
| `encode(argv, dest)` | encode a command into your buffer | `RedisError` | no; never allocates |
| `quit()` / `quitSync(allocator)` / `close()` | say goodbye / wait for the answer / close; idempotent | `quitSync` can fail | releases the socket |

`RedisError` is `ConnectFailed`, `ProtocolError`, `ServerError`, `Timeout`, `OutOfMemory`, or `Closed`. The typed helpers turn a Redis error reply into `error.ServerError`; the generic `command` and `readReply` return a `.failure` reply so you can read its message before freeing it.

**Pipelining.** Replies arrive in order on one connection, so you can `send` several commands and then call `readReply` the same number of times. That saves a network round trip per command.

**Limits.** A line is at most 8 KiB, a bulk string at most 64 MiB, an array at most 1 Mi elements, and nesting at most 32 deep. Sizes are checked before any allocation.

### Pitfalls

- A null bulk (`get` on a missing key returns `null`) is different from an empty string.
- An empty bulk is not an allocation: do not free a zero-length value.
- Free a `Reply` once, on the top-level reply; it frees its elements.

## Testing without a server

The package tests in the repository run each client against a stub server on a loopback socket in the same program: a worker thread speaks just enough of the protocol. Use the same idea to test your code without installing PostgreSQL or Redis.

## Status

These packages have no capability-registry entry of their own, so this page makes no stability claim. See the [capability registry](/docs/status) for the language and runtime they rely on.

## Full API

[sqlite](/docs/api/generated/packages/sqlite), [pg](/docs/api/generated/packages/pg), [redis](/docs/api/generated/packages/redis).

Related: [Packages overview](/docs/api/packages), [std.net](/docs/api/std/net).
