---
title: "std.net.socket"
description: "Generated API reference for std.net.socket."
sidebar:
  label: "std.net.socket"
---

# API Reference: `std.net.socket`

Source: `net/socket.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

TCP/UDP sockets and low-level socket fd helpers.

`TcpStream`/`TcpListener`/`UdpSocket` wrap OS sockets; they own a file
descriptor and are closed explicitly with `close` (not drop-managed). The
fd-level helpers (`read`, `writeAll`, `shutdown`, `setTimeout`, socket
options, `localAddr`/`peerAddr`) operate on raw descriptors and map `errno`
into `NetError`. All operations are blocking and single-threaded unless the
caller synchronizes.

---

## Structs

### `const LegacySocketAddr = struct`

Backwards-compatible resolved socket address representation with borrowed text.


**Fields:**

- `family`
- `port`
- `text`

### `const LegacyRecvResult = struct`

Legacy `recvFrom` result: byte count plus the sender's numeric address rendered into a caller buffer.


**Fields:**

- `len`
- `from`

### `const TcpStream = struct`

A connected TCP socket.

Owns its OS descriptor; call `close` when done (it is not drop-managed).
`read`/`write*` are blocking; timeouts set with `setReadTimeout`/
`setWriteTimeout` bound them.


**Fields:**

- `fd`

**Methods:**

- `fn close(...)`
- `fn detach(...)`

  Give up ownership of the underlying descriptor and return it, leaving `self`
  invalid. The caller becomes responsible for closing the descriptor.

- `fn fromFd(...)`

  Adopt an existing connected descriptor. The returned stream owns `raw_fd`
  and will close it.

- `fn fd(...)`
- `fn read(...)`
- `fn readResult(...)`
- `fn write(...)`
- `fn setNonBlocking(...)`

  Switch this stream between blocking and non-blocking mode. In
  non-blocking mode use `readSome`/`writeSome`, which report
  `error.WouldBlock` instead of waiting; pair them with `std.os.poller`.

- `fn readSome(...)`

  Read at least one byte (see `std.os.fd.readSome`): `WouldBlock` when no
  data is waiting on a non-blocking stream, `Closed` at end of stream.

- `fn writeSome(...)`

  Write as many bytes as the socket accepts right now (possibly fewer than
  `buffer.len`); `WouldBlock` when its send buffer is full. Never raises
  `SIGPIPE`: a vanished peer is `BrokenPipe` / `ConnectionReset`.

- `fn writeAll(...)`
- `fn shutdown(...)`

  Shut down part or all of the connection (see the free `shutdown`).

- `fn setNoDelay(...)`

  Set or clear `TCP_NODELAY` on this stream.

- `fn setKeepalive(...)`

  Set or clear `SO_KEEPALIVE` on this stream.

- `fn setReadTimeout(...)`

  Bound later `read` calls by `timeout`; `null` restores blocking forever.

- `fn setWriteTimeout(...)`

  Bound later `write` calls by `timeout`; `null` restores blocking forever.

- `fn localAddr(...)`
- `fn peerAddr(...)`

  Peer address rendered as text into `buffer` (legacy `host`/`port` struct).

- `fn peerSocketAddr(...)`

  Peer address as a structured `SocketAddr`.

- `fn connectStart(...)`

  Connect to an already-resolved `SocketAddr`, optionally bounded by `timeout`.
  Begin connecting to `addr` **without blocking**. The returned stream is
  non-blocking and the connection may still be in progress: register its
  `fd()` with a `std.os.poller` for *writable*, and when the poller reports
  it call `finishConnect`. Use this for outbound connections made from an
  event loop (replication, proxying) so a slow or unreachable peer cannot
  stall every other client.

- `fn finishConnect(...)`

  After `connectStart`, once the poller reports the socket writable: `true`
  if the connection is established, `error.ConnectFailed` if it was refused
  or timed out. (If called too early and the connection is still pending it
  returns `false`; wait for writable again.)

- `fn connectAddr(...)`
- `fn connect(...)`

  Resolve `host` (name or numeric address) and connect to `port`, optionally
  bounded by `timeout` (`error.Timeout` on expiry). Returns a connected stream
  that owns the descriptor.


### `const TcpListener = struct`

A bound, listening TCP socket.

Owns its OS descriptor; call `close` when done. `accept` blocks until a
connection arrives (or a timeout set on the listener fires).


**Fields:**

- `fd`

**Methods:**

- `fn close(...)`
- `fn fd(...)`
- `fn bind(...)`

  Bind and listen on `host:port`. Port `0` asks the OS for an ephemeral port
  (read it back with `localPort`); `backlog` bounds pending connections.

- `fn accept(...)`

  Block until a client connects, then return the accepted stream. The listener
  remains open.

- `fn setNonBlocking(...)`

  Switch the listening socket between blocking and non-blocking mode. A
  non-blocking listener is what you register with a `std.os.poller`; it
  becomes "readable" when a client is waiting to be accepted.

- `fn tryAccept(...)`

  Accept one waiting client without blocking. Returns `null` when no
  client is waiting (call it again after the poller reports the listener
  readable; loop until it returns `null` to drain the backlog). The
  returned stream is already non-blocking and close-on-exec.

- `fn localAddr(...)`
- `fn localPort(...)`

### `const RecvResult = struct`

`recvFromAddr` result: byte count plus the sender's `SocketAddr`.


**Fields:**

- `len`
- `from`

### `const UdpSocket = struct`

A bound UDP socket.

Owns its OS descriptor; call `close` when done. `sendTo`/`sendToAddr` take a
destination per call (the socket is not `connect`ed).


**Fields:**

- `fd`

**Methods:**

- `fn close(...)`
- `fn fd(...)`
- `fn bindAddr(...)`

  Bind a UDP socket to an already-resolved `SocketAddr`.

- `fn bind(...)`

  Bind a UDP socket to `host:port` (port `0` for ephemeral).

- `fn sendTo(...)`

  Send `buffer` to `host:port`, resolving the host on every call. Returns the
  byte count sent.

- `fn sendToAddr(...)`

  Send `buffer` to an already-resolved `target` without re-resolving.

- `fn recvFrom(...)`

  Receive one datagram into `buffer` and render the sender's address into
  `sender_buffer` (legacy result).

- `fn recvFromAddr(...)`

  Receive one datagram into `buffer`, returning a structured sender address.

- `fn setBroadcast(...)`

  Set or clear `SO_BROADCAST` (permission to send to a broadcast address).

- `fn localAddr(...)`
- `fn localPort(...)`

### `const UnixStream = struct`

A connected Unix-domain stream socket.

Owns its OS descriptor; call `close` when done.


**Fields:**

- `fd`

**Methods:**

- `fn close(...)`
- `fn fd(...)`
- `fn connect(...)`

  Connect to the Unix-domain socket at `path`.

- `fn read(...)`
- `fn readResult(...)`
- `fn write(...)`
- `fn writeAll(...)`

### `const UnixListener = struct`

A bound Unix-domain listening socket.

Owns its OS descriptor; call `close` when done.


**Fields:**

- `fd`

**Methods:**

- `fn close(...)`
- `fn fd(...)`
- `fn bind(...)`

  Bind and listen on the Unix-domain path `path`; `backlog` bounds pending
  connections.

- `fn accept(...)`

  Block until a client connects to this Unix listener, then return the
  accepted stream.


## Functions

### `fn shutdown(`fd, how`)`

Shut down part or all of the connection on `fd`: `how` selects send, receive,
or both. Subsequent operations in the shutdown direction fail.


### `fn setReuseAddr(`fd, enabled`)`

Set or clear `SO_REUSEADDR`, allowing a recently closed local address to be
rebound.


### `fn setNoDelay(`fd, enabled`)`

Set or clear `TCP_NODELAY` (disable Nagle batching on a TCP socket).


### `fn setKeepalive(`fd, enabled`)`

Set or clear `SO_KEEPALIVE` (periodic probes on an idle connection).


### `fn setReusePort(`fd, enabled`)`

Set or clear `SO_REUSEPORT`, allowing several sockets to bind the same port.


### `fn setTimeout(`fd, is_send, timeout`)`

Set the send (`is_send`) or receive timeout on `fd`. A `null` timeout clears
it back to blocking indefinitely.


### `fn read(`fd, buffer`)`

Best-effort read from raw descriptor `fd` into `buffer`; returns the byte
count, or 0 at EOF or on error. Use `readResult` to distinguish errors.


### `fn readResult(`fd, buffer`)`

Read from raw descriptor `fd`, returning `error` on failure instead of 0.


### `fn write(`fd, buffer`)`

Best-effort write of `buffer` to raw descriptor `fd`; may write fewer bytes
than requested. Prefer `writeAll`.


### `fn writeAll(`fd, buffer`)`

Write every byte of `buffer` to raw descriptor `fd`, looping over short
writes, and return `error` on failure.


### `fn localAddr(`fd`)`

Local address of bound descriptor `fd`.


### `fn peerAddr(`fd`)`

Peer address of connected descriptor `fd`.


### `fn zeroBytes(`ptr, len`)`

### `fn copyBytes(`dst_ptr, src`)`

### `fn htons(`val`)`

### `fn ntohs(`val`)`

### `fn sockaddrToSocketAddr(`storage`)`

### `fn resolveFirst(`host, port, buffer`)`

Resolves `host` (hostname or numeric IP) and writes the first result's
numeric address text into `buffer`, returning a `LegacySocketAddr`.


### `fn formatPort(`buf, port`)`

### `fn socketAddrToC(`addr, storage`)`

### `fn connectRaw(`fd, addr_ptr, addr_len, timeout`)`

### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

### `fn __araba_test_2(``)`

### `fn __araba_test_3(``)`

### `fn __araba_test_4(``)`

## Enums

### `const ShutdownHow = enum`

- `.read`
- `.write`
- `.both`

