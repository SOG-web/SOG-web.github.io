---
title: "std.net.multipart"
description: "Generated API reference for std.net.multipart."
sidebar:
  label: "std.net.multipart"
---

# API Reference: `std.net.multipart`

Source: `net/multipart.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

`multipart/form-data` parsing and building (RFC 7578, RFC 2046 §5.1).

The parser borrows the caller's body buffer: every `Part` slice
(`name`, `filename`, `content_type`, `body`, `headers`) points into
it and stays valid while the body lives. The builder renders into a
caller-supplied buffer. No allocation anywhere.

---

## Structs

### `const Part = struct`

One body part. All slices borrow the parsed body buffer.


**Fields:**

- `headers`
- `name`
- `filename`
- `content_type`
- `body`

### `const Delim = struct`

**Fields:**

- `start`
- `after_line`
- `closing`
- `crlf_before`

### `const Iterator = struct`

Sequential part iterator over one multipart body.


**Fields:**

- `body`
- `boundary`
- `pos`
- `done`

**Methods:**

- `fn init(...)`

  Starts iteration. The boundary must be non-empty (<= 70 chars);
  bodies are scanned lazily by `next`.

- `fn next(...)`

  The next part, or `null` at the closing delimiter / end of input.
  `error.Malformed` on a truncated part (headers never terminated,
  or no closing delimiter before EOF after at least one part).

- `fn scanDelimiter(...)`

  Finds the next `--boundary` delimiter line at or after `from`.
  A delimiter must start a line: either at offset 0 (first
  delimiter may omit the leading CRLF) or right after a CRLF
  (which belongs to the delimiter, not the preceding part body).


### `const OutPart = struct`

One part to emit with `buildInto`.


**Fields:**

- `name`
- `filename`
- `content_type`
- `body`

## Functions

### `fn boundaryFromContentType(`content_type`)`

Extracts the `boundary` parameter from a `Content-Type` header value
(`multipart/form-data; boundary=...`, quoted or token form). Returns
`null` when absent or empty, and for boundaries outside the RFC 2046
length limit (1..70 chars).


### `fn indexOfByteFrom(`haystack, needle, from`)`

### `fn indexOfByte(`haystack, needle`)`

### `fn eqlIgnoreCaseAscii(`a, b`)`

### `fn headerValue(`headers, wanted`)`

Splits a header block into the returned params. `headers` is the raw
block; lookup is case-insensitive over header names.


### `fn findCrlf(`haystack, from`)`

### `fn findParamSep(`text, from`)`

Next `;` outside a quoted string at or after `from`.


### `fn dispositionParam(`disposition, wanted`)`

Extracts a `Content-Disposition` parameter (`name`/`filename`).
Handles quoted (with `\"`/`\\` escapes) and token forms.


### `fn findHeaderEnd(`body, from`)`

### `fn appendBytes(`dest, pos, bytes`)`

### `fn contentTypeHeader(`dest, boundary`)`

Renders the `Content-Type` header value for `boundary` into `dest`
(`multipart/form-data; boundary=...`). Returns bytes written.


### `fn buildInto(`dest, boundary, parts`)`

Renders a complete multipart body for `boundary` and `parts` into
`dest`. Returns bytes written, or `null` when `dest` is too small
or a boundary is invalid (empty or > 70 chars).


