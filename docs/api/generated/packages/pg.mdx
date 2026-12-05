---
title: "pg"
description: "Generated API reference for pg."
sidebar:
  label: "pg"
---

# API Reference: `pg`

Source: `pg/src/lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

PostgreSQL v3 wire-protocol client (pure Ara, no C shims and no `trust`
pointer boundary; no public API exposes a raw `[*c]`).

Speaks the frontend/backend protocol, version 3.0, over `std.net.TcpStream`:

- StartupMessage carrying `user`, `database`, `application_name`, and
`client_encoding`.
- AuthenticationOk, AuthenticationCleartextPassword, and
AuthenticationMD5Password (the MD5 composition uses `std.crypto.crypto`).
- SASL/SCRAM-SHA-256 and SCRAM-SHA-256-PLUS (RFC 5802, RFC 7677): the GS2
header, client-first, server-first parsing, PBKDF2-HMAC-SHA256 salted
password, client-final with proof, and server-signature verification.
PostgreSQL 14+ defaults `password_encryption` to `scram-sha-256`, so this
is the common out-of-the-box path. Passwords are prepared with full
RFC 4013 SASLprep (mapping, NFKC delegated to `std.text.unicode`,
prohibited/unassigned, bidirectional).
Channel binding (`p=tls-server-end-point`, RFC 5929) is available through
`connectWithOptions`: the caller either supplies the certificate-hash
binding data directly, or attaches a caller-owned `std.net.tls` session
via `ConnectOptions.tls` and the client derives `tls-server-end-point`
from the negotiated peer certificate itself. Setting
`channel_binding` to `.require` fails loudly rather than downgrading.
- Simple `Query`, plus the extended path Parse / Bind / Describe / Execute /
Sync with text parameter formats and text result formats.
- RowDescription, DataRow (SQL NULL is preserved as `null`), CommandComplete
tags, EmptyQueryResponse, ParameterStatus, BackendKeyData, NoticeResponse
(ignored), ReadyForQuery, and ErrorResponse decoded into SQLSTATE plus
message.

Platform scope: any hosted target that provides `std.net.socket`. The client
is blocking and synchronous.

Ownership:
- `query` and `queryParams` return a `Result` whose column names, field
values, row arrays, and command tag are copied out of the wire frames and
owned by the caller; `Result.deinit(allocator)` frees every byte with the
same allocator.
- `parameter`, `lastError`, and the `exec`/`execParams` command tags are
borrowed from connection-owned fixed buffers and stay valid until the next
statement (or the next error).
- `Connection.close` is idempotent and `drop fn` calls it.

Not implemented, and documented follow-ups: binary parameter/result formats,
COPY streaming, in-client SSLRequest TLS negotiation (attach an
already-upgraded `std.net.tls` session through `ConnectOptions.tls`
instead), and protocol v2.

An authentication method this client does not implement fails with
`error.UnsupportedAuth` (non-SASL) or `error.UnsupportedSaslMechanism`
(SASL without `SCRAM-SHA-256`), and `lastAuthDiagnostic` names the requested
method/mechanisms. A missing password fails with `error.PasswordRequired`.

Complete, hermetic, runnable example: a scripted stub backend runs on a worker
thread while a real client talks to it over loopback (`127.0.0.1`, no network).
The stub performs the StartupMessage exchange (AuthenticationOk,
ParameterStatus, BackendKeyData, ReadyForQuery) and answers one simple `Query`
with a one-column, one-row result set; the client checks the borrowed
parameter, the owned `Result`, the command tag, and idempotent `close`.
Compile and run with `araba main.ara out && ./out`; the program exits `42` when
every assertion holds. (The worker's argument struct is declared `pub` because
a private struct passed to `Io.concurrent` currently fails with A4008 pointing
into `std`.)

```ara
const pg = @import("pg");
const net = @import("std.net.socket");
const alloc = @import("std.mem.alloc");
const time = @import("std.time.time");
const str = @import("std.text.str");
const endian = @import("std.mem.endian");
const concurrency = @import("std.sync.concurrency");

const PROTOCOL_VERSION: u32 = 196608;
const MSG_AUTH: u8 = 82; // 'R'
const MSG_PARAMETER_STATUS: u8 = 83; // 'S'
const MSG_BACKEND_KEY: u8 = 75; // 'K'
const MSG_READY_FOR_QUERY: u8 = 90; // 'Z'
const MSG_QUERY: u8 = 81; // 'Q'
const MSG_ROW_DESCRIPTION: u8 = 84; // 'T'
const MSG_DATA_ROW: u8 = 68; // 'D'
const MSG_COMMAND_COMPLETE: u8 = 67; // 'C'
const MSG_TERMINATE: u8 = 88; // 'X'
const READY_IDLE: u8 = 73; // 'I'

pub const ServerArgs = struct {
listener: *net.TcpListener,
};

const Writer = struct {
buf: []u8,
pos: usize,

fn init(buf: []u8) Writer {
return Writer { .buf = buf, .pos = 0 };
}

fn u16(self: *Writer, value: u16) void {
self.buf[self.pos] = @truncate(u8, value >> 8);
self.buf[self.pos + 1] = @truncate(u8, value);
self.pos = self.pos + 2;
}

fn i16(self: *Writer, value: i16) void {
self.u16(@truncate(u16, value));
}

fn u32(self: *Writer, value: u32) void {
self.buf[self.pos] = @truncate(u8, value >> 24);
self.buf[self.pos + 1] = @truncate(u8, value >> 16);
self.buf[self.pos + 2] = @truncate(u8, value >> 8);
self.buf[self.pos + 3] = @truncate(u8, value);
self.pos = self.pos + 4;
}

fn i32(self: *Writer, value: i32) void {
self.u32(@truncate(u32, value));
}

fn bytes(self: *Writer, value: []const u8) void {
var i: usize = 0;
while (i < value.len) {
self.buf[self.pos + i] = value[i];
i = i + 1;
}
self.pos = self.pos + value.len;
}

fn cstring(self: *Writer, value: []const u8) void {
self.bytes(value);
self.buf[self.pos] = 0;
self.pos = self.pos + 1;
}
};

fn readExact(stream: *net.TcpStream, dest: []u8) bool {
var off: usize = 0;
while (off < dest.len) {
const n = stream.read(dest[off..]);
if (n == 0) {
return false;
}
off = off + n;
}
return true;
}

fn sendMessage(stream: *net.TcpStream, kind: u8, payload: []const u8) bool {
var header: [5]u8 = [0, 0, 0, 0, 0];
header[0] = kind;
const length: u32 = @truncate(u32, payload.len + 4);
header[1] = @truncate(u8, length >> 24);
header[2] = @truncate(u8, length >> 16);
header[3] = @truncate(u8, length >> 8);
header[4] = @truncate(u8, length);
stream.writeAll(header[..]) catch {
return false;
};
if (payload.len > 0) {
stream.writeAll(payload) catch {
return false;
};
}
return true;
}

fn readMessage(stream: *net.TcpStream, kind: *u8, payload: []u8, plen: *usize) bool {
var header: [5]u8 = undefined;
if (!readExact(stream, header[..])) {
return false;
}
kind.* = header[0];
const length = endian.readU32Be(header[1..5]) orelse return false;
if (length < 4) {
return false;
}
const n: usize = @truncate(usize, length - 4);
if (n > payload.len) {
return false;
}
if (n > 0 and !readExact(stream, payload[0..n])) {
return false;
}
plen.* = n;
return true;
}

fn readStartup(stream: *net.TcpStream) bool {
var lenbuf: [4]u8 = [0, 0, 0, 0];
if (!readExact(stream, lenbuf[..])) {
return false;
}
const length = endian.readU32Be(lenbuf[..]) orelse return false;
if (length < 8 or length > 1024) {
return false;
}
var body: [1024]u8 = undefined;
const n: usize = @truncate(usize, length - 4);
if (!readExact(stream, body[0..n])) {
return false;
}
const protocol = endian.readU32Be(body[0..4]) orelse return false;
return protocol == PROTOCOL_VERSION;
}

fn sendAuthOk(stream: *net.TcpStream) bool {
var payload: [4]u8 = [0, 0, 0, 0];
return sendMessage(stream, MSG_AUTH, payload[..]);
}

fn sendParameterStatus(stream: *net.TcpStream, name: []const u8, value: []const u8) bool {
var buf: [128]u8 = undefined;
var writer = Writer.init(buf[..]);
writer.cstring(name);
writer.cstring(value);
return sendMessage(stream, MSG_PARAMETER_STATUS, buf[0..writer.pos]);
}

fn sendBackendKey(stream: *net.TcpStream, pid: i32, secret: i32) bool {
var buf: [8]u8 = undefined;
var writer = Writer.init(buf[..]);
writer.i32(pid);
writer.i32(secret);
return sendMessage(stream, MSG_BACKEND_KEY, buf[0..writer.pos]);
}

fn sendReady(stream: *net.TcpStream, status: u8) bool {
var payload: [1]u8 = [status];
return sendMessage(stream, MSG_READY_FOR_QUERY, payload[..]);
}

fn sendRowDescription(stream: *net.TcpStream) bool {
var buf: [64]u8 = undefined;
var writer = Writer.init(buf[..]);
writer.u16(1);
writer.cstring("n");
writer.u32(0);
writer.i16(0);
writer.u32(20); // int8
writer.i16(8);
writer.i32(-1);
writer.i16(0);
return sendMessage(stream, MSG_ROW_DESCRIPTION, buf[0..writer.pos]);
}

fn sendDataRow(stream: *net.TcpStream) bool {
var buf: [16]u8 = undefined;
var writer = Writer.init(buf[..]);
writer.u16(1);
writer.i32(1);
writer.bytes("7");
return sendMessage(stream, MSG_DATA_ROW, buf[0..writer.pos]);
}

fn sendCommandComplete(stream: *net.TcpStream, tag: []const u8) bool {
var buf: [64]u8 = undefined;
var writer = Writer.init(buf[..]);
writer.cstring(tag);
return sendMessage(stream, MSG_COMMAND_COMPLETE, buf[0..writer.pos]);
}

fn serverMain(args: ServerArgs) u8 {
var stream = args.listener.accept() catch {
return 10;
};
stream.setReadTimeout(time.Duration.fromMillis(5000)) catch {
return 11;
};

if (!readStartup(&stream)) {
return 12;
}
if (!sendAuthOk(&stream)) {
return 13;
}
if (!sendParameterStatus(&stream, "server_version", "16.4")) {
return 14;
}
if (!sendBackendKey(&stream, 4242, 9090)) {
return 15;
}
if (!sendReady(&stream, READY_IDLE)) {
return 16;
}

var kind: u8 = 0;
var payload: [1024]u8 = undefined;
var plen: usize = 0;
if (!readMessage(&stream, &kind, payload[0..], &plen)) {
return 17;
}
if (kind != MSG_QUERY) {
return 18;
}
if (!sendRowDescription(&stream)) {
return 19;
}
if (!sendDataRow(&stream)) {
return 20;
}
if (!sendCommandComplete(&stream, "SELECT 1")) {
return 21;
}
if (!sendReady(&stream, READY_IDLE)) {
return 22;
}

if (!readMessage(&stream, &kind, payload[0..], &plen)) {
return 23;
}
if (kind != MSG_TERMINATE) {
return 24;
}
stream.close();
return 0;
}

fn runClient(port: u16, allocator: *const dyn alloc.Allocator) u8 {
var conn = pg.connect("127.0.0.1", port, "araba", "testdb", "secret", time.Duration.fromMillis(5000)) catch {
return 1;
};

if (conn.readyStatus() != READY_IDLE) {
conn.close();
return 2;
}
if (conn.backendPid() != 4242) {
conn.close();
return 3;
}
const version = conn.parameter("server_version") orelse {
conn.close();
return 4;
};
if (!str.eql(version, "16.4")) {
conn.close();
return 5;
}

var result = conn.query(allocator, "SELECT n FROM t") catch {
conn.close();
return 6;
};
if (result.columns.len != 1 or result.rows.len != 1) {
result.deinit(allocator);
conn.close();
return 7;
}
if (!str.eql(result.columns[0].name, "n") or result.columns[0].type_oid != 20) {
result.deinit(allocator);
conn.close();
return 8;
}
const field = result.rows[0][0] orelse {
result.deinit(allocator);
conn.close();
return 9;
};
if (!str.eql(field, "7")) {
result.deinit(allocator);
conn.close();
return 10;
}
const tag_ok = str.eql(result.tag, "SELECT 1");
result.deinit(allocator);
if (!tag_ok) {
conn.close();
return 11;
}

conn.close();
conn.close();
return 0;
}

pub fn main() u8 {
var listener = net.TcpListener.bind("127.0.0.1", 0, 1) catch {
return 1;
};
const port = listener.localPort();
if (port == 0) {
listener.close();
return 2;
}

const mi = alloc.SmpAllocator {};
const a: *const dyn alloc.Allocator = &mi;
var threaded = concurrency.ThreadedIo { .allocator = a };
const io: *const dyn concurrency.Io = &threaded;

var server = io.concurrent(ServerArgs, u8, serverMain, ServerArgs { .listener = &listener }) catch {
listener.close();
return 3;
};

const client_rc = runClient(port, a);
const server_rc = server.await();
listener.close();
if (client_rc != 0) {
return 100 + client_rc;
}
if (server_rc != 0) {
return 150 + server_rc;
}
return 42;
}
```

---

## Structs

### `const PgServerError = struct`

Decoded ErrorResponse fields. `message` is borrowed from the connection's
fixed last-error buffer: it stays valid until the next statement fails (or
`clearError`), and never outlives the connection.


**Fields:**

- `code`
- `message`

### `const ConnectOptions = struct`

Options accepted by `connectWithOptions`. `connect(host, port, user,
database, password, timeout)` is the same call with `channel_binding`
`.disable` and no binding data.


**Fields:**

- `host`
- `port`
- `user`
- `database`
- `password`
- `timeout`
- `channel_binding`
- `channel_binding_data`
- `tls`

### `const Column = struct`

One result-set column from RowDescription.


**Fields:**

- `name`
- `type_oid`
- `table_oid`
- `column_id`
- `type_size`
- `type_modifier`
- `format`

### `const Result = struct`

One decoded result set. Every byte (column names, field values, the row
arrays, and the command tag) is copied out of the wire frames and owned by
the `Result`; `deinit` releases all of it with one allocator. SQL NULL is
`null`, distinct from an empty string.


**Fields:**

- `columns`
- `rows`
- `tag`

**Methods:**

- `fn deinit(...)`

  Free every owned byte (column names, every field value, the row
  arrays, and the tag). Call exactly once, with the allocator passed to
  the `query`/`queryParams` that produced this result.

- `fn columnIndex(...)`

  Index of the first column named `name` (`name` borrowed; compared
  byte-for-byte), or `null` when no column matches. Use it to turn a
  column name into the index accepted by `Result.rows`.


### `const Connection = struct`

An authenticated PostgreSQL connection, including the startup parameters.

Create with `Connection.connect` (or the free `connect` wrapper). Statements
take the caller's allocator; `query`/`queryParams` return an owned `Result`,
while `parameter`, `lastError`, and `exec` tags are borrowed from
connection-owned fixed buffers. `close` is idempotent and `drop fn` calls
it; the socket handle is never exposed as `[*c]`. When the connection runs
over a caller-owned `ConnectOptions.tls` session, `close` stops using the
session but does not close it — the caller keeps ownership.


**Fields:**

- `stream`
- `tls_session`
- `open`
- `process_id`
- `secret_key`
- `params`
- `param_count`
- `ready`
- `err_code`
- `err_message`
- `err_message_len`
- `has_error`
- `tag_buf`
- `tag_len`
- `cbind_buf`
- `cbind_len`
- `cbind_derived`

**Methods:**

- `fn close(...)`

  Close the connection. Idempotent: it sends Terminate (best-effort),
  closes the socket, and marks the connection closed; a second call, or
  `drop` after an explicit close, is a no-op. Later statements fail with
  `error.Closed`. A caller-owned TLS session is left open for the caller
  to close.

- `fn backendPid(...)`

  Backend process ID from BackendKeyData (`0` before it arrives). Useful
  together with `backendSecret` for a CancelRequest.

- `fn backendSecret(...)`

  Cancel secret from BackendKeyData (`0` before it arrives).

- `fn readyStatus(...)`

  Transaction status from the last ReadyForQuery: `READY_IDLE`,
  `READY_IN_TRANSACTION`, or `READY_FAILED_TRANSACTION`.

- `fn parameter(...)`

  Value of a runtime parameter reported by ParameterStatus
  (`server_version`, `client_encoding`, ...), or `null` when unknown.
  `name` is borrowed; the returned view is borrowed from connection-owned
  storage and stays valid while the connection lives.

- `fn lastError(...)`

  Most recent ErrorResponse, or `null` when no statement has failed since
  the last `clearError` (or since connecting). The message view is
  borrowed from connection-owned storage (truncated at 512 bytes) and
  stays valid until the next statement fails.

- `fn clearError(...)`

  Drop the stored server error (the connection remains usable). After
  this, `lastError` returns `null` until another statement fails.

- `fn query(...)`

  Run `sql` through the simple Query protocol and decode the result set.

  - `allocator` (borrowed, `*const dyn Allocator`): used for the request
  buffer and every byte of the returned `Result`.
  - `sql` (borrowed): one or more `;`-separated statements.

  The caller owns the returned `Result` and frees it with `deinit` using
  the same allocator. Fails with `error.Closed` when the connection is
  closed, `error.ServerError` on ErrorResponse (see `lastError`),
  `error.Protocol`, `error.Timeout`, or `error.OutOfMemory`.

- `fn queryParams(...)`

  Run `sql` through the extended protocol with text-format parameters
  (`$1`, `$2`, ...) using the unnamed statement and portal.

  - `allocator` (borrowed): request buffer and returned `Result` storage.
  - `sql` (borrowed): a single statement with `$n` placeholders.
  - `params` (borrowed): one text value per placeholder, in order.

  The caller owns the returned `Result`. Errors match `query`; a
  parameter count mismatch is reported by the server as
  `error.ServerError`.

- `fn exec(...)`

  Run `sql` and return only its CommandComplete tag (`SELECT 2`,
  `INSERT 0 1`, ...). The result set is decoded and freed internally.

  The tag is borrowed from connection-owned storage (truncated at 128
  bytes) and stays valid until the next statement. Errors match `query`.

- `fn execParams(...)`

  Extended-protocol `exec`: like `exec`, but with text parameters passed
  as `$1`, `$2`, ... `. The tag is borrowed from connection-owned storage
  and stays valid until the next statement.

- `fn connect(...)`

  Connect, run the StartupMessage exchange, and authenticate.

  - `host` (borrowed `[:0]const u8`): NUL-terminated hostname or IP.
  - `port` (by value): TCP port.
  - `user`, `database` (borrowed): startup parameters.
  - `password` (borrowed optional): required when the server requests
  cleartext, MD5, or SASL/SCRAM-SHA-256 authentication; `null` then
  fails with `error.PasswordRequired`.
  - `timeout` (borrowed optional): bounds the TCP connect and every
  subsequent socket wait; `null` blocks.

  Returns an owned, authenticated `Connection`. Fails with
  `error.Connect` when the socket cannot be opened or tuned,
  `error.Timeout`, `error.ServerError` on an ErrorResponse during
  startup, `error.UnsupportedAuth`/`error.UnsupportedSaslMechanism` for a
  method this client does not implement (see `lastAuthDiagnostic`),
  `error.PasswordRequired`, `error.ScramError` for a failed SCRAM
  exchange, or `error.Protocol`.

- `fn connectWithOptions(...)`

  Connect with the full option set, including channel binding. See
  `ConnectOptions`; `connect` is the six-argument shorthand with
  `channel_binding` `.disable`.

  Fails with the same errors as `connect`. When channel binding is
  requested but unavailable (the server does not offer
  `SCRAM-SHA-256-PLUS`, or no `channel_binding_data` was supplied), it
  fails with `error.UnsupportedAuth` and `lastAuthDiagnostic` names the
  requirement rather than downgrading to plain `SCRAM-SHA-256`.

- `fn parameterSlot(...)`
- `fn startup(...)`
- `fn awaitReady(...)`

  Read startup frames until ReadyForQuery, answering the supported
  authentication requests.

- `fn sendPasswordCleartext(...)`
- `fn sendPasswordMd5(...)`
- `fn scramExchange(...)`

  SASL/SCRAM exchange (RFC 5802, RFC 7677), entered from the
  AuthenticationSASL frame. `mechanics` is the mechanism list from the
  server (`payload[4..]`, NUL-separated and ending in an extra NUL).

  Mechanism selection follows `options.channel_binding`:

  - `.require` needs `SCRAM-SHA-256-PLUS` and channel-binding data;
  - `.prefer` selects `-PLUS` when both are available;
  - `.disable` never selects `-PLUS`.

  When channel binding is required but unavailable this fails with
  `error.UnsupportedAuth` and `lastAuthDiagnostic` names the requirement;
  a mechanism list with no usable SCRAM mechanism fails with
  `error.UnsupportedSaslMechanism` (listing the offered mechanisms).

  On return the server's AuthenticationSASLFinal has been received and
  its verifier matched; the caller's loop then reads AuthenticationOk.

- `fn sendTerminate(...)`
- `fn storeParameter(...)`
- `fn storeBackendKey(...)`
- `fn storeTag(...)`
- `fn storeError(...)`
- `fn exchange(...)`
- `fn collect(...)`
- `fn collectInto(...)`
- `fn handleFrame(...)`

  Handle one backend message. Returns `true` once ReadyForQuery is
  reached. `payload` is borrowed and must not be retained.

- `fn readExact(...)`
- `fn writeAll(...)`
- `fn readFrame(...)`

  Read one frame into an exact-size allocation owned by the caller.

- `fn readFrameBorrowed(...)`

  Read one frame into `dest` (used before an allocator is available).


### `const ParamSlot = struct`

One ParameterStatus slot (fixed inline storage: no heap in Connection).
Names longer than 48 bytes and values longer than 256 bytes are
truncated. Public only so the `Connection` field may expose it.


**Fields:**

- `name`
- `name_len`
- `value`
- `value_len`

### `const Frame = struct`

Owning frame read into an exact-size allocation.


**Fields:**

- `kind`
- `owner`
- `payload`

### `const BorrowedFrame = struct`

Borrowing frame read into caller scratch.


**Fields:**

- `kind`
- `payload`

### `const Draft = struct`

Draft result under construction. Owns every decoded byte; `deinit` frees
the whole draft, and `finish` transfers ownership into a `Result`.


**Fields:**

- `allocator`
- `columns`
- `rows`
- `tag`

**Methods:**

- `fn new(...)`
- `fn deinit(...)`
- `fn finish(...)`

  Allocate the exact-size row array, transfer column/tag ownership into
  a `Result`, and reset the internal list. On failure the draft still
  owns everything and the caller must `deinit` it.

- `fn setColumns(...)`
- `fn setTag(...)`
- `fn addRow(...)`

### `const Writer = struct`

**Fields:**

- `buf`
- `pos`

**Methods:**

- `fn init(...)`
- `fn remaining(...)`
- `fn putU8(...)`
- `fn putU16(...)`
- `fn putU32(...)`
- `fn putBytes(...)`
- `fn putCString(...)`

### `const Cursor = struct`

**Fields:**

- `data`
- `pos`

**Methods:**

- `fn new(...)`
- `fn remaining(...)`
- `fn readU8(...)`
- `fn readU16(...)`
- `fn readI16(...)`
- `fn readU32(...)`
- `fn readI32(...)`
- `fn readBytes(...)`
- `fn readCString(...)`

## Functions

### `fn setAuthDiagnostic(`text`)`

### `fn lastAuthDiagnostic(``)`

Diagnostic for the most recent failed `connect`, or `null` when
authentication did not fail for an unsupported method. The returned view is
borrowed from thread-local storage and stays valid until the next `connect`
on the same thread; it names the server's requested authentication method
or SASL mechanism.


### `fn clearAuthDiagnostic(``)`

Drop the stored authentication diagnostic. Useful before a `connect` when
the previous diagnostic should not be mistaken for the next result.


### `fn channelBindingName(`policy`)`

Case name of the channel-binding policy for structured logs.


### `fn connect(`host, port, user, database, password, timeout`)`

Convenience wrapper for `Connection.connect` with identical parameters,
ownership, and errors. Prefer `Connection.connect` when you already have
the type in scope.


### `fn connectWithOptions(`options`)`

Convenience wrapper for `Connection.connectWithOptions` (channel binding
policy and binding data). Prefer `Connection.connectWithOptions` when you
already have the type in scope.


### `fn mapNetError(`err`)`

### `fn mapTlsError(`err`)`

Map a `std.net.tls` transport failure onto the wire error set.
Any session-level failure (read, write, verification, peer-close) is a
connection loss as far as the protocol state machine is concerned.


### `fn buildSimpleQuery(`allocator, sql`)`

Build the simple Query message; ownership passes to the caller.


### `fn encodeSimpleQuery(`dest, sql`)`

### `fn buildExtendedRequest(`allocator, sql, params`)`

Build Parse/Bind/Describe/Execute/Sync as one buffer; ownership passes to
the caller.


### `fn extendedRequestSize(`sql, params`)`

### `fn encodeExtendedRequest(`dest, sql, params`)`

### `fn decodeRowDescription(`allocator, payload`)`

Decode RowDescription into a fully owned column array.


### `fn decodeOneColumn(`allocator, cursor`)`

### `fn decodeDataRow(`allocator, payload`)`

Decode DataRow into a fully owned field array; `null` marks SQL NULL.


### `fn decodeOneField(`allocator, cursor`)`

### `fn setAuthDiagnosticForType(`auth_type`)`

Record a human-readable authentication diagnostic for a non-SASL
authentication type, naming the method when it is one we recognize.


### `fn startsWith(`haystack, prefix`)`

### `fn scanScramMechanisms(`mechanics, offers_plain, offers_plus`)`

Record which SCRAM mechanisms the server's SASL mechanism list offers.
`mechanics` is NUL-separated and ends with an extra NUL.


### `fn listSaslMechanisms(`mechanics, dest`)`

Render the mechanism list as `A, B, C` into `dest` (truncated) and return
the written length, for `lastAuthDiagnostic`.


### `fn parseDecimal(`value`)`

### `fn parseServerFirst(`server_first, client_nonce, nonce_out, nonce_len, salt_out, salt_len, iterations_out`)`

Parse `server-first-message` (`r=<nonce>,s=<base64 salt>,i=<iterations>`).
The server nonce must extend the client nonce (RFC 5802 section 5.1).


### `fn parseServerFinal(`payload, verifier_out, verifier_len`)`

Parse `server-final-message`. Either yields the base64-decoded verifier in
`verifier_out`, or records the server's `e=` error text and fails.


### `fn utf8IsValid(`data`)`

### `fn isMappedToNothing(`cp`)`

RFC 3454 table B.1 ("commonly mapped to nothing").


### `fn isNonAsciiSpace(`cp`)`

RFC 3454 table C.1.2 ("non-ASCII space characters"), mapped to U+0020.


### `fn saslprep(`dest, password`)`

RFC 4013 SASLprep, the RFC 3454 algorithm with the RFC 4013 profile:

- a password that is not valid UTF-8 is used verbatim (PostgreSQL's
fallback for legacy byte passwords);
- table B.1 code points map to nothing; C.1.2 non-ASCII spaces map to
U+0020 (step 1, mapping);
- the mapped string is normalized to NFKC by delegating to
`std.text.unicode.normalizeNfkc` (step 2; `pg` embeds no
Unicode normalization table of its own);
- prohibited output (C.1.2, C.2.1, C.2.2, C.3-C.9) and A.1 unassigned code
points are rejected (step 3, over the generated RFC 3454 profile tables
in `saslprep_profile`);
- the RFC 3454 section 6 bidirectional rules are enforced (step 4).

Returns the byte length written to `dest`; the caller owns `dest`.


### `fn encodeSaslInitialResponse(`dest, mechanism, initial`)`

SASLInitialResponse (`p`): mechanism name, initial-response length, bytes.


### `fn encodeSaslResponse(`dest, data`)`

SASLResponse (`p`): the client-final-message bytes, with no mechanism.


### `fn md5Password(`out, password, user, salt`)`

Compute the `md5` + hex AuthenticationMD5Password response.


### `fn allocBytes(`allocator, count`)`

### `fn allocColumns(`allocator, count`)`

### `fn allocRowSlots(`allocator, count`)`

### `fn allocFields(`allocator, count`)`

### `fn copyBytes(`dest, source`)`

### `fn copyTruncated(`dest, source`)`

Copy up to `dest.len` bytes and return the byte count written.


### `fn freeFields(`allocator, fields`)`

### `fn freeRow(`allocator, row`)`

### `fn freeColumnRange(`allocator, columns`)`

### `fn freeColumnArray(`allocator, columns`)`

## Enums

### `const ChannelBinding = enum`

- `.disable`
- `.prefer`
- `.require`

## Submodules

- [`pg.saslprep_profile`](/docs/api/generated/packages/pg/saslprep_profile)

