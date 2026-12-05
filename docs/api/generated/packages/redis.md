---
title: "redis"
description: "Generated API reference for redis."
sidebar:
  label: "redis"
---

# API Reference: `redis`

Source: `redis/src/lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Redis RESP2 client over TCP — pure Ara, no C shims and no `...`
boundary; every decoded value is an Ara slice and no public API exposes a raw
`[*c]` pointer.

Import the `redis` package in your app's `araba.aon` dependencies and bind a
connection with `Client.connect`. The wire layer is RESP2: commands are arrays
of bulk strings, and replies are simple strings (`+`), errors (`-`), integers
(`:`), bulk strings (`$`, with a distinct null bulk `$-1\r\n`), and arrays
(`*`, recursive, with a distinct null array `*-1\r\n`). Everything is validated
strictly: CRLF framing, decimal digits and integer ranges, declared lengths and
array counts before any allocation, and a configurable recursion depth.

Platform scope: any hosted target that provides `std.net.socket`. The client is
blocking and synchronous.

Ownership and zero copy:
- Every decoded text payload (simple string, error text, bulk string) is an
owned copy allocated from the allocator the caller passes to
`command`/`readReply`. Nothing inside a `Reply` is zero-copy;
`Reply.deinit(allocator)` releases all of it recursively, arrays included.
- A null bulk is `Reply.bulk == null`; an empty bulk is a non-null zero-length
slice that is not an allocation (never free it). The same holds for a null
array versus an empty array.
- `encode` borrows its `argv` only for the duration of the call, and `send`
writes the arguments straight to the socket. Command encoding never
allocates, so arbitrarily large values can be sent.

Pipelining: the client is synchronous and ordered. `send` writes one command
and returns immediately; `readReply` reads the next reply. Send N commands,
then read N replies — RESP2 guarantees in-order responses on a single
connection. `command` is exactly `send` followed by `readReply`.

Limits (client policy, checked before allocating): line (simple string / error
/ length header) 8 KiB, bulk payload 64 MiB, array 1 MiB elements, nesting
depth 32.

The `Client` is drop-managed: `close` is idempotent and `drop fn` calls it.

Complete, hermetic, runnable example: a scripted stub server runs on a worker
thread while a real client talks to it over loopback (`127.0.0.1`, no network).
It exercises `encode`, `connect`, `ping`, `set`, `get`, `incr`, a recursive
array reply, a null bulk reply, a pipelined pair (`send3`/`send2` plus two
`readReply` calls), and `quitSync`. Compile and run with
`araba main.ara out && ./out`; the program exits `42` when every assertion
holds.

```ara
const redis = @import("redis");
const net = @import("std.net.socket");
const alloc = @import("std.mem.alloc");
const time = @import("std.time.time");
const str = @import("std.text.str");
const concurrency = @import("std.sync.concurrency");

const CR: u8 = 13;
const LF: u8 = 10;

pub const ServerArgs = struct {
listener: *net.TcpListener,
};

/// Read a CRLF-terminated line into `buf`, CRLF stripped; null on EOF or
/// overflow.
fn readLine(stream: *net.TcpStream, buf: []u8) ?usize {
var pos: usize = 0;
while (true) {
var one: [1]u8 = [0];
const n = stream.read(one[0..]);
if (n == 0) {
return null;
}
if (one[0] == LF) {
if (pos > 0 and buf[pos - 1] == CR) {
return pos - 1;
}
return pos;
}
if (pos >= buf.len) {
return null;
}
buf[pos] = one[0];
pos = pos + 1;
}
}

fn readUnsigned(text: []const u8) ?usize {
if (text.len == 0) {
return null;
}
var value: usize = 0;
var at: usize = 0;
while (at < text.len) {
const ch = text[at];
if (ch < 48 or ch > 57) {
return null;
}
value = value * 10 + @truncate(usize, ch - 48);
at = at + 1;
}
return value;
}

/// Read one `$<len>\r\n<bytes>\r\n` bulk argument into `dest`.
fn readBulk(stream: *net.TcpStream, dest: []u8) ?usize {
var line: [32]u8 = undefined;
const header = readLine(stream, line[0..]) orelse return null;
if (header < 2 or line[0] != 36) {
return null;
}
const length = readUnsigned(line[1..header]) orelse return null;
if (length > dest.len) {
return null;
}
var pos: usize = 0;
while (pos < length) {
const n = stream.read(dest[pos..length]);
if (n == 0) {
return null;
}
pos = pos + n;
}
var tail: [2]u8 = [0, 0];
var at: usize = 0;
while (at < 2) {
const n = stream.read(tail[at..]);
if (n == 0) {
return null;
}
at = at + n;
}
if (tail[0] != CR or tail[1] != LF) {
return null;
}
return length;
}

fn copyInto(dest: []u8, source: []const u8) usize {
var at: usize = 0;
while (at < source.len and at < dest.len) {
dest[at] = source[at];
at = at + 1;
}
return at;
}

/// Serve one RESP2 command; returns false after QUIT or on EOF.
fn serve(stream: *net.TcpStream) bool {
var line: [32]u8 = undefined;
const header = readLine(stream, line[0..]) orelse return false;
if (header < 2 or line[0] != 42) {
return false;
}
const count = readUnsigned(line[1..header]) orelse return false;
if (count == 0) {
return false;
}
var name: [32]u8 = undefined;
const name_len = readBulk(stream, name[0..]) orelse return false;
var first: [64]u8 = undefined;
var first_len: usize = 0;
var index: usize = 1;
while (index < count) {
var scratch: [64]u8 = undefined;
const length = readBulk(stream, scratch[0..]) orelse return false;
if (index == 1) {
first_len = copyInto(first[0..], scratch[0..length]);
}
index = index + 1;
}
if (str.eql(name[0..name_len], "PING")) {
stream.writeAll("+PONG\r\n") catch {
return false;
};
return true;
}
if (str.eql(name[0..name_len], "SET")) {
stream.writeAll("+OK\r\n") catch {
return false;
};
return true;
}
if (str.eql(name[0..name_len], "GET")) {
if (str.eql(first[0..first_len], "missing")) {
stream.writeAll("$-1\r\n") catch {
return false;
};
return true;
}
stream.writeAll("$5\r\nhello\r\n") catch {
return false;
};
return true;
}
if (str.eql(name[0..name_len], "INCR")) {
stream.writeAll(":7\r\n") catch {
return false;
};
return true;
}
if (str.eql(name[0..name_len], "LRANGE")) {
stream.writeAll("*2\r\n$3\r\none\r\n$3\r\ntwo\r\n") catch {
return false;
};
return true;
}
if (str.eql(name[0..name_len], "QUIT")) {
stream.writeAll("+OK\r\n") catch {
return false;
};
return false;
}
stream.writeAll("-ERR unknown command\r\n") catch {
return false;
};
return true;
}

fn serverMain(args: ServerArgs) u8 {
var conn = args.listener.accept() catch {
return 10;
};
conn.setReadTimeout(time.Duration.fromMillis(5000)) catch {
return 11;
};
var running = true;
while (running) {
running = serve(&conn);
}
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

// Offline encoder check: `*2\r\n$3\r\nGET\r\n$1\r\nk\r\n` (20 bytes).
var codec_argv: [2][]const u8 = ["GET", "k"];
var encoded: [64]u8 = undefined;
const encoded_len = redis.encode(codec_argv[0..], encoded[0..]) catch {
listener.close();
_ = server.await();
return 4;
};
if (encoded_len != 20 or !str.eql(encoded[0..encoded_len], "*2\r\n$3\r\nGET\r\n$1\r\nk\r\n")) {
listener.close();
_ = server.await();
return 5;
}

var client = redis.Client.connect("127.0.0.1", port, time.Duration.fromMillis(5000)) catch {
listener.close();
_ = server.await();
return 6;
};
client.ping(a) catch {
client.close();
listener.close();
_ = server.await();
return 7;
};
client.set(a, "greeting", "hello") catch {
client.close();
listener.close();
_ = server.await();
return 8;
};

var reply = client.commandArgv2(a, "GET", "greeting") catch {
client.close();
listener.close();
_ = server.await();
return 9;
};
const value = reply.asBulk() orelse {
reply.deinit(a);
client.close();
listener.close();
_ = server.await();
return 10;
};
const got_ok = str.eql(value, "hello");
reply.deinit(a);
if (!got_ok) {
client.close();
listener.close();
_ = server.await();
return 11;
}

const counter = client.incr(a, "counter") catch {
client.close();
listener.close();
_ = server.await();
return 12;
};
if (counter != 7) {
client.close();
listener.close();
_ = server.await();
return 13;
}

var lrange: [4][]const u8 = ["LRANGE", "list", "0", "-1"];
var array_reply = client.command(a, lrange[0..]) catch {
client.close();
listener.close();
_ = server.await();
return 14;
};
const items = array_reply.asArray() orelse {
array_reply.deinit(a);
client.close();
listener.close();
_ = server.await();
return 15;
};
const array_ok = items.len == 2 and str.eql(items[0].asBulk() orelse "", "one") and str.eql(items[1].asBulk() orelse "", "two");
array_reply.deinit(a);
if (!array_ok) {
client.close();
listener.close();
_ = server.await();
return 16;
}

const missing = client.get(a, "missing") catch {
client.close();
listener.close();
_ = server.await();
return 17;
};
switch (missing) {
some => |bytes| {
if (bytes.len > 0) {
a.free(u8, bytes);
}
client.close();
listener.close();
_ = server.await();
return 18;
}
null => {}
}

// Pipelined pair: two sends, then the replies in order.
client.send3("SET", "pipe", "pv") catch {
client.close();
listener.close();
_ = server.await();
return 19;
};
client.send2("GET", "pipe") catch {
client.close();
listener.close();
_ = server.await();
return 20;
};
var first_reply = client.readReply(a) catch {
client.close();
listener.close();
_ = server.await();
return 21;
};
const first_ok = first_reply.kind() == .simple and str.eql(first_reply.text() orelse "", "OK");
first_reply.deinit(a);
if (!first_ok) {
client.close();
listener.close();
_ = server.await();
return 22;
}
var second_reply = client.readReply(a) catch {
client.close();
listener.close();
_ = server.await();
return 23;
};
const pipe_value = second_reply.asBulk() orelse {
second_reply.deinit(a);
client.close();
listener.close();
_ = server.await();
return 24;
};
const pipe_ok = str.eql(pipe_value, "hello");
second_reply.deinit(a);
if (!pipe_ok) {
client.close();
listener.close();
_ = server.await();
return 25;
}

client.quitSync(a) catch {
listener.close();
_ = server.await();
return 26;
};
const server_rc = server.await();
listener.close();
if (server_rc != 0) {
return 90 + server_rc;
}
return 42;
}
```

---

## Structs

### `const Client = struct`

A synchronous RESP2 connection.

`connect` performs no allocation. Every method that decodes a reply takes
the caller's allocator; the client itself has no ambient allocator. The
connection is ordered and supports pipelining: `send` writes one command
and returns; `readReply` reads the next reply; `command` is the two
together.

Ownership: decoded reply bytes are owned by the caller and freed with
`Reply.deinit`. Close with `close` (idempotent); `drop fn` calls it.


**Fields:**

- `stream`
- `is_open`
- `read_buf`
- `read_len`
- `read_pos`

**Methods:**

- `fn connect(...)`

  Connect to `host`:`port`, applying `timeout` (null blocks) as both the
  connect timeout and the socket read/write timeout. `TCP_NODELAY` is
  enabled on a best-effort basis.

- `fn isOpen(...)`

  `true` while the underlying socket is open. `close`/`quit`/`quitSync`
  and `drop` all clear it.

- `fn close(...)`

  Close the connection. Idempotent: later closes, drops, and
  `quit`/`quitSync` calls are no-ops.

- `fn send(...)`

  Write one command without reading its reply. Pair with `readReply`
  for pipelining.

  - `argv` (borrowed for the call only): the command and arguments.

  Never allocates; the arguments are written directly to the socket, so
  arbitrarily large values are fine. Fails with `error.Closed` when the
  connection is closed, `error.Timeout` on a write timeout, or
  `error.Closed` on any other write failure.

- `fn readReply(...)`

  Decode the next reply from the connection, in server order.

  - `allocator` (borrowed, `*const dyn Allocator`): used to copy decoded
  text/bulk/array payloads; the caller owns them and frees them with
  `Reply.deinit(allocator)`.

  Fails with `error.ProtocolError` on malformed RESP2 or a client limit,
  `error.OutOfMemory`, `error.Timeout`, or `error.Closed`.

- `fn command(...)`

  Send one command and read its reply (`send` then `readReply`). The
  returned `Reply` is owned by the caller; free it with
  `Reply.deinit(allocator)`. Use `send`/`readReply` directly when
  pipelining.

- `fn commandArgv2(...)`

  `command` for a two-argument command (`GET key`, `DEL key`, ...).
  Arguments are borrowed for the call only; the returned `Reply` is
  caller-owned.

- `fn commandArgv3(...)`

  `command` for a three-argument command (`SET key value`, ...).
  Arguments are borrowed for the call only; the returned `Reply` is
  caller-owned.

- `fn commandArgv4(...)`

  `command` for a four-argument command (`LRANGE key start stop`, ...).
  Arguments are borrowed for the call only; the returned `Reply` is
  caller-owned.

- `fn send2(...)`

  `send` for a two-argument command, for pipelined batches. Arguments
  are borrowed for the call only.

- `fn send3(...)`

  `send` for a three-argument command, for pipelined batches. Arguments
  are borrowed for the call only.

- `fn send4(...)`

  `send` for a four-argument command, for pipelined batches. Arguments
  are borrowed for the call only.

- `fn auth(...)`

  `AUTH password`, or `AUTH username password` when `username` is
  non-empty. Requires a `+OK` reply.

- `fn selectDb(...)`

  `SELECT db` (db must be non-negative). Requires a `+OK` reply.
  Named `selectDb` because `select` is a reserved keyword.

- `fn ping(...)`

  `PING`; requires the `+PONG` simple-string reply. Thin wrapper over
  `command` that frees the reply. Fails with `error.ServerError` on a
  RESP error and `error.ProtocolError` on any other reply shape.

- `fn get(...)`

  `GET key`. Returns an owned copy of the value, or null for the null
  bulk. Free a non-null value with `allocator.free(u8, value)` (a
  zero-length value is not an allocation and must not be freed).
  Thin wrapper over `command`/`Reply`.

- `fn set(...)`

  `SET key value` (no options); requires a `+OK` reply. `key`/`value` are
  borrowed for the call only. Thin wrapper; fails with
  `error.ServerError`/`error.ProtocolError` like `ping`.

- `fn del(...)`

  `DEL key`; returns the integer reply (rows removed). `key` is borrowed
  for the call only. Thin wrapper; fails with
  `error.ServerError`/`error.ProtocolError`.

- `fn incr(...)`

  `INCR key`; returns the integer reply (the new value). `key` is
  borrowed for the call only. Thin wrapper; fails with
  `error.ServerError`/`error.ProtocolError`.

- `fn quit(...)`

  Best-effort `QUIT`: write the command and close without waiting for
  the `+OK`. Never fails and is idempotent.

- `fn quitSync(...)`

  `QUIT` and read the `+OK` acknowledgement before closing. Idempotent;
  a failed send or read still closes the connection.

- `fn writeBytes(...)`
- `fn fill(...)`
- `fn readByte(...)`
- `fn readExact(...)`
- `fn readLine(...)`

  Read a CRLF-terminated line into `dest` (CRLF stripped). Strict: a
  bare LF without the preceding CR is a protocol error, as is a line
  longer than `dest`.

- `fn readCrlf(...)`
- `fn readLength(...)`
- `fn readReplyDepth(...)`

## Functions

### `fn encode(`argv, dest`)`

Encode `argv` as a RESP2 array of bulk strings into `dest`, returning the
number of bytes written.

- `argv` (borrowed for the call only): the command and its arguments in
wire order. The command name should be uppercase by convention.
- `dest` (borrowed, mutable): the output buffer; it must be large enough.

Nothing is allocated and no bytes are copied out, so arbitrarily large
values can be sent. Fails with `error.ProtocolError` when `dest` is too
small (no partial guarantee). The byte stream is identical to what
`Client.send` writes. `Client`/`Client.command` call this through `send`.


### `fn parseInteger(`text`)`

Parse a RESP integer token (`-?[0-9]+`), rejecting empty, signed-plus,
non-digit, and out-of-range inputs.


### `fn appendByte(`dest, at, byte`)`

### `fn appendBytes(`dest, at, bytes`)`

### `fn appendUnsigned(`dest, at, value`)`

### `fn appendCrlf(`dest, at`)`

### `fn writeUnsigned(`dest, value`)`

Write `value` as decimal digits into `dest` (assumed large enough) and
return the digit count.


### `fn emptyBytes(``)`

### `fn emptyReplies(``)`

### `fn copyBytes(`dest, source`)`

### `fn duplicateBytes(`allocator, source`)`

### `fn freeBytes(`allocator, bytes`)`

### `fn freeReplies(`allocator, items`)`

### `fn requireSimple(`reply, allocator, expected`)`

Free a `Reply` and require its text to equal `expected`.


### `fn requireInteger(`reply, allocator`)`

Free a `Reply` and return its integer payload.


## Enums

### `const ReplyKind = enum`

- `.simple`
- `.failure`
- `.integer`
- `.bulk`
- `.array`

