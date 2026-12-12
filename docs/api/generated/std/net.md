---
title: "std.net"
description: "Generated API reference for std.net."
sidebar:
  label: "std.net"
---

# API Reference: `std.net`

Source: `net/mod.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Networking: sockets, DNS, TLS, and application protocols.

Members: `socket` (`TcpStream`/`TcpListener`/`UdpSocket` and fd helpers),
`ip` (address parsing/formatting), `dns`, `tls`, `http`, `http2`, `url`,
`smtp`, `websocket`, `socks`, `ftp`, `jsonrpc`, `uv` (polled Loop/Timer/TCP façade over
native EventedIo; prefer `evented` for new code), and `evented` (native epoll/kqueue/IOCP helpers).
All sockets are blocking by default; `evented` waits without one OS thread
per task. Values are closed explicitly (they are not drop-managed).

---

## Submodules

- [`std.net.dns`](/docs/api/generated/std/net/dns)
- [`std.net.evented`](/docs/api/generated/std/net/evented)
- [`std.net.ftp`](/docs/api/generated/std/net/ftp)
- [`std.net.http`](/docs/api/generated/std/net/http)
- [`std.net.http2`](/docs/api/generated/std/net/http2)
- [`std.net.ip`](/docs/api/generated/std/net/ip)
- [`std.net.jsonrpc`](/docs/api/generated/std/net/jsonrpc)
- [`std.net.multipart`](/docs/api/generated/std/net/multipart)
- [`std.net.smtp`](/docs/api/generated/std/net/smtp)
- [`std.net.socket`](/docs/api/generated/std/net/socket)
- [`std.net.socks`](/docs/api/generated/std/net/socks)
- [`std.net.sse`](/docs/api/generated/std/net/sse)
- [`std.net.tls`](/docs/api/generated/std/net/tls)
- [`std.net.url`](/docs/api/generated/std/net/url)
- [`std.net.websocket`](/docs/api/generated/std/net/websocket)

