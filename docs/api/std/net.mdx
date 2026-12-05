---
title: Networking
description: std.net — TCP, UDP, and Unix sockets, IP addresses, DNS, TLS, URLs, an HTTP client, and readiness waits for event-driven servers.
sidebar:
  label: Networking
  icon: network
  order: 7
---

`std.net` talks to other machines. A *socket* is an operating-system handle for one
end of a conversation: a TCP stream is a reliable byte pipe, a UDP socket sends
separate datagrams, and a listener waits for incoming connections. Higher layers
add name lookup, encryption (TLS), and protocols such as HTTP.

## When to reach for it

| You need | Use |
| --- | --- |
| A TCP client or server | `std.net.socket`: `TcpStream`, `TcpListener` |
| Datagrams (UDP) or local sockets | `UdpSocket`, `UnixStream`, `UnixListener` |
| Parse or print an IP address or `host:port` | `std.net.ip` |
| Turn a host name into addresses | `std.net.dns` |
| An encrypted connection | `std.net.tls`: `TlsStream` |
| Fetch a web page | `std.net.http`: `get`, `post`, `Connection` |
| Split a URL into pieces, or percent-encode text | `std.net.url` |
| One thread serving many sockets | [`std.os.poller`](/docs/api/std/os#waiting-for-many-descriptors-stdospoller), or `std.net.evented` |
| Read or write a file, not a socket | [`std.fs`](/docs/api/std/fs) |

All sockets block by default: `accept` waits for a client and `read` waits for
data. Section "Non-blocking sockets" below shows the other mode.

## Import

```ara
const socket = @import("std.net.socket");
const ip = @import("std.net.ip");
const url = @import("std.net.url");
```

The other leaves are `dns`, `tls`, `http`, `http2`, `evented`, `uv`, `smtp`,
`websocket`, `socks`, `ftp`, and `jsonrpc`.

## A first example

This program starts a server on the loopback address (`127.0.0.1`, the machine
talking to itself), connects a client to it, sends four bytes, and checks them on
the other side. It touches no external network and exits with `0`.

```ara
const socket = @import("std.net.socket");
const str = @import("std.text.str");

fn main() u8 {
    var listener = socket.TcpListener.bind("127.0.0.1", 0, 1) catch return 1;
    const port = listener.localPort();

    var client = socket.TcpStream.connect("127.0.0.1", port, null) catch return 2;
    var server = listener.accept() catch return 3;

    const message: []const u8 = "ping";
    client.writeAll(message) catch return 4;

    var buffer: [8]u8 = [0];
    const n = server.read(buffer[0..]);
    if (n != message.len) return 5;
    if (!str.eql(buffer[0..n], message)) return 6;

    client.close();
    server.close();
    listener.close();
    return 0;
}
```

Port `0` asks the operating system for any free port, and `localPort()` reads back
which one it chose. `connect(host, port, timeout)` resolves the host and connects;
`null` means no time limit. `writeAll` keeps writing until every byte is sent.
`read` returns `0` at end of stream.

## Key types and functions

Sockets are *resources*: each holds a file descriptor, closes it when it goes out of
scope, and `close()` may also be called early (calling it twice is harmless). The
module documentation still recommends closing explicitly, which keeps the moment of
release visible.

| Name | What it does | Can it fail | Allocates / owner |
| --- | --- | --- | --- |
| `TcpListener.bind(host, port, backlog)` | Listen on an address | `NetError` | you close it (or drop it) |
| `listener.accept()` | Wait for and return the next client | `NetError` | you own the stream |
| `listener.tryAccept()` | `?TcpStream`: next waiting client, or `null` | `NetError` | you own the stream |
| `TcpStream.connect(host, port, timeout)` | Resolve and connect | `NetError` | you own the stream |
| `connectAddr(addr, timeout)`, `connectStart(addr)` | Connect to a `SocketAddr`; or start without blocking | `NetError` | you own the stream |
| `stream.read(buffer)`, `write(buffer)` | Best-effort transfer; return a count | no (see Pitfalls) | no |
| `stream.readResult(buffer)` | Read that reports errors; clean end of stream is `error.Closed` | `NetError` | no |
| `stream.writeAll(buffer)` | Write every byte | `NetError` | no |
| `stream.shutdown(how)` | Close the read side, the write side, or both | `NetError` | no |
| `setReadTimeout`, `setWriteTimeout`, `setNoDelay`, `setKeepalive` | Socket options | `NetError` | no |
| `localAddr()`, `peerSocketAddr()` | `ip.SocketAddr` of each end | `NetError` | no |
| `UdpSocket.bind(host, port)`, `sendTo`, `recvFromAddr` | Send and receive datagrams | `NetError` | you close it |
| `UnixStream.connect(path)`, `UnixListener.bind(path, backlog)` | Local-machine sockets | `NetError` | you close it |
| `socket.resolveFirst(host, port, buffer)` | Resolve a name without opening a socket | `NetError` | no |

`NetError` is `ResolveFailed`, `ConnectFailed`, `Timeout`, `BindFailed`,
`AcceptFailed`, `Closed`, or `Failed`. Hosts for `bind` and `connect` are
`[:0]const u8`, a slice that ends in a zero byte; a string literal qualifies.

### Addresses, URLs, and DNS

| Name | What it does |
| --- | --- |
| `ip.Ipv4Addr.parse(text)`, `Ipv6Addr.parse`, `IpAddr.parse` | `?` address from text; `null` on bad input |
| `ip.SocketAddr.parse(host, port)` | An address and a port; accepts `[::1]` brackets |
| `addr.formatBuf(dest)` | `?[]const u8` text: `a.b.c.d:port` or `[addr]:port` |
| `addr.isLoopback()`, `isPrivate()` (IPv4), `isMulticast()`, `isUnspecified()` | Classify an address |
| `url.parse(text)` | `Url` with `scheme`, `host`, `port`, `path`, `query`, `fragment` slices into `text` (`ParseError`) |
| `url.parseReference(text)` | Same for a relative reference such as `/a?b` |
| `url.resolve(dest, base, ref)` | Join a reference onto a base URL |
| `url.encodeComponent(component, dest, src)`, `decodeComponent` | Percent-encode or decode into your buffer; `null` if it does not fit |
| `url.QueryMap.parse(allocator, raw)` | Query string as key and value pairs; call `deinit` |
| `dns.resolveIp(host)`, `resolveIpv4`, `resolveIpv6`, `resolveAll(host, out)` | System name lookup (`DnsError`) |
| `dns.Resolver` | A direct DNS client over UDP for A, AAAA, CNAME, MX, TXT, SRV, and PTR records |

```ara
const ip = @import("std.net.ip");
const url = @import("std.net.url");
const str = @import("std.text.str");

fn main() u8 {
    const addr = ip.SocketAddr.parse("127.0.0.1", 8080) orelse return 1;
    var buf: [64]u8 = [0];
    const text = addr.formatBuf(buf[0..]) orelse return 2;
    if (!str.eql(text, "127.0.0.1:8080")) return 3;

    const u = url.parse("http://example.com:8080/a/b?x=1#top") catch return 4;
    if (!str.eql(u.host, "example.com")) return 5;
    if (!str.eql(u.port, "8080")) return 6;
    if (!str.eql(u.path, "/a/b")) return 7;
    if (!str.eql(u.query, "x=1")) return 8;
    if (!str.eql(u.fragment, "top")) return 9;
    return 0;
}
```

The `Url` fields are views into the text you parsed, so keep that text alive while
you use them.

## Common patterns

### Non-blocking sockets and a poller

A server that must handle many connections on one thread cannot let any single
`read` wait. It puts sockets in *non-blocking* mode, where a call that has nothing
to do returns immediately with `WouldBlock`, and uses a poller to learn which
sockets are ready. See [`std.os.poller`](/docs/api/std/os#waiting-for-many-descriptors-stdospoller).

| Method | Behavior |
| --- | --- |
| `TcpListener.setNonBlocking(bool)`, `TcpStream.setNonBlocking(bool)` | Switch the mode. A non-blocking listener is readable when a client is waiting. |
| `TcpListener.tryAccept()` | `NetError!?TcpStream`: the next waiting client, or `null`. The stream is already non-blocking and close-on-exec. Call until `null` to drain the backlog. |
| `TcpStream.connectStart(addr)` and `finishConnect()` | Start a connection without blocking. Register `fd()` with a poller for writable; when it fires, `finishConnect()` returns `true` (connected), `false` (still pending), or `error.ConnectFailed`. |
| `TcpStream.readSome(buffer)` | At least one byte, or `WouldBlock` (nothing yet) or `Closed` (peer finished). |
| `TcpStream.writeSome(buffer)` | As many bytes as the send buffer takes now, possibly fewer, or `WouldBlock`. Send the rest when the socket is writable. |

`readSome` and `writeSome` return `std.os.fd.FdError`; see the
[OS page](/docs/api/std/os) for the list. That page also holds a complete
one-thread echo server built from these pieces.

### Timeouts

`TcpStream.connect(host, port, timeout)` takes an optional `std.time.time.Duration`
that bounds the connect attempt: `error.Timeout` on expiry, `error.ConnectFailed`
for other failures. `setReadTimeout` and `setWriteTimeout` bound later calls, and
`null` restores waiting forever. `readResult` retries when a signal interrupts it
and maps an expired receive timeout to `error.Timeout`.

### TLS and HTTP

`TlsStream.connect(host, port, timeout)` makes the TCP connection and performs the
TLS handshake. *TLS* encrypts the stream and checks the server's certificate against
a CA bundle (a list of trusted certificate authorities) built into the library.
The result has `read`, `readResult`, `writeAll`, and `close`, like a `TcpStream`.
`connectWith` takes a `TlsConfig` to change the verification policy (`.required`,
`.optional`, `.none`), add your own CA certificate, or pick the ALPN protocol list.
`TlsListener` accepts TLS clients on the server side.

`std.net.http` is an HTTP/1.1 client:

| Name | What it does |
| --- | --- |
| `clientInit()` | A `Client` with a 30 second timeout and up to 5 redirects |
| `get(client, url, body_out)` | GET into your buffer; returns `Response { status, body_len }` |
| `post(client, url, content_type, body, body_out)` | POST a body |
| `requestFull`, `requestDecoded`, `requestChain` | Also return headers; decode gzip and deflate; report redirect hops |
| `Connection.open(client, url)` | Reuse one connection for several requests |
| `writeResponse`, `readRequest`, `readRequestLimited`, `matchRoute` | Helpers for writing a small server |

`HttpError` includes `InvalidUrl`, `UnsupportedScheme`, `ConnectFailed`, `Timeout`,
`TooManyRedirects`, `ConnectionClosed`, and `BodyTooLarge` (the response did not
fit your buffer). An `https://` URL goes through `TlsStream`.

:::warning[TLS and HTTP examples need a live server]
A runnable TLS or HTTP example needs a reachable host, so this page does not ship
one. To try the client, bind a `TcpListener` on `127.0.0.1`, serve a fixed
response, and point `get` at `http://127.0.0.1:<port>/`.
:::

### Waiting without a thread per task: `std.net.evented`

`std.net.evented` waits on descriptors you own, through an
`EventedIo` executor from [`std.sync`](/docs/api/std/sync). It never opens a socket.

| API | Result |
| --- | --- |
| `waitReadable(io, fd, deadline)` | Register a one-shot read interest, pump until ready, deadline, or cancel, then deregister |
| `waitWritable(io, fd, deadline)` | The same for write interest |
| `accept(io, listen_fd, deadline)` | Wait for readiness and return an accepted descriptor |

`deadline` is an optional `time.Instant` on the monotonic clock. The error type is
`EventedNetError`: `RegisterFailed`, `Timeout`, `Canceled`, `IoFailed`.

### The polled loop in `std.net.uv`

Despite its name, `std.net.uv` is not libuv; the registry records libuv as retired.
It is an older, callback-free API over the same native poller. You drive
`Loop.run(mode)` and then inspect handle state. Prefer `evented` or `std.os.poller`
for new code.

| Type | Methods |
| --- | --- |
| `Loop` | `new`, `deinit`, `run(.Default/.Once/.NoWait)`, `stop`, `alive`, `now` |
| `Timer` | `new(loop)`, `start(timeout_ms, repeat_ms)`, `stop`, `expiredCount`, `active`, `close`, `deinit` |
| `TcpHandle` | `new(loop)`, `connect(host, port)`, `connectState`, `waitConnected`, `read`, `writeAll`, `port`, `close`, `deinit` |
| `TcpServer` | `new(loop)`, `bind(host, port)`, `listen(backlog)`, `port`, `accept`, `close`, `deinit` |

Hosts here are numeric addresses only; resolve names with `std.net.dns` first.

### Other protocols

| Module | What it is |
| --- | --- |
| `std.net.http2` | Experimental HTTP/2 framing and header compression. Not a stable session API; use `std.net.http`. |
| `std.net.websocket` | WebSocket client over `ws://` and `wss://` |
| `std.net.smtp` | SMTP mail submission, with STARTTLS and attachments |
| `std.net.socks` | SOCKS5 client tunnel |
| `std.net.ftp` | FTP client |
| `std.net.jsonrpc` | JSON-RPC 2.0 server logic with no transport: text in, text out |

## Pitfalls

- **`read` and `write` hide errors.** They return a byte count, where `0` can mean
  end of stream, no progress, or a hard failure. Use `readResult` and `writeAll` when
  the difference matters.
- **`write` can write less than you asked.** Use `writeAll`, or loop on `writeSome`.
- **One slow peer blocks a blocking server.** Use non-blocking mode and a poller for
  more than a handful of clients.
- **Writing to a closed peer can kill the process.** On POSIX, a write to a socket
  whose peer has gone raises `SIGPIPE`. Call `signal.ignorePipe()` or write with
  `std.os.fd.sendSome`, which `TcpStream.writeSome` already uses.
- **Handles are not thread-safe.** Do not share one stream between threads without a
  lock from [`std.sync`](/docs/api/std/sync).
- **Parsed views borrow their text.** `url.parse` and `ip.SocketAddr.parse` keep slices
  of the input; zone names and URL parts die with that buffer.
- **Windows is not validated.** The hosted Windows runtime is not yet validated.

## Status

<Status id="std.core" />

## Full API

[std.net](/docs/api/generated/std/net), with the leaves
[socket](/docs/api/generated/std/net/socket),
[ip](/docs/api/generated/std/net/ip),
[dns](/docs/api/generated/std/net/dns),
[tls](/docs/api/generated/std/net/tls),
[http](/docs/api/generated/std/net/http),
[http2](/docs/api/generated/std/net/http2),
[url](/docs/api/generated/std/net/url),
[evented](/docs/api/generated/std/net/evented),
[uv](/docs/api/generated/std/net/uv),
[smtp](/docs/api/generated/std/net/smtp),
[websocket](/docs/api/generated/std/net/websocket),
[socks](/docs/api/generated/std/net/socks),
[ftp](/docs/api/generated/std/net/ftp), and
[jsonrpc](/docs/api/generated/std/net/jsonrpc).
