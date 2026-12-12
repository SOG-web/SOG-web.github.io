---
title: "std.net.url"
description: "Generated API reference for std.net.url."
sidebar:
  label: "std.net.url"
---

# API Reference: `std.net.url`

Source: `net/url.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

URL parse / join / query helpers (Go `net/url` subset).

`parse` keeps the original strict absolute form (`scheme://authority...`)
and borrows every component from the input text. New surface:
`parseReference` (relative references), userinfo + IPv6 authority
handling, `host_kind`, canonical `port`, `format`/`formatAlloc` round
trips, per-component percent encode/decode (`Component`), a parsed
`QueryMap`, and RFC 3986 relative resolution (`resolve`/`resolveAlloc`).

---

## Structs

### `const Url = struct`

**Fields:**

- `scheme`
- `host`
- `port`
- `path`
- `query`
- `fragment`
- `user`
- `password`
- `host_kind`
- `has_user_info`
- `has_password`
- `has_query`
- `has_fragment`

**Methods:**

- `fn formatBuf(...)`

  Reassemble into `dest`, preserving which components were present.

- `fn formatAlloc(...)`
- `fn withScheme(...)`

  Copy of this URL with the scheme replaced.

- `fn withHost(...)`

  Copy of this URL with the host replaced (kind reclassified).

- `fn withPath(...)`

  Copy of this URL with the path replaced.

- `fn withQuery(...)`

  Copy of this URL with the query replaced (present, possibly empty).

- `fn withFragment(...)`

  Copy of this URL with the fragment replaced (present, possibly empty).

- `fn normalize(...)`

  RFC 3986 normalization into `dest`: scheme and domain host
  lowercased, default port dropped, dot segments removed from the
  path, and percent-encoded unreserved characters decoded in path
  and query. Returns `null` when a component exceeds the scratch
  limits (paths/queries over 1024 bytes) or `dest` is too small.


### `const QueryPair = struct`

One decoded `key=value` pair of a query string.


**Fields:**

- `key`
- `value`

### `const QueryMap = struct`

An ordered, owned list of decoded query pairs. Free with `deinit` (or let
the `drop` hook do it).


**Fields:**

- `pairs`
- `length`
- `capacity`
- `bytes`
- `bytes_capacity`
- `allocator`

**Methods:**

- `fn parse(...)`

  Parse `raw` (the text after `?`) into ordered, percent-decoded pairs.
  `+` decodes to a space; `key` without `=` gets an empty value.

- `fn count(...)`
- `fn at(...)`
- `fn get(...)`

  First value for `key`, or `null` when absent. The empty value of a
  bare `key` (or `key=`) returns an empty slice, not `null`.

- `fn deinit(...)`
- `fn formatBuf(...)`

  Re-encode as `key=value&key=value`; every pair keeps its `=`.

- `fn formatAlloc(...)`

### `const Query = struct`

**Methods:**

- `fn parse(...)`
- `fn encode(...)`
- `fn decode(...)`

## Functions

### `fn hostKindName(`kind`)`

Case name of `kind` (`domain`/`ipv4`/`ipv6`) for diagnostics.


### `fn copyLowerAscii(`dest, src`)`

### `fn isDefaultPort(`scheme, port`)`

### `fn hexVal(`c`)`

### `fn decodeUnreserved(`dest, src`)`

Decodes `%XX` escapes for unreserved characters only (RFC 3986
§6.2.2.2); other escapes pass through unchanged.


### `fn blankUrl(`s`)`

### `fn parse(`s`)`

Parse `s` into scheme/host/port/path/query/fragment views into `s`.
Requires an absolute URL (`scheme://...`); see `parseReference` for
relative references.


### `fn parseTail(`url, rest_in`)`

### `fn parseReference(`s`)`

Parse an absolute URL or a relative reference (RFC 3986):
`scheme://...`, `//authority/...`, `/path`, `path?query#fragment`.


### `fn parseAfterScheme(`url, rest_in`)`

### `fn parseAuthority(`url, authority`)`

### `fn setPort(`url, text`)`

### `fn isValidScheme(`s`)`

### `fn isIpv6Literal(`text`)`

### `fn isIpv4Literal(`host`)`

### `fn classifyHost(`host`)`

### `fn hasAuthority(`url`)`

### `fn urlTextLen(`url`)`

### `fn writeStr(`dest, pos, text`)`

### `fn writeUrl(`dest, url`)`

### `fn encodeComponent(`component, dest, src`)`

`component.encode(dest, src)` without needing a value binding.


### `fn decodeComponent(`component, dest, src`)`

`component.decode(dest, src)` without needing a value binding.


### `fn componentAllowed(`kind, c`)`

### `fn upperHexDigit(`nibble`)`

### `fn writeUpperHex(`dest, pos, byte`)`

### `fn componentHexValue(`c`)`

### `fn decodeInto(`dest, at, src`)`

### `fn writeQueryMap(`dest, map`)`

Query-string front door: `Query.parse(allocator, raw)` returns the same
`QueryMap` as `QueryMap.parse`, and `encode` mirrors `encodeQuery`.


### `fn percentEncode(`dest, src`)`

Percent-encode bytes that are not unreserved into `dest`.


### `fn isUnreserved(`c`)`

### `fn percentDecode(`dest, src`)`

Decode percent-encoded `src` into `dest`. Returns length or `null`.


### `fn encodeQuery(`dest, keys, values`)`

Encode `key=value` pairs (`keys`/`values` parallel) into `dest` as a query string.


### `fn resolve(`dest, base_text, ref_text`)`

Resolve `ref_text` against absolute `base_text`, writing the result into
`dest` (returns bytes written, or `null` when inputs are invalid or
`dest` is too small). Implements RFC 3986 merge + dot-segment removal.


### `fn resolveAlloc(`a, base_text, ref_text`)`

Allocating `resolve`.


### `fn resolveParsed(`dest, base, ref`)`

### `fn mergePaths(`dest, base, ref_path`)`

RFC 3986 5.2.3: base path up to (and including) its last '/', then ref.


### `fn removeDotSegments(`dest, path`)`

RFC 3986 5.2.4 applied to a fresh output buffer.


### `fn removeLastSegment(`dest, out_len`)`

### `fn join(`dest, base, rel`)`

Join base URL string with a relative path (simple: replace path if `rel`
starts with `/`, else append after trimming trailing slash on base path).


### `fn joinAbsolute(`dest, base, path`)`

## Enums

### `const HostKind = enum`

- `.domain`
- `.ipv4`
- `.ipv6`

### `const Component = enum`

- `.path`
- `.query`
- `.fragment`
- `.userinfo`

