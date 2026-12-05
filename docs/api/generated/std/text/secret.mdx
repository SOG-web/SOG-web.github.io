---
title: "std.text.secret"
description: "Generated API reference for std.text.secret."
sidebar:
  label: "std.text.secret"
---

# API Reference: `std.text.secret`

Source: `text/secret.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Provenance-backed secret redaction at the formatting boundary.

`Secret(T)` is a move-only type factory: `Secret([]const u8)`, `Secret(u64)`,
and other instantiations wrap a payload so that redaction is a property of
the value rather than a call-site convention. Each instantiation renders as
`[redacted]` through the reflection default renderer (top level and nested
inside any aggregate, via automatic `impl Format` discovery) and its
payload is reachable only through the explicit
`raw` unwrap, which is visible at the call site. There is no implicit
conversion or format spec that reveals the payload: redaction applies before
any spec (`Format.format` takes no spec; padding/width can only apply to the
already redacted marker).

The companion `@(secret)` declaration attribute (compiler side) extends the
same redaction to arbitrary typed fields. Typed panic messages route through
this module's `raiseValue` / `raiseSecret` so the abort path never sees the
payload; `runtime.panic` stays byte-oriented and freestanding-lean.

---

## Structs

### `const Secret = struct`

Move-only secret wrapper for payload type `T`.

Instantiations such as `Secret([]const u8)` and `Secret(u64)` are usable as
field types and aliases. `impl Format for Secret(T)` is discovered by
`reflect.implements` for every monomorph, so nested rendering redacts
without per-type code. The empty `drop fn` makes the value a resource so it
cannot be copied implicitly (A3022); `render` borrows through
`*const Self` instead of copying.


**Fields:**

- `payload`

**Methods:**

- `fn wrap(...)`

  Wrap `value` as a secret. Reading it back is only possible through the
  explicit `raw` unwrap.

- `fn raw(...)`

  Explicit, call-site-visible unwrap: returns the raw payload and
  consumes the secret. This is the only std path from a `Secret(T)` to
  its value, so reading a secret is always a deliberate act. Steal
  suppresses auto-drop so a slice/pointer payload can leave without
  A3029, transferring ownership of `T` to the caller.


## Functions

### `fn formatValue(`dest, value`)`

Render `value` for a panic message through the reflection renderer. A
`Secret(T)`, `@(secret)` type, or nested secret field becomes `[redacted]`;
returns `null` when `dest` is too small (callers must fail closed).


### `fn raiseValue(`value`)`

Abort after rendering `value` through the same renderer used by human and
JSON sinks. The panic path never receives the raw payload of
a secret: redaction happens before `runtime.panic.raise`. When the stack
buffer cannot hold the rendering, fails closed on the redaction marker.


### `fn panicValue(`value`)`

Like `raiseValue`: abort with a rendered, redacted panic message.


### `fn raiseSecret(`token`)`

Abort with the redaction marker without reading `token`'s payload. Prefer
this when the panic is specifically about a `Secret(T)` and no surrounding
aggregate needs rendering.


