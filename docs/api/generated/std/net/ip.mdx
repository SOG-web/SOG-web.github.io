---
title: "std.net.ip"
description: "Generated API reference for std.net.ip."
sidebar:
  label: "std.net.ip"
---

# API Reference: `std.net.ip`

Source: `net/ip.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

IPv4/IPv6 addresses and socket addresses.

Text parsing/formatting is pure Ara (no libc round trip) so canonical
output is identical across platforms: lowercase hex, longest zero run
compressed, `::ffff:a.b.c.d` for IPv4-mapped addresses, and an optional
`%zone` scope suffix.

The unified v4/v6 value is declared twice on purpose. `IpAddr` is the
original name kept for `std.net.socket`/`std.net.dns` (which construct it
and call `IpAddr.parse`); `IpAddress` is the forward-facing name. The
bootstrap resolver cannot see through a `const IpAddress = IpAddr;` alias
for aggregate literals or static calls, so both are full
declarations with the same fields and methods, plus conversions
(`IpAddr.fromIpAddress` / `IpAddress.fromIpAddr`).

Both are one-field structs wrapping a tagged union so `impl Format` can
attach: the compiler only witnesses Format on structs. Switch
on `.tag` for case dispatch; construct with `fromIp4` / `fromIp6` / `parse`
or `IpAddr { .tag = .{ .v4 = ... } }`.

---

## Structs

### `const Ipv4Addr = struct`

**Fields:**

- `octets`

**Methods:**

- `fn localhost(...)`

  The loopback address `127.0.0.1`.

- `fn unspecified(...)`

  The "any" address `0.0.0.0` (bind to every interface).

- `fn broadcast(...)`

  The limited broadcast address `255.255.255.255`.

- `fn new(...)`

  Build an address from its four octets: `new(192, 168, 1, 10)` is `192.168.1.10`.

- `fn octets(...)`

  Raw network-order octets (e.g. for SOCKS address encoding).

- `fn parse(...)`

  Parse dotted-decimal text (`192.0.2.1`). Exactly four parts, no
  leading zeros, no whitespace or sign; mirrors the strictness of the
  previous `inet_pton`-backed implementation.

- `fn eql(...)`

  True when both addresses have the same four octets.

- `fn isLoopback(...)`

  True for any `127.0.0.0/8` address.

- `fn formatBuf(...)`

  Write the dotted-decimal text (`192.168.1.10`) into `buf` and return the written slice, or `null` if `buf` is shorter than 16 bytes.

- `fn formatInto(...)`
- `fn formatAlloc(...)`

  Dotted-decimal text in freshly allocated memory; the caller frees it with the same allocator.

- `fn isUnspecified(...)`

  True for `0.0.0.0`.

- `fn isBroadcast(...)`

  True for `255.255.255.255`.

- `fn isMulticast(...)`

  True for `224.0.0.0/4`.

- `fn isPrivate(...)`

  True for the RFC 1918 private ranges: `10/8`, `172.16/12`, `192.168/16`.

- `fn isLinkLocal(...)`

  169.254.0.0/16 (link-local).

- `fn isSiteLocal(...)`

  RFC 1918 private-use ranges (site-local): 10/8, 172.16/12, 192.168/16.


### `const Ipv6Addr = struct`

**Fields:**

- `octets`
- `zone`

**Methods:**

- `fn localhost(...)`

  The loopback address `::1`.

- `fn unspecified(...)`

  The "any" address `::`.

- `fn octets(...)`

  Raw network-order octets (e.g. for SOCKS address encoding).

- `fn zoneId(...)`

  The zone/scope id, or an empty slice when the address has none.

- `fn hasZone(...)`

  True when the address carries a zone (scope) id such as the `eth0` in `fe80::1%eth0`.

- `fn setZone(...)`

  Sets the zone/scope id. Rejects empty, oversized, and non-RFC-6874
  names. The slice is borrowed.

- `fn clearZone(...)`

  Remove the zone id.

- `fn fromIp4(...)`

  The IPv4-mapped form of `addr` (`::ffff:a.b.c.d`).

- `fn toIp4(...)`

  The embedded IPv4 address of a `::ffff:a.b.c.d` address, or `null`.

- `fn parse(...)`

  Parse RFC 4291 text: 1-4 hex digits per group, at most one `::`
  compression run, optional trailing embedded IPv4 (`::ffff:192.0.2.1`),
  optional `%zone` scope. Hex digits may be upper or lower case.

- `fn formatBuf(...)`

  Canonical RFC 5952 text: lowercase, longest zero run compressed,
  `::ffff:a.b.c.d` for IPv4-mapped, `%zone` suffix when present.

- `fn formatInto(...)`
- `fn formatAlloc(...)`

  Text form in freshly allocated memory; the caller frees it with the same allocator.

- `fn eql(...)`

  True when the 16 bytes (and zone id) match.

- `fn isLinkLocal(...)`

  fe80::/10

- `fn isSiteLocal(...)`

  fec0::/10 (deprecated site-local range).

- `fn isLoopback(...)`

  True for `::1`.

- `fn isUnspecified(...)`

  True for `::`.

- `fn isMulticast(...)`

  True for `ff00::/8`.


### `const ParsedV4 = struct`

**Fields:**

- `octets`
- `end`

### `const IpAddr = struct`

The original unified v4/v6 value. Kept for existing callers
(`std.net.socket`, `std.net.dns`); see `IpAddress` for the same API under
the forward-facing name. One-field struct wrapper around `IpAddrTag` so
wire-text `Format` is discoverable.


**Fields:**

- `tag`

**Methods:**

- `fn parse(...)`

  Parse IPv4 or IPv6 text; `null` if it is neither.

- `fn fromIp4(...)`

  Wrap an IPv4 address.

- `fn fromIp6(...)`

  Wrap an IPv6 address.

- `fn fromIpAddress(...)`

  Convert from the `IpAddress` spelling of the same value.

- `fn eql(...)`

  True when both are the same family and the same address.

- `fn isLoopback(...)`

  True for `127.0.0.0/8` or `::1`.

- `fn isUnspecified(...)`

  True for `0.0.0.0` or `::`.

- `fn isLinkLocal(...)`

  True for a link-local address (`169.254/16` or `fe80::/10`).

- `fn isSiteLocal(...)`

  True for a private/site-local address (IPv4 RFC 1918 ranges; IPv6 site-local).

- `fn isMulticast(...)`

  True for a multicast address (`224/4` or `ff00::/8`).

- `fn scopeId(...)`

  v6 zone/scope id; `null` for v4 or when no zone is present. Safe to
  return from a payload capture because the zone slice borrows text
  owned by the caller (it is not storage inside the union).

- `fn setScopeId(...)`

  Sets the v6 zone; fails for v4 or an invalid zone name.

- `fn formatBuf(...)`

  Wire text into `buffer` (dotted-decimal or canonical IPv6). Prefer
  `{}` / `render` for sinks — those route through `impl Format`.

- `fn formatAlloc(...)`

  Text form in freshly allocated memory; the caller frees it with the same allocator.


### `const IpAddress = struct`

Unified v4/v6 value under the forward-facing name (see the file header
for why this is a second declaration rather than an alias). Same struct-
wrapper shape as `IpAddr` so Format attaches.


**Fields:**

- `tag`

**Methods:**

- `fn parse(...)`

  Parse IPv4 or IPv6 text; `null` if it is neither.

- `fn fromIp4(...)`

  Wrap an IPv4 address.

- `fn fromIp6(...)`

  Wrap an IPv6 address.

- `fn fromIpAddr(...)`

  Convert from the older `IpAddr` spelling of the same value.

- `fn eql(...)`

  True when both are the same family and the same address.

- `fn isLoopback(...)`

  True for `127.0.0.0/8` or `::1`.

- `fn isUnspecified(...)`

  True for `0.0.0.0` or `::`.

- `fn isLinkLocal(...)`

  True for a link-local address (`169.254/16` or `fe80::/10`).

- `fn isSiteLocal(...)`

  True for a private/site-local address (IPv4 RFC 1918 ranges; IPv6 site-local).

- `fn isMulticast(...)`

  True for a multicast address (`224/4` or `ff00::/8`).

- `fn scopeId(...)`

  v6 zone/scope id; `null` for v4 or when no zone is present.

- `fn setScopeId(...)`

  Sets the v6 zone; fails for v4 or an invalid zone name.

- `fn formatBuf(...)`

  Wire text into `buffer`. Prefer `{}` / `render` for sinks.

- `fn formatAlloc(...)`

  Text form in freshly allocated memory; the caller frees it with the same allocator.


### `const SocketAddr = struct`

A typed IP address plus a native-endian port, with text round trips.


**Fields:**

- `ip`
- `port`

**Methods:**

- `fn v4(...)`

  A socket address from an IPv4 address and a port.

- `fn v6(...)`

  A socket address from an IPv6 address and a port.

- `fn fromIp4(...)`

  Same as `v4`.

- `fn fromIp6(...)`

  Same as `v6`.

- `fn fromIpAddr(...)`

  A socket address from either family (`IpAddr`) and a port.

- `fn fromAny(...)`

  A socket address from an `IpAddress` and a port.

- `fn parse(...)`

  Parse `host` (with or without enclosing `[ ]` for IPv6) plus `port`.
  Zone suffixes (`fe80::1%eth0`) borrow from `host`.

- `fn getPort(...)`

  The port number.

- `fn setPort(...)`

  Change the port number.

- `fn eql(...)`

  True when address and port both match.

- `fn formatBuf(...)`

  `a.b.c.d:port` for v4, `[addr%zone]:port` for v6.

- `fn formatInto(...)`
- `fn formatAlloc(...)`

  `address:port` text (IPv6 as `[address]:port`) in freshly allocated memory; the caller frees it.


## Functions

### `fn parseIpv4Tail(`text, start`)`

### `fn isValidZoneId(`name`)`

### `fn hexValue(`c`)`

### `fn hexDigit(`nibble`)`

### `fn writeStr(`buffer, pos, text`)`

### `fn writeDecU8(`buffer, pos, value`)`

### `fn writeHexGroup(`buffer, pos, value`)`

### `fn zoneOrNull(`v6`)`

### `fn writeDecU16(`buffer, pos, value`)`

### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

### `fn __araba_test_2(``)`

### `fn __araba_test_3(``)`

### `fn __araba_test_4(``)`

### `fn __araba_test_5(``)`

### `fn __araba_test_6(``)`

### `fn __araba_test_7(``)`

### `fn __araba_test_8(``)`

