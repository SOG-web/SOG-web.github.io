---
title: "std.encoding.utf"
description: "Generated API reference for std.encoding.utf."
sidebar:
  label: "std.encoding.utf"
---

# API Reference: `std.encoding.utf`

Source: `encoding/utf.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

UTF-16 / UTF-32 transcoding against validated UTF-8.

All conversions are strict: malformed UTF-8, lone surrogates, and
out-of-range codepoints are errors, never replacement characters.
Length helpers compute the exact destination size so callers can
allocate once; encoders return `error.BufferTooSmall` before writing
past the destination (partial output may already be present).

---

## Functions

### `fn encodeUtf8(`cp, dest, pos`)`

### `fn utf16Len(`src`)`

Number of UTF-16 code units needed for validated UTF-8 `src`.


### `fn encodeUtf16(`dest, src`)`

Encode validated UTF-8 `src` as UTF-16 (surrogate pairs for astral
codepoints). Returns code units written.


### `fn nextUtf16(`src, index`)`

### `fn utf8LenFromUtf16(`src`)`

Byte length of `src` (UTF-16) transcoded to UTF-8, validated.


### `fn decodeUtf16(`dest, src`)`

Decode UTF-16 `src` (surrogate pairs joined, lone surrogates are
`error.Invalid`) as UTF-8 into `dest`. Returns bytes written.


### `fn utf8LenOf(`cp`)`

### `fn utf32Len(`src`)`

Codepoint count of validated UTF-8 `src` (= UTF-32 length).


### `fn encodeUtf32(`dest, src`)`

Encode validated UTF-8 `src` as UTF-32 codepoints.


### `fn utf8LenFromUtf32(`src`)`

Byte length of UTF-32 `src` transcoded to UTF-8, validated
(surrogate values are `Invalid`, values above U+10FFFF `OutOfRange`).


### `fn decodeUtf32(`dest, src`)`

Decode UTF-32 `src` as UTF-8 into `dest`.


### `fn validateScalar(`cp`)`

### `fn mapUtf8Error(`err`)`

