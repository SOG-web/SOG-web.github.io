---
title: "std.net.smtp"
description: "Generated API reference for std.net.smtp."
sidebar:
  label: "std.net.smtp"
---

# API Reference: `std.net.smtp`

Source: `net/smtp.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

SMTP client: RFC 5321 envelope + RFC 5322 message submission.

Covers the reference client surface: greeting, EHLO (multiline),
AUTH PLAIN with AUTH LOGIN fallback, STARTTLS upgrade, MAIL FROM /
RCPT TO / DATA / QUIT, MIME multipart/alternative bodies with
attachments, RFC 1342 subject encoding, and envelope-vs-header addresses.

Transports: plain (25/587), implicit TLS (465), STARTTLS upgrade (587).
Public APIs never expose raw C pointers; all socket I/O goes through
`net` / `tls`. No C shims.

---

## Structs

### `const Attachment = struct`

**Fields:**

- `cid`
- `filename`
- `bytes`

### `const Message = struct`

**Fields:**

- `body`
- `attachments`

### `const Mail = struct`

One message. `to`/`cc`/`bcc` hold `;`- or `,`-separated address lists;
each entry may use RFC 5322 `Display Name <addr>` form. `boundary` selects
the MIME boundary (empty picks a fresh UUID per send, or a fixed default
in the pure `messageData` builder). `date` feeds the `Date:` header.


**Fields:**

- `from`
- `to`
- `cc`
- `bcc`
- `subject`
- `body_type`
- `body`
- `attachments`
- `text`
- `html`
- `boundary`
- `date`

### `const Config = struct`

**Fields:**

- `server`
- `port`
- `username`
- `password`
- `from`
- `ssl`
- `starttls`
- `timeout`

### `const Client = struct`

**Fields:**

- `config`
- `tcp`
- `secure`
- `encrypted`
- `is_open`

**Methods:**

- `fn close(...)`

  Idempotent close without QUIT (safe after errors and double-close).

- `fn isOpen(...)`
- `fn isEncrypted(...)`
- `fn connect(...)`

  Connect and run the handshake: greeting, EHLO, optional STARTTLS (with
  post-upgrade EHLO per RFC 3207), and AUTH when a username is set.

- `fn reconnect(...)`

  Re-run the handshake on a closed client.

- `fn quit(...)`

  QUIT and close. Errors if the server does not confirm.

- `fn send(...)`

  Send one message: envelope (`MAIL FROM` / `RCPT TO` over to+cc+bcc,
  `Bcc:` never emitted as a header) + `DATA` with the MIME body.

- `fn writeStr(...)`
- `fn expectCode(...)`
- `fn writeBoundary(...)`
- `fn writeEnd(...)`
- `fn writeMultipartHeader(...)`
- `fn writeBase64Folded(...)`

  Base64 with 76-column folding (57 input bytes per line), no trailing
  CRLF; the caller terminates the part. Empty input writes nothing.

- `fn writeTextPart(...)`
- `fn writeHtmlPart(...)`
- `fn writeBodyPart(...)`
- `fn writeAttachment(...)`
- `fn writeAttachmentList(...)`
- `fn writeAddrHeader(...)`
- `fn sendMessage(...)`

  Stream headers + MIME body + the DATA terminator. All DATA lines are
  headers, boundaries, or base64 (whose alphabet never starts a line
  with `.`), so no dot-stuffing is required by construction.


## Functions

### `fn defaultConfig(`server`)`

Sensible defaults: relay port 25, no auth, no TLS, no timeout.


### `fn writePlain(`tcp, data`)`

### `fn writeSecure(`secure, data`)`

### `fn transportWrite(`tcp, secure, encrypted, data`)`

### `fn readBytePlain(`tcp`)`

### `fn readByteSecure(`secure`)`

### `fn readLine(`tcp, secure, encrypted, line`)`

Read one CRLF-terminated reply line into `line` (CRLF stripped).
Returns the line length; overlong lines are a protocol error.


### `fn readReply(`tcp, secure, encrypted, line`)`

Read a (possibly multiline) reply and return its numeric code. Continuation
lines (`250-...`) are consumed; only the final line's code is returned.


### `fn greeting(`tcp, secure, encrypted`)`

### `fn ehlo(`tcp, secure, encrypted, server`)`

### `fn authLogin(`tcp, secure, encrypted, username, password`)`

### `fn auth(`tcp, secure, encrypted, username, password`)`

### `fn starttlsUpgrade(`tcp, secure, server`)`

### `fn envelopeAddr(`s`)`

Bare mailbox for the SMTP envelope (`MAIL FROM:` / `RCPT TO:`, RFC 5321).
Strips an RFC 5322 `Display Name <addr>` wrapper; quoted pairs are honored
so `"a<b"@example.com` survives intact. Bare mailboxes pass through.


### `fn appendAddrs(`list, out, count`)`

Split a `;`- or `,`-separated address list into `out`, trimming whitespace
and skipping empties. Returns the total count (which may exceed `out.len`;
callers must reject truncation).


### `fn resolveBoundary(`mail, gen`)`

### `fn altBoundary(`boundary, dest`)`

### `fn isPlainSubject(`s`)`

### `fn appendStr(`dest, pos, src`)`

### `fn appendBase64Folded(`dest, pos, src`)`

### `fn appendBoundary(`dest, pos, boundary`)`

### `fn appendEnd(`dest, pos, boundary`)`

### `fn appendMultipartHeader(`dest, pos, mime, boundary`)`

### `fn appendTextPart(`dest, pos, body`)`

### `fn appendHtmlPart(`dest, pos, body`)`

### `fn appendBodyPart(`dest, pos, body_type, body`)`

### `fn appendAttachment(`dest, pos, att, boundary`)`

### `fn appendAttachmentList(`dest, pos, list, boundary`)`

### `fn appendAddrHeader(`dest, pos, name, list`)`

### `fn messageData(`mail, dest`)`

Render the full DATA payload (headers + MIME body + `.` terminator) into
`dest`. Returns bytes written, or null when `dest` is too small. Pure and
deterministic: an empty `boundary` selects the fixed default
`ara-smtp-boundary` (sending via `Client.send` mints a UUID instead).


### `fn buildMessage(`mail, dest, boundary`)`

### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

### `fn __araba_test_2(``)`

## Enums

### `const BodyType = enum`

- `.text`
- `.html`

