---
title: "std.net.tls"
description: "Generated API reference for std.net.tls."
sidebar:
  label: "std.net.tls"
---

# API Reference: `std.net.tls`

Source: `net/tls.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Standard TLS implementation for Araba (backed directly by vendored mbedTLS, zero C shims).

---

## Structs

### `const TlsConfig = struct`

Handshake options accepted by `TlsStream.upgradeWith` /
`TlsStream.connectWith`.


**Fields:**

- `verify`
- `ca_pem`
- `alpn`

### `const TlsSession = struct`

Heap-allocated TLS session state to guarantee stable pointer addresses
across struct moves.


**Fields:**

- `ssl`
- `conf`
- `cacert`
- `ctr_drbg`
- `entropy`
- `alpn_protos`
- `fd`
- `ca_copy`

### `const TlsStream = struct`

A TLS-wrapped TCP stream.

Handles TLS record framing, cryptographic session state, and certificate verification.
Automatic resource cleanup is managed via `drop fn`.


**Fields:**

- `tcp`
- `handle`

**Methods:**

- `fn upgrade(...)`

  Upgrades an existing connected `TcpStream` into a TLS stream,
  advertising the default ALPN list (`h2`, `http/1.1`).
  Takes ownership of the underlying socket via `stream.detach()`.

- `fn upgradeAlpn(...)`

  Upgrades an existing connected `TcpStream` into a TLS stream with an
  explicit ALPN policy.

- `fn upgradeWith(...)`

  Upgrades an existing connected `TcpStream` with a full handshake
  configuration: caller-supplied trust anchor and verification policy
  in addition to the ALPN choice.

- `fn connect(...)`

  Connects to `host:port` over TCP, then performs the client TLS handshake.

- `fn connectAlpn(...)`

  Connects with an explicit ALPN policy (`connect` advertises the
  default `h2` + `http/1.1` list).

- `fn connectWith(...)`

  Connects to `host:port` over TCP, then performs the client TLS handshake
  with an explicit configuration (trust anchor, verification, ALPN).

- `fn peerCertificateDer(...)`

  Copy the negotiated peer certificate's DER encoding into `dest` and
  return the filled prefix. Fails with
  `error.NoPeerCertificate` when the server sent no certificate (or the
  session is not yet established) and `error.BufferTooSmall` when `dest`
  cannot hold it. The returned view borrows `dest`.

- `fn peerSignatureHash(...)`

  The peer certificate's signature hash algorithm, read from its
  `sig_oid`. Requires a negotiated session with a peer certificate.

- `fn serverEndPointBinding(...)`

  RFC 5929 `tls-server-end-point` channel-binding data for the
  negotiated session: the peer certificate DER hashed with the
  certificate's signature hash algorithm, with SHA-256 substituted for
  MD5, SHA-1, SHA-224, and unknown algorithms (matching PostgreSQL's
  SCRAM-SHA-256-PLUS derivation). Returns the filled prefix of `dest`
  (32, 48, or 64 bytes); the view borrows `dest`.

- `fn peerCert(...)`

  Borrowed pointer to the negotiated peer certificate, or
  `error.NoPeerCertificate`. The pointer stays valid for the session's
  lifetime and must not outlive it.

- `fn read(...)`

  Reads up to `buffer.len` decrypted bytes from the stream.
  Returns 0 on EOF or peer close-notify.

- `fn readResult(...)`

  Reads up to `buffer.len` decrypted bytes with error propagation.

- `fn write(...)`

  Encrypts and writes bytes to the stream.
  Returns the number of bytes written.

- `fn writeAll(...)`

  Writes all bytes in `buffer` to the stream, retrying until complete.

- `fn negotiatedProtocol(...)`

  Returns the ALPN-negotiated protocol (e.g. "h2", "http/1.1"), or null if none negotiated.

- `fn peerAddr(...)`

  Returns the remote peer's socket address.

- `fn localAddr(...)`

  Returns the local socket address.

- `fn fd(...)`

  Returns the underlying raw file descriptor.

- `fn freeSession(...)`
- `fn close(...)`

  Sends a TLS close-notify alert, frees TLS state, and closes the underlying socket.
  Idempotent (safe to call multiple times).

- `fn empty(...)`

  Disconnected placeholder: no session, no socket. Every operation is a
  safe no-op (`close`) or an error (`readResult`/`writeAll`), so owners
  that only sometimes use TLS (e.g. an SMTP client pre-STARTTLS) can hold
  a `TlsStream` by value without an optional.

- `fn setReadTimeout(...)`

  Apply a read timeout to the underlying socket. Socket options live on
  the fd, so timeouts set pre-handshake survive a STARTTLS-style upgrade.

- `fn setWriteTimeout(...)`

  Apply a write timeout to the underlying socket.


### `const TlsListener = struct`

TLS Server configuration holder.


**Fields:**

- `cert`
- `key`
- `rng`
- `entropy`

**Methods:**

- `fn create(...)`

  Creates a TLS server configuration from PEM certificate and private key files.

- `fn createFromPem(...)`

  Creates a TLS server configuration from in-memory PEM certificate and
  private key text. The buffers are copied for the parse, so
  the inputs (for example `@embedFile` bytes or fixture string
  constants) need not outlive the call.

- `fn accept(...)`

  Accepts an incoming TCP connection from `tcp_listener` and performs the server TLS handshake.

- `fn handshake(...)`

  Performs the server TLS handshake on an already-accepted connected
  `TcpStream` (the stream is consumed; its fd is taken over). Lets a
  caller negotiate STARTTLS-style — for example reply `S` to a
  PostgreSQL SSLRequest — before wrapping the socket.

- `fn close(...)`

  Frees server certificate, private key, and DRBG contexts.


## Functions

### `fn araba_tls_net_send(`ctx, buf, len`)`

Underlying network BIO callbacks for mbedTLS.


### `fn araba_tls_net_recv(`ctx, buf, len`)`

### `fn copyBytesInto(`dest, src`)`

### `fn nulCopy(`src`)`

NUL-terminated heap copy of `src` for the mbedTLS parse entry points,
which take a length that includes the terminating NUL. Caller frees.


### `fn endsWithBytes(`hay, needle`)`

`hay[hay.len - needle.len ..] == needle` without needing slice coercion of
inline arrays (used by the `sig_oid` → `CertHash` mapping; OIDs are DER
TLVs and the discriminator is the trailing content bytes).


### `fn oidEndsWith(`oid, prefix, last`)`

True when `oid` ends with `prefix ++ [last]` — the trailing content bytes
of a DER OID TLV.


### `fn hashFromSigOid(`oid`)`

Map a certificate `sig_oid` DER TLV (tag `0x06`, content follows the
length byte) to its signature hash algorithm.


### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

## Enums

### `const Alpn = enum`

- `.http_default`
- `.http1_only`
- `.none`

### `const Verify = enum`

- `.required`
- `.optional`
- `.none`

### `const CertHash = enum`

- `.md5`
- `.sha1`
- `.sha224`
- `.sha256`
- `.sha384`
- `.sha512`
- `.other`

