---
title: "macos.cf"
description: "Generated API reference for macos.cf."
sidebar:
  label: "macos.cf"
---

# API Reference: `macos.cf`

Source: `macos/src/cf.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

CoreFoundation boundary probe for the `macos` package.

Import as `const cf = @import("macos.cf");`. The package manifest stays
libSystem-only — `build.ara` has no way to name a framework dependency
(no `-framework` support in the C-module link path) — so this module reaches
CoreFoundation through `posix.dl` (`dlopen`/`dlsym`) and exercises one
typed CF call (`CFStringCreateWithCString` + `CFStringGetLength` +
`CFRelease`) without changing the link story.

Platform scope: the macOS system-library path is hard-coded, so `open()`
fails with `error.OpenFailed` on every other host; callers off macOS must
treat the whole module as unavailable (the `posix`/`std` layers never
select it).

C boundary: symbols resolve to `*anyopaque` through `posix.dl` and are
cast to typed `*const export(.c) fn(...)` entries; no `[*c]` crosses into
public parameter or return types beyond the opaque `[*c]void` references
used inside `utf8CharCount`.

Ownership: `CoreFoundation` owns the opened `DlHandle`; call `close()`
after the final use (`DlHandle.close` is idempotent, but field `drop` is
not relied on here).

---

## Structs

### `const CoreFoundation = struct`

An opened CoreFoundation with the typed function pointers this module
uses. Create with `open()`; close with `close()`.


**Fields:**

- `lib`
- `create_string`
- `string_length`
- `cf_release`

**Methods:**

- `fn open(...)`

  `dlopen` the system CoreFoundation and resolve
  `CFStringCreateWithCString`, `CFStringGetLength`, and `CFRelease`.
  Fails with `error.OpenFailed` when the framework cannot be loaded
  (always off macOS) and `error.SymbolMissing` when a symbol is absent.

- `fn utf8CharCount(...)`

  Decode `text` (NUL-terminated UTF-8) into a `CFString` and return its
  UTF-16 code-unit length — one UTF-8 character per BMP code unit — or
  `null` when CoreFoundation rejects the byte sequence (invalid UTF-8).
  The intermediate `CFString` is released before returning.

- `fn close(...)`

  Close the underlying library handle. Idempotent (the `DlHandle`
  sentinel makes a second `close` a no-op).


