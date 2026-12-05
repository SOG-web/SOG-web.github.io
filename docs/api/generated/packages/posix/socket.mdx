---
title: "posix.socket"
description: "Generated API reference for posix.socket."
sidebar:
  label: "posix.socket"
---

# API Reference: `posix.socket`

Source: `posix/src/socket.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Sockets over `sys/socket.h` (part of the `posix` package).

Import as `const socket = @import("posix.socket");`. Provides address-family,
socket-type, option, and shutdown constants; the fd-level calls `socket`,
`listen`, `shutdown`, and `close`; and a typed connection surface — `bind`,
`connect`, `accept`, `send`/`sendAll`, `recv`, the datagram calls `sendTo`
and `recvFrom`, and the address accessors `localAddr`/`peerAddr`/`localPort`,
plus the timeout and `SO_REUSEADDR` setters — that maps host `errno` values
to `SocketError`. `SockAddr` carries an IPv4 or IPv6 address and port — the
IPv6 payload also carries `sin6_scope_id`, the zone/interface index needed
for link-local addresses — so callers never spell a C `sockaddr`. Build
IPv6 endpoints with `address6` (scope `0`) or `address6Scope`, and check the
encoding round-trip with `reencode` without touching the kernel. Platform
scope: Linux and macOS.

C boundary: every libc call runs through `...`. The public
signatures expose only `i32` descriptors, `SockAddr`, and `[]u8`/`[]const u8`
buffers — never a `[*c]`. Failures are mapped from `errno`; the raw
`i32`-returning `socket`/`listen`/`shutdown`/`close` keep their C return
codes for callers that want them.

Ownership: `socket()` returns a descriptor the caller owns and must release
with `close`. `bind`/`connect`/`listen`/`shutdown`/`send`/`sendTo`/`recv`/
`recvFrom` do not transfer ownership. `accept` returns a new caller-owned
descriptor; the `Socket` wrapper owns its descriptor, closes it at scope
exit, and its `accept` returns another owning `Socket`.

Complete runnable example (`araba main.ara out && ./out`; exit code `42`):
a hermetic loopback exchange — bind a listener to an ephemeral
`127.0.0.1` port, connect a client, accept, then send and receive bytes.

```ara
const socket = @import("posix.socket");

fn main() u8 {
const octets: [4]u8 = [127, 0, 0, 1];
var listener = socket.Socket.tcp() catch {
return 1;
};
listener.bind(socket.address(octets, 0)) catch {
return 2;
};
listener.listen(1) catch {
return 3;
};
const port = listener.localPort() catch {
return 4;
};
if (port == 0) {
return 5;
}

var client = socket.Socket.tcp() catch {
return 6;
};
client.connect(socket.address(octets, port)) catch {
return 7;
};
var server = listener.accept() catch {
return 8;
};

if ((client.sendAll("ping") catch {
return 9;
}) != 4) {
return 10;
}
var buf: [4]u8 = [0];
if ((server.recv(buf[0..]) catch {
return 11;
}) != 4) {
return 12;
}
if (buf[0] != 112 or buf[3] != 103) {
return 13;
}
return 42;
}
```

---

## Structs

### `const Ipv6 = struct`

An IP address literal. `v4` is four octets in `a.b.c.d` order; `v6` is an
`Ipv6` value: the sixteen network-order address octets plus the
`sin6_scope_id` zone (interface index) for link-local `fe80::/10`
addresses, host order, `0` when no scope applies.


**Fields:**

- `octets`
- `scope_id`

### `const SockAddr = struct`

A native IPv4/IPv6 endpoint: an `IpAddr` plus a host-order port. Built with
`address` (IPv4), `address6`/`address6Scope` (IPv6) and passed to
`bind`/`connect`/`sendTo`; the C `sockaddr_in`/`sockaddr_in6` layout stays
private to this module.


**Fields:**

- `ip`
- `port`

### `const Socket = struct`

An owning socket (stream or datagram). `close()` is idempotent and
`drop fn` calls it, so a `Socket` left in scope releases its descriptor
(the `fd == -1` sentinel). `accept` returns another owning `Socket`; the
methods delegate to the fd-level wrappers above.


**Fields:**

- `fd`

**Methods:**

- `fn tcp(...)`

  Create a new `AF_INET`/`SOCK_STREAM` socket.

- `fn udp(...)`

  Create a new `AF_INET`/`SOCK_DGRAM` socket (UDP). Use `sendTo`/
  `recvFrom` for per-datagram destinations and sender addresses.

- `fn tcp6(...)`

  Create a new `AF_INET6`/`SOCK_STREAM` socket (TCP over IPv6). Pair it
  with `address6`/`address6Scope` for `bind` and `connect`.

- `fn udp6(...)`

  Create a new `AF_INET6`/`SOCK_DGRAM` socket (UDP over IPv6).

- `fn adopt(...)`

  Take ownership of an existing descriptor. The caller must not close
  `fd` separately afterwards.

- `fn descriptor(...)`

  The underlying descriptor, borrowed for fd-level calls. Do not close it
  separately; use `close`.

- `fn bind(...)`
- `fn listen(...)`
- `fn connect(...)`
- `fn accept(...)`
- `fn send(...)`
- `fn sendAll(...)`
- `fn recv(...)`
- `fn sendTo(...)`
- `fn recvFrom(...)`
- `fn localAddr(...)`
- `fn peerAddr(...)`
- `fn localPort(...)`
- `fn setReuseAddr(...)`
- `fn setReadTimeout(...)`
- `fn setWriteTimeout(...)`
- `fn close(...)`

  Close the descriptor. Idempotent: a second call, or `drop` after an
  explicit close, is a no-op. A `close` error is discarded.


## Functions

### `fn constBufPtr(`buffer`)`

Borrow a read-only slice as the untyped C buffer `send` expects.


### `fn bufPtr(`buffer`)`

Borrow a mutable slice as the untyped C buffer `recv` expects.


### `fn AF_INET(``)`

Address families for `socket`. Raw host values.

IPv4 (`AF_INET`).


### `fn AF_INET6(``)`

IPv6.


### `fn AF_UNIX(``)`

Local Unix-domain socket.


### `fn AF_UNSPEC(``)`

Unspecified family (used when querying).


### `fn SOCK_STREAM(``)`

Socket types for `socket`. Raw host values.

Reliable, connection-oriented byte stream (TCP).


### `fn SOCK_DGRAM(``)`

Connectionless datagrams (UDP).


### `fn SOCK_RAW(``)`

Raw protocol access.


### `fn SOL_SOCKET(``)`

`setsockopt`/`getsockopt` level for the socket layer.


### `fn SO_REUSEADDR(``)`

`setsockopt` socket options (level `SOL_SOCKET()`). Raw host values; pass
the option's value buffer through the C API, which this package does not
wrap.

Allow reuse of a local address.


### `fn SO_KEEPALIVE(``)`

Enable TCP keepalive probes.


### `fn SO_ERROR(``)`

Read the pending socket error with `getsockopt`.


### `fn SO_BROADCAST(``)`

Permit sending broadcast datagrams.


### `fn SO_DEBUG(``)`

Enable socket debugging.


### `fn SO_DONTROUTE(``)`

Bypass routing.


### `fn SO_LINGER(``)`

Set the close-linger behavior.


### `fn SO_OOBINLINE(``)`

Receive out-of-band data inline.


### `fn SO_RCVBUF(``)`

Receive buffer size.


### `fn SO_SNDBUF(``)`

Send buffer size.


### `fn SO_RCVTIMEO(``)`

Receive timeout.


### `fn SO_SNDTIMEO(``)`

Send timeout.


### `fn SO_TYPE(``)`

Read the socket type with `getsockopt`.


### `fn SHUT_RD(``)`

`shutdown(2)` "how" values. Raw host values.

Disable further receives.


### `fn SHUT_WR(``)`

Disable further sends.


### `fn SHUT_RDWR(``)`

Disable both directions.


### `fn socket(`domain, socket_type, protocol`)`

Create a socket and return its descriptor.

- `domain`, `socket_type`, `protocol` by value (for example
`AF_INET()`, `SOCK_STREAM()`, `0`).

Returns a caller-owned descriptor (`>= 0`) or a negative value with
`errno` set. Uses `...`; no `[*c]` is exposed. Release with
`close`.


### `fn listen(`sockfd, backlog`)`

Mark `sockfd` as accepting incoming connections, with a kernel backlog of
`backlog`. Both by value. Returns `0` or a negative value with `errno`
set. Uses `...`.


### `fn shutdown(`sockfd, how`)`

Shut down part of a full-duplex connection: `how` is `SHUT_RD()`,
`SHUT_WR()`, or `SHUT_RDWR()`. Both by value. Returns `0` or a negative
value with `errno` set (on a socket that is not connected, `errno` is
`ENOTCONN`). Uses `...`.


### `fn close(`sockfd`)`

Close `sockfd`. By value; returns `0` or a negative value with `errno` set.
Uses `...`.


### `fn address(`octets, port`)`

Build an IPv4 `SockAddr` from four octets (for example `[127, 0, 0, 1]`)
and a host-order port (`0` asks the OS for an ephemeral port on `bind`).


### `fn address6(`octets, port`)`

Build an IPv6 `SockAddr` from sixteen network-order octets and a host-order
port with no scope. Equivalent to `address6Scope(octets, port, 0)`.


### `fn address6Scope(`octets, port, scope_id`)`

Build an IPv6 `SockAddr` with an explicit `sin6_scope_id`. The scope is the
zone / interface index (host order) required for link-local `fe80::/10`
addresses; pass `0` when no scope applies.


### `fn errnoError(``)`

### `fn zeroBytes(`ptr, len`)`

### `fn htons(`value`)`

Host-to-network byte swap for the 16-bit port field.


### `fn ntohs(`value`)`

Network-to-host byte swap for the 16-bit port field.


### `fn sockAddrToStorage(`addr, storage`)`

Fill `storage` from `addr` and return the C `socklen`. IPv6 uses the
portable first-28-bytes layout (family, port, flowinfo, address, scope id),
matching `struct sockaddr_in6` on Linux and macOS.


### `fn sockAddrFromStorage(`storage`)`

Decode a C `sockaddr_storage` (from `recvfrom`/`getsockname`/`getpeername`)
into a typed `SockAddr`.


### `fn reencode(`addr`)`

Round-trip `addr` through the native `sockaddr_in`/`sockaddr_in6` encoding
without touching the kernel: encode to a `sockaddr_storage`, then decode
back. Every field that the C layout carries — including IPv6
`sin6_scope_id` — must survive. Returns `error.Other` for an unsupported
family.


### `fn bindFd(`sockfd, addr`)`

### `fn connectFd(`sockfd, addr`)`

### `fn acceptFd(`sockfd`)`

### `fn sendFd(`sockfd, buffer`)`

### `fn recvFd(`sockfd, buffer`)`

### `fn sendToFd(`sockfd, addr, buffer`)`

### `fn recvFromFd(`sockfd, buffer, sender`)`

### `fn localAddrFd(`sockfd`)`

### `fn peerAddrFd(`sockfd`)`

### `fn localPortFd(`sockfd`)`

### `fn setReuseAddrFd(`sockfd, enabled`)`

### `fn setTimeoutFd(`sockfd, option, milliseconds`)`

### `fn bind(`sockfd, addr`)`

Bind `sockfd` to the local endpoint `addr` (IPv4 or IPv6). `addr.port == 0`
asks the OS for an ephemeral port (read it back with `localAddr` or
`localPort`). Fails with the mapped `SocketError`. Uses `...`; no
`[*c]` is exposed.


### `fn connect(`sockfd, addr`)`

Connect `sockfd` to the remote endpoint `addr` (IPv4 or IPv6). Fails with
the mapped `SocketError` (`ConnectionRefused`, `TimedOut`, ...). Uses
`...`; no `[*c]` is exposed.


### `fn accept(`sockfd`)`

Accept one pending connection on listening socket `sockfd`.

Returns a new descriptor the caller owns and must release with `close` (or
hand to `Socket.adopt`). Blocks until a connection arrives or a receive
timeout set on `sockfd` fires (`error.WouldBlock`). Uses `...`; no
`[*c]` is exposed.


### `fn send(`sockfd, buffer`)`

Send up to `buffer.len` bytes on connected socket `sockfd`.

Returns the number of bytes written (a short write is possible); use
`sendAll` to send a whole buffer. Returns `0` only for an empty buffer.
Uses `...`; no `[*c]` is exposed.


### `fn sendAll(`sockfd, buffer`)`

Send every byte of `buffer` on connected socket `sockfd`, looping over
short writes. Returns `buffer.len`. Fails with the mapped `SocketError`, or
`error.ConnectionReset` if the peer stops accepting. Uses `...`.


### `fn recv(`sockfd, buffer`)`

Receive up to `buffer.len` bytes from connected socket `sockfd` into
`buffer`.

Returns the byte count written; `0` means the peer performed an orderly
shutdown (EOF). Blocks until data arrives or a receive timeout set on
`sockfd` fires (`error.WouldBlock`). Uses `...`; no `[*c]` is
exposed.


### `fn sendTo(`sockfd, addr, buffer`)`

Send `buffer` as one datagram to `addr` on socket `sockfd` (typically an
unconnected UDP socket). Returns the byte count sent.

Fails with the mapped `SocketError` (`AccessDenied` when broadcast is not
enabled, ...). Uses `...`; no `[*c]` is exposed.


### `fn recvFrom(`sockfd, buffer, sender`)`

Receive one datagram from socket `sockfd` into `buffer`, storing the
sender's address in `sender`.

Returns the byte count written; `0` is a valid empty datagram (UDP, unlike a
stream `recv`, has no EOF). Blocks until a datagram arrives or a receive
timeout set on `sockfd` fires (`error.WouldBlock`). `sender` is filled from
the C `sockaddr_storage`; a family this module does not model fails with
`error.Other`. Uses `...`; no `[*c]` is exposed.


### `fn localAddr(`sockfd`)`

Local endpoint bound to `sockfd`, via `getsockname`: the IPv4 or IPv6
octets and the host-order port. Useful after binding port `0`, and for
learning what `accept`/`connect` selected. Uses `...`.


### `fn peerAddr(`sockfd`)`

Endpoint of the peer connected to `sockfd`, via `getpeername`. Fails with
`error.NotConnected` when the socket is not connected. Uses
`...`.


### `fn localPort(`sockfd`)`

Local port bound to `sockfd` (host order), via `getsockname`. Useful after
binding port `0`. Equivalent to `localAddr(sockfd)!.port`. Uses
`...`.


### `fn setReuseAddr(`sockfd, enabled`)`

Set or clear `SO_REUSEADDR` on `sockfd`, allowing a recently closed local
address to be rebound. Uses `...`.


### `fn setReadTimeout(`sockfd, milliseconds`)`

Bound the receive wait on `sockfd` to `milliseconds`; a later `recv` that
finds no data fails with `error.WouldBlock` instead of blocking. Uses
`...`.


### `fn setWriteTimeout(`sockfd, milliseconds`)`

Bound the send wait on `sockfd` to `milliseconds`, analogous to
`setReadTimeout`. Uses `...`.


