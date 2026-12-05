---
title: "std.net.ftp"
description: "Generated API reference for std.net.ftp."
sidebar:
  label: "std.net.ftp"
---

# API Reference: `std.net.ftp`

Source: `net/ftp.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

FTP client (RFC 959): control connection with multiline replies,
USER/PASS login, PWD/CWD navigation, PASV data connections, LIST/RETR
downloads into caller buffers, and STOR uploads — over plain TCP.
Public APIs never expose raw C pointers; socket I/O goes through `net`.
No C shims.

---

## Structs

### `const Config = struct`

**Fields:**

- `server`
- `port`
- `timeout`

### `const PasvAddr = struct`

Parsed PASV endpoint. `ip` borrows the caller-supplied buffer.


**Fields:**

- `ip`
- `port`

### `const DataConn = struct`

A PASV data connection. Reads run until the server closes (EOF).


**Fields:**

- `stream`

**Methods:**

- `fn close(...)`
- `fn readAll(...)`

  Read until EOF into `dest`. If `dest` fills first, the remainder is
  drained and `TooLarge` is reported with the control channel still
  synchronized for the closing reply.


### `const Client = struct`

**Fields:**

- `tcp`
- `timeout`
- `is_open`

**Methods:**

- `fn close(...)`
- `fn isOpen(...)`
- `fn connect(...)`

  Connect the control channel and read the greeting (expects 220).

- `fn login(...)`

  USER/PASS login. Succeeds early on 230-to-USER; 331 continues to PASS.

- `fn loginFailed(...)`
- `fn quit(...)`

  QUIT and close. Always closes; reports a non-221 reply as Protocol.

- `fn pwd(...)`

  PWD: current directory into `dest` (first `"..."` span, else the raw
  reply line). Expects 257.

- `fn quotedSpan(...)`
- `fn cwd(...)`

  CWD: change directory. 250/200 ok; 550 maps to Denied.

- `fn pasv(...)`

  PASV: open a data connection to the server-provided endpoint.

- `fn list(...)`

  LIST: directory bytes into `dest`. Returns bytes read.

- `fn retr(...)`

  RETR: file bytes into `dest`. 550 maps to NotFound. Returns bytes read.

- `fn stor(...)`

  STOR: upload `data` as `file`. Shuts the data writer down so the
  server sees EOF, then expects the 226 closing reply.

- `fn writeStr(...)`
- `fn readCode(...)`
- `fn readReplyText(...)`

## Functions

### `fn defaultConfig(`server`)`

### `fn parsePasv(`text, ip_buf`)`

Parse a `227 Entering Passive Mode (h1,h2,h3,h4,p1,p2)` reply tail into
dotted-decimal `ip` (written to `ip_buf`) and port. Null on malformed.


### `fn writeControl(`tcp, data`)`

### `fn readByte(`tcp`)`

### `fn readLine(`tcp, line`)`

Read one CRLF-terminated reply line (CRLF stripped) into `line`.


### `fn parseCode(`line`)`

### `fn readReply(`tcp, line`)`

Read a (possibly multiline) reply into `line`, returning its code. Only
the final line is kept; continuation lines (`123-...`) are consumed.


### `fn copyHostZ(`host, host_buf`)`

### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

