---
title: "win32.socket"
description: "Generated API reference for win32.socket."
sidebar:
  label: "win32.socket"
---

# API Reference: `win32.socket`

Source: `win32/src/socket.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Winsock2 sockets (part of the `win32` package).

Import as `const socket = @import("win32.socket");`. Provides `WSAStartup`,
address-family/type/option constants, a typed `SockAddr`/`IpAddr` endpoint,
the owning `Socket` resource with `bind`/`connect`/`listen`/`accept`/
`send`/`sendAll`/`recv`/`localAddr`/`peerAddr`, and name/text
resolution (`resolve`/`resolveInto` via `getaddrinfo`, pure-Ara
`formatIp`/`parseIp4`, and shim `inetNtop`). Portable code should prefer
`std.net`; reach for this for the raw Winsock surface.

Platform scope: Windows. Off Windows `startup` fails with
`error.StartupFailed` and every socket/`getaddrinfo` call fails with
`error.Other`; the host fixture pins those fallbacks. `WSAStartup` must
succeed before `Socket.tcp()`/`Socket.udp()`/`resolve`. `formatIp` and
`parseIp4` are pure Ara and run on every host.

C boundary: every kernel call goes through `win32_shim`; the C `sockaddr_in`
/ `sockaddr_in6` layout stays private to this module behind `SockAddr`, and
no public signature exposes a `[*c]`. Ownership: `Socket` owns its `SOCKET`
and releases it through `close()`/`drop fn` (`handle == 0` is the closed
sentinel); `accept` returns another owning `Socket`. `getaddrinfo` results
are copied into caller `SockAddr` buffers (no `addrinfo` list is exposed).

Complete runnable example (`araba main.ara out && ./out`; exit code `42` on
any host: off Windows startup fails, which the example accepts):

```ara
const socket = @import("win32.socket");

fn main() u8 {
socket.startup() catch {
return 42;
};
var listener = socket.Socket.tcp() catch {
socket.cleanup();
return 1;
};
listener.close();
socket.cleanup();
return 42;
}
```

---

## Structs

### `const SockAddr = struct`

A native IPv4/IPv6 endpoint: an `IpAddr` plus a host-order port. Built with
`address` (IPv4) or `address6` (IPv6); the C `sockaddr_in`/`sockaddr_in6`
layout stays private to this module.


**Fields:**

- `ip`
- `port`

### `const Socket = struct`

An owning socket (stream or datagram). `close()` is idempotent and
`drop fn` calls it (`handle == 0` is the closed sentinel); `accept` returns
another owning `Socket`.


**Fields:**

- `handle`

**Methods:**

- `fn tcp(...)`

  Create an `AF_INET`/`SOCK_STREAM` socket. `startup` must have succeeded.

- `fn udp(...)`

  Create an `AF_INET`/`SOCK_DGRAM` socket (UDP).

- `fn udp6(...)`

  Create an `AF_INET6`/`SOCK_DGRAM` socket (UDP over IPv6).

- `fn adopt(...)`

  Take ownership of an existing `SOCKET` value returned by the C API. The
  caller must not close it separately.

- `fn descriptor(...)`

  The underlying `SOCKET`, borrowed for raw C calls. Do not close it
  separately; use `close`.

- `fn isValid(...)`

  `true` while the socket is open.

- `fn bind(...)`
- `fn connect(...)`
- `fn listen(...)`
- `fn accept(...)`
- `fn send(...)`
- `fn sendAll(...)`

  Send every byte of `buffer`, looping over short writes. Returns
  `buffer.len`, or `error.ConnectionReset` if the peer stops accepting.

- `fn recv(...)`
- `fn localAddr(...)`
- `fn peerAddr(...)`
- `fn localPort(...)`
- `fn setReuseAddr(...)`
- `fn shutdown(...)`

  `shutdown`: disable further receives/sends per `how` (`SD_RECEIVE()`,
  `SD_SEND()`, `SD_BOTH()`).

- `fn close(...)`

  Close the socket. Idempotent: a second call, or `drop` after an
  explicit close, is a no-op. A `closesocket` error is discarded.


## Functions

### `fn AF_UNSPEC(``)`

Address families for `Socket`.

Unspecified family (`AF_UNSPEC`), for `resolve`/`getaddrinfo` hints.


### `fn AF_INET(``)`

IPv4 (`AF_INET`).


### `fn AF_INET6(``)`

IPv6 (`AF_INET6`).


### `fn SOCK_STREAM(``)`

Socket types.

Reliable, connection-oriented byte stream (TCP).


### `fn SOCK_DGRAM(``)`

Connectionless datagrams (UDP).


### `fn IPPROTO_TCP(``)`

Protocol: TCP.


### `fn IPPROTO_UDP(``)`

Protocol: UDP.


### `fn SOL_SOCKET(``)`

`setsockopt`/`getsockopt` level for the socket layer.


### `fn SO_REUSEADDR(``)`

`setsockopt` socket option: allow rebinding a recently closed address.


### `fn SD_RECEIVE(``)`

`shutdown` "how" values.

Disable further receives.


### `fn SD_SEND(``)`

Disable further sends.


### `fn SD_BOTH(``)`

Disable both directions.


### `fn address(`octets, port`)`

Build an IPv4 `SockAddr` from four octets (for example `[127, 0, 0, 1]`)
and a host-order port (`0` asks the OS for an ephemeral port on `bind`).


### `fn address6(`octets, port`)`

Build an IPv6 `SockAddr` from sixteen octets and a host-order port.


### `fn sockAddrInSize(``)`

Size in bytes of the translated C `sockaddr_in` (`16` on every supported
Windows target). A layout smoke test for the C frontend and a guard for the
`sockAddrToStorage` byte math.


### `fn sockAddrStorageSize(``)`

Size in bytes of the translated C `sockaddr_storage` (`128` on every
supported Windows target).


### `fn sockAddrLayoutMatches(``)`

Whether the bundled/stub socket address records have the Windows ABI sizes
the byte-level encoder in `sockAddrToStorage` assumes. The fixture asserts
this before trusting the `sockaddr_in`/`sockaddr_in6` layouts.


### `fn socketError(``)`

### `fn zeroBytes(`ptr, len`)`

### `fn htons(`value`)`

Host-to-network byte swap for the 16-bit port field.


### `fn ntohs(`value`)`

Network-to-host byte swap for the 16-bit port field.


### `fn sockAddrToStorage(`addr, storage`)`

Fill `storage` from `addr` and return the C `socklen`. IPv6 uses the
28-byte prefix (family, port, flowinfo, address) shared by the Windows
`sockaddr_in6`.


### `fn sockAddrFromStorage(`storage`)`

Decode a C `sockaddr_storage` (from `recvfrom`/`getsockname`/`getpeername`)
into a typed `SockAddr`.


### `fn startup(``)`

`WSAStartup(2, 2)`: initialize Winsock before creating any `Socket`. Fails
with `error.StartupFailed` (always off Windows). Call `cleanup` when done.


### `fn cleanup(``)`

`WSACleanup`: release the process's Winsock state. Safe to call once after
a successful `startup`; a no-op off Windows.


### `fn appendDigit(`out, di, value`)`

### `fn appendByteDecimal(`out, di, value`)`

### `fn appendHexNibble(`out, di, nibble`)`

### `fn formatIp(`ip, out`)`

Format `ip` as a dotted IPv4 or hexadecimal IPv6 text into `out` (no NUL).
Pure Ara (runs on every host); returns the byte count or `null` when `out`
is too small. IPv6 uses the compressed-free canonical form (`a:b:c:...`).


### `fn parseIp4(`text`)`

Parse a dotted IPv4 literal (`a.b.c.d`) into four octets. Pure Ara; returns
`null` on malformed input. Does not accept hostnames.


### `fn inetNtop(`ip, out`)`

`inet_ntop` through the shim: write `ip` as UTF-8 text into `out` and return
the byte count excluding NUL. Prefer `formatIp` for a pure-Ara path that
also works off Windows; this wrapper pins the Winsock entry point. Fails
with `error.Other` off Windows.


### `fn portToService(`port, service`)`

### `fn resolveInto(`host, port, family, socktype, out`)`

`getaddrinfo`: resolve UTF-8 `host` and host-order `port` into caller
`out` endpoints (up to `out.len`). Prefer `AF_UNSPEC`/`SOCK_STREAM` hints.
Returns the number of addresses written. Fails with `error.Other` off
Windows or when Winsock reports failure. Requires a prior successful
`startup`. No `[*c]` / `addrinfo` list is exposed.


### `fn resolve(`host, port`)`

Resolve UTF-8 `host`:`port` to the first address (`AF_UNSPEC` /
`SOCK_STREAM`). Equivalent to `resolveInto` with a one-slot buffer. Fails
with `error.Other` off Windows.


