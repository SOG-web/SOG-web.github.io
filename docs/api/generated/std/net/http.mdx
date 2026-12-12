---
title: "std.net.http"
description: "Generated API reference for std.net.http."
sidebar:
  label: "std.net.http"
---

# API Reference: `std.net.http`

Source: `net/http.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

HTTP/1.1 client + lightweight server helpers.

Response head parsing (status line, headers), chunked transfer decoding,
redirects, cookies, and proxy tunneling are pure Ara. TLS uses
`tls.TlsStream` (vendored mbedTLS + compiled-in Mozilla CA bundle /
caller trust anchors via `TlsConfig`). Plain `http://` uses `net.TcpStream`.

## Production surface

- `Connection` reuses one `TcpStream` for sequential keep-alive requests
(HTTP/1.1 persistent by default, `Connection: close` ends reuse),
honouring `Content-Length`, `Transfer-Encoding: chunked`, and
close-delimited bodies while reusing its framing scratch.
- Redirects resolve relative `Location` values through `net.url.resolve`
(301/302/303/307/308); `requestChain` also reports the followed hops.
`Client.max_redirects` caps the chain.
- `requestDecoded` negotiates `Accept-Encoding: gzip, deflate` and decodes
the response body with the streaming `compress.Inflater`.
- `Header.iter`/`Header.getOr`/`Header.countOf` cover repeated headers and
case-insensitive lookup; chunked bodies decode either as one buffer
(`dechunk`) or over a live socket (`Connection`).
- Every socket is configured with the `Client.timeout` read/write options;
transport failures surface as `Timeout`/`ConnectionClosed`.
- Server helpers: `ServerLimits` / `readRequestLimited` /
`ParsedRequest` / `matchRoute` / `ServerGate` for accept-loop limits and
cooperative graceful shutdown.

## API contract

- Ownership: header/body slices borrow caller buffers; `Connection` owns
its socket until `close`.
- Allocation: one-shot helpers allocate nothing; framing scratch is
caller-owned. No ambient allocator.
- Blocking: socket I/O blocks the calling thread. Cancellation is polled
between redirects / keep-alive rounds via timeouts, not mid-read.
- Thread safety: `Client` is value-copied and same-thread unless shared
behind a `Mutex`; `ServerGate` is an atomic flag (`Send`/`Sync`).
- Trust: TLS and socket FFI stay inside `std.net.tls` / `std.net.socket`.

---

## Structs

### `const Response = struct`

**Fields:**

- `status`
- `body_len`

### `const FullResponse = struct`

Full response: status + body length + parsed response headers. Header
entry slices borrow `header_buf` (the caller-supplied head scratch);
they stay valid as long as `header_buf` is untouched.


**Fields:**

- `status`
- `body_len`
- `headers`

### `const Client = struct`

**Fields:**

- `timeout`
- `max_redirects`
- `headers`
- `proxy_url`

### `const HeaderEntry = struct`

**Fields:**

- `name`
- `value`

### `const Header = struct`

Ordered multi-map of HTTP header fields. Names compare case-insensitively
(like the reference); values are untouched. Entries borrow caller memory.


**Fields:**

- `entries`
- `count`

**Methods:**

- `fn add(...)`

  Append `name: value`. Reports `Failed` when full.

- `fn set(...)`

  Set `name: value`, replacing every existing entry under that name.

- `fn remove(...)`

  Remove every entry under `name` (case-insensitive). Missing is a no-op.

- `fn get(...)`

  First value under `name`, or null (case-insensitive).

- `fn contains(...)`

  True when any entry sits under `name` (case-insensitive).

- `fn values(...)`

  All values under `name` into `out`. Returns the total count (which may
  exceed `out.len`; only the prefix is stored).

- `fn getOr(...)`

  First value under `name`, or `fallback` when absent (case-insensitive).

- `fn countOf(...)`

  Number of entries stored under `name` (case-insensitive).

- `fn iter(...)`

  Iterate entries in on-wire order, filtered to `name`; pass an empty
  name to walk every entry. The returned iterator borrows this header.


### `const HeaderIter = struct`

Iterator over `Header` entries returned by `Header.iter`. Names compare
case-insensitively; entries borrow the header they came from.


**Fields:**

- `header`
- `name`
- `index`

**Methods:**

- `fn next(...)`

  Next matching entry, or null at the end.


### `const Cookie = struct`

A cookie: `name=value` plus the common `Set-Cookie` attributes (subset of
the reference `Cookie` struct — no expiry clock or raw passthrough).


**Fields:**

- `name`
- `value`
- `path`
- `domain`
- `max_age`
- `has_max_age`
- `secure`
- `http_only`
- `same_site`

### `const ProxyInfo = struct`

**Fields:**

- `host_z`
- `port`
- `username`
- `password`
- `is_socks`

### `const ServerLimits = struct`

Accept-loop / request-size limits for the lightweight server helpers.


**Fields:**

- `max_header_bytes`
- `max_body_bytes`

### `const ServerGate = struct`

Cooperative shutdown flag shared by an accept loop and a signal/control
task. `Send`/`Sync` through atomic stores; same-thread reads are fine too.


**Fields:**

- `flag`

**Methods:**

- `fn init(...)`
- `fn requestShutdown(...)`
- `fn isShutdown(...)`

### `const ParsedRequest = struct`

Borrowed view of a request line + header block inside a caller buffer.


**Fields:**

- `method`
- `target`
- `header_bytes`
- `body`

### `const RedirectHop = struct`

One followed redirect, recorded by `requestChain`. Slices borrow the
caller-supplied chain buffer.


**Fields:**

- `status`
- `method`
- `location`
- `url`

### `const ChainResponse = struct`

Result of `requestChain`: the final response plus the followed hops.


**Fields:**

- `status`
- `body_len`
- `headers`
- `final_url`
- `hops`
- `hop_count`

### `const Connection = struct`

One HTTP/1.1 connection reused across sequential requests.

The connection owns its `TcpStream`: `close` shuts it down and is
idempotent, and the `drop fn` hook closes an open stream at scope exit.
The socket is never shared or pooled; a `Connection` value moves like the
stream it wraps.

`request` sends one request and reads exactly one response, honouring
`Content-Length`, `Transfer-Encoding: chunked`, and close-delimited
bodies. Reuse follows RFC 9112: HTTP/1.1 stays open unless a `Connection`
field carries `close`; HTTP/1.0 stays open only with `keep-alive`; a
close-delimited body or a transport error closes the socket. Connect,
read, and write use `Client.timeout`, wired through the socket options.


**Fields:**

- `stream`
- `host_buf`
- `host_len`
- `port`
- `reusable`
- `is_open`
- `scratch`

**Methods:**

- `fn close(...)`

  Close the socket. Idempotent; safe to combine with the `drop` hook.

- `fn isOpen(...)`

  True while the socket is open (even if the last response forbade
  reuse).

- `fn canReuse(...)`

  True when another request may be sent on this socket.

- `fn host(...)`

  Origin host text (no port) copied at `open`.

- `fn originPort(...)`

  Origin port resolved from the URL.

- `fn open(...)`

  Dial `url_text` and return a connection that owns the socket on
  success. Plain `http://` only (a reuse-capable TLS session is future
  work); the client's proxy configuration is honoured for the dial and
  `client.timeout` is applied to connect, read, and write.

- `fn writeRequest(...)`

  Render and send one request. `path_and_query` is origin-form
  (`/path?query`); `body` is sent verbatim after the head. The helper
  always appends `Connection: keep-alive`, so callers should not set a
  `Connection` field of their own.

- `fn readResponse(...)`

  Read exactly one response. `headers_out` is reset first; its entries
  borrow `header_buf`. Bodies larger than `body_out` are drained so the
  socket stays in sync (reported as `body_len == body_out.len`).

- `fn request(...)`

  One request/response exchange: `writeRequest` then `readResponse` with
  the caller's reused buffers.


### `const ConnectionPool = struct`

A small pool of idle keep-alive `Connection`s keyed by origin
(host + port), reusing sockets across requests to the same origin
instead of dialing per request. Plain `http://` origins only
(`Connection.open` is plain-only; HTTPS/proxy dials still go
through `acquire`'s open path and fail `UnsupportedScheme` there —
use `request`/`requestFull` for those). Idle connections whose
peer closed meanwhile are pruned on `acquire`. There is no idle
timeout eviction: `max_idle` bounds the pool, and `deinit` closes
everything.


**Fields:**

- `idle`
- `max_idle`

**Methods:**

- `fn init(...)`

  Creates an empty pool. `max_idle == 0` selects the default (16).

- `fn deinit(...)`

  Closes every idle connection and frees pool storage.

- `fn idleCount(...)`

  Number of idle connections currently pooled.

- `fn acquire(...)`

  Returns a reusable connection for `url_text`'s origin (host +
  port), opening a new one when none is idle. Non-reusable idle
  entries are pruned as a side effect.

- `fn release(...)`

  Returns `conn` to the pool when it is still reusable and the
  pool is below `max_idle`; otherwise closes it.


### `const ConnReader = struct`

Streaming body reader over a live connection: consumes the bytes already
read past the response head (`pending`) before issuing socket reads.


**Fields:**

- `stream`
- `pending`
- `pos`
- `scratch`

**Methods:**

- `fn take(...)`

  Copy up to `dest.len` bytes, draining `pending` first. Returns 0 only
  for an empty `dest`.

- `fn takeExact(...)`

  Fill `dest` exactly, or report `ConnectionClosed`.

- `fn takeLine(...)`

  Read one CRLF- or LF-terminated line into `scratch`, returning its
  length with the terminator removed.

- `fn takeByte(...)`

## Functions

### `fn clientInit(``)`

### `fn get(`client, url, body_out`)`

GET `url` into `body_out`. Returns status + body length (capped by buffer).


### `fn post(`client, url, content_type, body, body_out`)`

POST `body` to `url` with `content_type` (e.g. `application/json`).


### `fn request(`client, method, url_text, content_type, body, body_out`)`

### `fn requestFull(`client, method, url_text, content_type, body, body_out, header_buf`)`

Same as `request` but also returns the final response's headers.
`header_buf` stages the raw response head; `headers` entries borrow it.


### `fn copyUrl(`src, dest`)`

### `fn resolveRedirect(`base_url, location, dest`)`

Resolve a `Location` value against the request URL into `dest` using the
RFC 3986 relative-reference rules (`net.url.resolve`): absolute URLs pass
through, origin-absolute paths inherit scheme and authority, and bare
relatives merge against the base path's directory (dot segments removed).


### `fn defaultPort(`scheme`)`

### `fn parsePort(`port_text, fallback`)`

### `fn isHttps(`scheme`)`

### `fn isHttp(`scheme`)`

### `fn headerNew(``)`

### `fn lowerByte(`c`)`

### `fn headerNameEql(`a, b`)`

### `fn hasHeaderToken(`value, token`)`

True when the comma-separated header value carries `token`
(case-insensitive, `;`-parameters ignored — matches the reference token
scan used for `Transfer-Encoding: chunked`).


### `fn responseKeepsAlive(`head, headers`)`

Whether a connection may be reused after this response head, following
RFC 9112: HTTP/1.1 is persistent unless a `Connection` field carries the
`close` token; HTTP/1.0 is close-delimited unless `Connection` carries
`keep-alive`. The head starts with the status line.


### `fn methodText(`m`)`

### `fn methodFromStr(`s`)`

Parse a method token; unknown tokens default to GET (like the reference).


### `fn statusMessage(`code`)`

Reason phrase for common status codes (empty for the rest).


### `fn isSuccess(`code`)`

### `fn isRedirectCode(`code`)`

Redirect statuses the client follows (301/302/303/307/308).


### `fn isClientError(`code`)`

### `fn isServerError(`code`)`

### `fn parseU64(`s`)`

### `fn parseSetCookie(`line`)`

Parse one `Set-Cookie:` value (`name=value[; attrs...]`). Returns null on
a malformed pair. Slices borrow the input.


### `fn isCookieNameValid(`name`)`

### `fn cookieUnquote(`v`)`

### `fn parseCookieHeader(`value, out`)`

Parse a `Cookie:` request header (`n=v; n=v`) into `out`. Returns the
total pair count (may exceed `out.len`).


### `fn cookieHeader(`cookies, dest`)`

Render `Cookie: n=v; n=v` into `dest`. Returns bytes written or null.


### `fn appendBytes(`dest, src`)`

### `fn hexVal(`c`)`

### `fn dechunk(`src, dest`)`

Decode chunked transfer encoding (`size CRLF data CRLF ... 0 CRLF CRLF`)
into `dest`. Returns bytes written. Malformed framing is `Protocol`;
an undersized `dest` is `Failed`. Chunk extensions are rejected (the
reference decoder accepts none either).


### `fn exchangeOnce(`client, method, url, req_headers, content_type, body, body_out, header_buf, headers_out`)`

### `fn pathOrSlash(`path`)`

### `fn writeUsize(`dest, value`)`

### `fn appendRequest(`out, method, path, query, host, port, headers, content_type, body_len, connection`)`

Render the request line + headers (no body). Follows the reference:
explicit Host/User-Agent/Content-Length win over defaults; Content-Length
is always emitted (even 0); caller headers render in order; cookies ride
inside `headers` as ordinary `Cookie:` entries. `connection` is the value
of the automatic `Connection` field (`"close"` for one-shot exchanges,
`"keep-alive"` for reused `Connection`s).


### `fn appendSlice(`out, pos, bytes`)`

### `fn copyHostZ(`host, host_buf`)`

### `fn exchangePlain(`client, method, url, req_headers, content_type, body, body_out, header_buf, headers_out`)`

### `fn dialTarget(`client, host_z, port, host`)`

Dial the origin directly, or through the configured proxy (CONNECT tunnel
for `http://` proxies, SOCKS5 for `socks5://` proxies).


### `fn parseProxyInto(`raw, storage`)`

Parse `scheme://[user[:pass]@]host[:port]` into proxy dial info.
`storage` holds the NUL-terminated proxy host; other slices borrow `raw`.


### `fn proxyConnect(`stream, host, port, username, password`)`

CONNECT `host:port` through an open proxy connection. Expects 200.


### `fn readHeadTcp(`stream, buf`)`

Read until the end of the response head (`\r\n\r\n`). Returns bytes read.


### `fn exchangeTls(`client, method, url, req_headers, content_type, body, body_out, header_buf, headers_out`)`

### `fn isH2(`stream`)`

### `fn exchangeH2(`client, stream, method, url, req_headers, content_type, body, body_out, header_buf, headers_out`)`

HTTP/2 exchange over a negotiated-`h2` stream (takes ownership).
Response fields borrow `header_buf` (used as the HPACK arena), so
`headers_out` stays valid while the caller holds the buffer.


### `fn isH2Hop(`name`)`

### `fn exchangeTlsStream(`client, stream, method, url, req_headers, content_type, body, body_out, header_buf, headers_out`)`

### `fn portOf(`u`)`

### `fn readAllTcp(`stream, buffer`)`

### `fn readAllTls(`stream, buffer`)`

### `fn parseResponse(`raw, body_out, header_buf, headers_out`)`

Parse a complete response: status line, headers (entries borrow
`header_buf`, which stages a copy of the head), then the body — dechunked
when `Transfer-Encoding` carries `chunked`, otherwise raw bytes capped by
`body_out`. Content codings (gzip/deflate) are not decoded here; use
`requestDecoded` to negotiate and decode them.


### `fn findHeadEnd(`raw`)`

### `fn parseStatus(`head`)`

Status code from `HTTP/1.1 200 OK` (reason optional, like the reference).


### `fn findCrlf(`buf, start`)`

### `fn parseHead(`head, header_buf, headers_out`)`

Split the head into `Header` entries. The head is copied into `header_buf`
first so entries borrow caller-owned memory. Malformed lines are skipped;
a head that does not fit is an error.


### `fn writeResponse(`stream, status, content_type, body`)`

Write a fixed HTTP/1.1 response on an accepted stream (route-less server case).


### `fn writeResponseOn(`stream, status, content_type, body, keep_alive`)`

Like `writeResponse`, with an explicit connection disposition:
`keep_alive=false` sends `Connection: close`; `true` sends
`Connection: keep-alive` so the client may reuse the stream for the
next request (the pair a pooled exchange needs).


### `fn readRequest(`stream, buffer`)`

Drain one HTTP request's headers from `stream` into `buffer`.


### `fn serverLimitsDefault(``)`

### `fn parseRequestLine(`head`)`

Parse `METHOD SP target SP HTTP/1.x` from a request head.


### `fn readRequestLimited(`stream, buffer, limits`)`

Like `readRequest`, but refuses heads larger than `limits.max_header_bytes`
and optionally drains a `Content-Length` body capped by
`limits.max_body_bytes`. Returns a `ParsedRequest` whose slices borrow
`buffer`.


### `fn matchRoute(`req, method, route`)`

Exact path match for a routing foundation (`METHOD` + absolute path).


### `fn requestDecoded(`allocator, client, method, url_text, content_type, body, encoding, body_out, wire_buf, header_buf`)`

Like `requestFull`, but negotiates a content coding and decodes the final
response body.

- `encoding = .gzip_deflate` adds `Accept-Encoding: gzip, deflate` unless
the caller's default headers already carry one.
- `wire_buf` stages the raw body after transfer decoding (chunked framing
removed) — size it for the compressed payload.
- `body_out` receives the decoded body. A decoded body that does not fit
reports `error.BodyTooLarge`; a `deflate` payload that is not
zlib-wrapped is retried as raw DEFLATE; any other coding reports
`error.UnsupportedEncoding`.
- Redirects follow the same policy as `requestFull` (RFC 3986 resolution,
303 -> GET, 301/302 POST -> GET, 307/308 preserve method and body, at
most `client.max_redirects` hops).

Ownership: every buffer is caller-owned. The only allocation is the
`Inflater`'s `z_stream` state, taken from `allocator` and released before
returning; an `identity` response allocates nothing. Header entries in the
result borrow `header_buf`.


### `fn decodeBody(`allocator, encoding, headers, wire, wire_len, body_out`)`

Copy or decode a wire body into `body_out`.

`Encoding.identity` copies the bytes (capped by `body_out`) and allocates
nothing. With `.gzip_deflate` the `Content-Encoding` of `headers` picks
the decoder:

- missing/`identity`: copy as-is;
- `gzip`/`x-gzip`: RFC 1952 streaming inflate;
- `deflate`: RFC 1950 streaming inflate, retried as raw DEFLATE (RFC 1951)
when a server sends the headerless form;
- anything else: `error.UnsupportedEncoding`.


### `fn copyWireBody(`wire, wire_len, body_out`)`

### `fn inflateInto(`allocator, container, src, dest`)`

Streaming-inflate `src` into `dest`. Returns bytes written;
`error.BodyTooLarge` when `dest` fills first, `error.Protocol` for
malformed or truncated input.


### `fn inflateDeflate(`allocator, src, dest`)`

`deflate` is RFC 1950 zlib on paper, but servers commonly send the
headerless RFC 1951 form: try zlib first and retry raw on a malformed
stream. The staged `src` makes the retry cheap.


### `fn requestChain(`client, method, url_text, content_type, body, body_out, header_buf, chain_buf`)`

Like `requestFull`, but the redirect policy is observable: the final
response is returned with every hop that was followed.

- Relative `Location` values resolve against the current URL with RFC 3986
rules (`url.resolve`).
- 303 rewrites the method to GET (except HEAD); 301/302 rewrite POST to
GET; 307/308 replay the original method and body. A rewrite drops the
body and its content headers.
- At most `min(client.max_redirects, MAX_CHAIN_HOPS)` hops are followed;
exceeding that reports `error.TooManyRedirects`.
- Each hop opens its own connection, exactly like `requestFull`.

Ownership: `chain_buf` stages hop locations, resolved URLs, and the final
URL; the returned slices borrow it. `body_out`/`header_buf` are the usual
caller-owned body and head storage.


### `fn chainCopy(`buf, used, src`)`

Copy `src` into `buf` at `used` and return the staged view, or null when
the chain buffer is full.


### `fn requestPooled(`pool, client, method, url_text, content_type, body, body_out, header_buf`)`

One pooled exchange: acquire a connection for `url_text`'s origin,
send one request, return the connection to the pool, and report
status/body/headers. Single exchange only (no redirect following —
use `requestFull` for redirect chains). `headers` entries borrow
`header_buf` as in `requestFull`.


### `fn readSomeResult(`stream, dest`)`

One socket read, mapping transport results onto the client error set:
`Timeout` for an expired `Client.timeout`, `ConnectionClosed` for EOF.


### `fn readHeadResult(`stream, buf`)`

Read through the end of the response head (`\r\n\r\n`). Returns the total
bytes read, which may include body bytes already received.


### `fn readContentLength(`reader, declared, body_out`)`

Read a `Content-Length` body of `declared` bytes, copying at most
`body_out.len` bytes and draining the rest so the connection stays in sync.


### `fn readUntilClose(`reader, body_out`)`

Read until the peer closes (close-delimited body), capping the copied
bytes at `body_out.len` while draining the remainder.


### `fn readChunkedBody(`reader, body_out`)`

Decode a `Transfer-Encoding: chunked` body, capping the copied bytes at
`body_out.len` while draining the remainder and consuming trailers.


### `fn parseChunkSize(`line`)`

Parse a chunk-size line: hex digits with an optional `;extensions` tail
(ignored). Sizes beyond 2^40 are treated as protocol errors.


### `fn __araba_test_0(``)`

### `fn __araba_test_1(``)`

### `fn __araba_test_2(``)`

### `fn __araba_test_3(``)`

### `fn __araba_test_4(``)`

### `fn __araba_test_5(``)`

### `fn __araba_test_6(``)`

### `fn __araba_test_7(``)`

### `fn __araba_test_8(``)`

### `fn __araba_test_9(``)`

### `fn __araba_test_10(``)`

### `fn __araba_test_11(``)`

## Enums

### `const Method = enum`

- `.get`
- `.head`
- `.post`
- `.put`
- `.delete`
- `.patch`
- `.options`
- `.connect`

### `const Encoding = enum`

- `.identity`
- `.gzip_deflate`

