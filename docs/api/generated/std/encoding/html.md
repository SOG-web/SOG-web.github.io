---
title: "std.encoding.html"
description: "Generated API reference for std.encoding.html."
sidebar:
  label: "std.encoding.html"
---

# API Reference: `std.encoding.html`

Source: `encoding/html.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

HTML character escaping and entity-reference decoding.

`escapeAlloc` / `escapeInto` / `escapedLength` replace exactly five ASCII
characters with named references:

`&` -> `&amp;`   `<` -> `&lt;`   `>` -> `&gt;`
`"` -> `&quot;`  `'` -> `&apos;`

The apostrophe is emitted as the named HTML5 form `&apos;` (not the numeric
`&#39;`). All other bytes, including other UTF-8 sequences, pass through
unchanged. Escaping is the exact inverse of `unescapeAlloc` for these five
characters.

`unescapeAlloc` decodes:

- named references: the ASCII five above, `nbsp`, the complete Latin-1
set (`iexcl` through `yuml`, code points 160-255), and a curated set of
common typographic references (`mdash`, `ndash`, `lsquo`, `rsquo`,
`ldquo`, `rdquo`, `dagger`, `Dagger`, `bull`, `hellip`, `permil`,
`euro`, `trade`, `minus`, `ne`, `larr`, `rarr`);
- decimal numeric references: `&#123;`;
- hexadecimal numeric references: `&#x1F;` and `&#X1F;`.

Decoding rules:

- Named references are case-sensitive and limited to 32 bytes between
`&` and `;` (longer or unterminated sequences are literal text).
- Numeric references must be non-empty, must not overflow `u32`, must be
in `1..=0x10FFFF`, and must not name a UTF-16 surrogate; otherwise the
whole `&...;` sequence is copied through byte for byte.
- Unknown names and malformed references are copied through unchanged,
including the `&` and the `;`, so unescaping is lossless for text that
contains no valid reference.
- A stray `&` with no `;` within the name-length limit is copied as-is.

All functions are pure and allocator-explicit; none touch ambient state.

---

## Functions

### `fn escapeFor(`c`)`

Replacement for `c`, or `null` when `c` is not one of the five escaped
ASCII characters.


### `fn escapedLength(`text`)`

Number of bytes `escapeInto` writes for `text` (the escaped length).


### `fn escapeInto(`dest, text`)`

Escape `text` into `dest` without allocating.

Returns the number of bytes written, which is `escapedLength(text)`, or
`null` when `dest` is smaller than that. On `null`, `dest` is untouched.


### `fn escapeAlloc(`allocator, text`)`

Escape `text` into a fresh allocator-owned buffer of exactly
`escapedLength(text)` bytes. The caller frees the result with
`allocator.free(u8, result)`.


### `fn namedEntity(`name`)`

Code point for a case-sensitive named reference, or `null` when the name is
not in the curated table. Every name is 2-6 bytes, so the cases are exact
byte comparisons.


### `fn hexDigit(`c`)`

### `fn parseNumericReference(`body`)`

Parse `#123`, `#x1F`, or `#X1F` (the body of `&...;` without `&` / `;`).
Returns `null` for malformed, zero, out-of-range, or surrogate values.


### `fn encodeCodepoint(`value, buffer`)`

### `fn decodeReference(`body, buffer`)`

Decode the body of a `&...;` reference (`amp`, `#39`, `#x27`, ...) into
`buffer`. Returns the number of bytes written, or `null` when the body is
not a supported reference or names a surrogate / out-of-range code point.


### `fn referenceEnd(`text, start`)`

Index of the `;` closing the reference that starts at `start`, searching at
most `MAX_REFERENCE_BODY` bytes. `null` when the reference is unterminated
or too long.


### `fn appendByte(`builder, value`)`

### `fn unescapeAlloc(`allocator, text`)`

Decode named and numeric HTML references in `text` into a fresh
allocator-owned buffer. Unknown or malformed `&...;` sequences are copied
through unchanged; no error is raised for them. The caller frees the result
with `allocator.free(u8, result)`.


