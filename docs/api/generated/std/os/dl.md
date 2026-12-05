---
title: "std.os.dl"
description: "Generated API reference for std.os.dl."
sidebar:
  label: "std.os.dl"
---

# API Reference: `std.os.dl`

Source: `os/dl.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Dynamic loading of shared libraries (`dlopen`/`dlsym`).

`dlopen` returns a `DlHandle` that owns the library reference and is
released with `close`; `sym` resolves an exported symbol. `dlerror` reports
the last loader error. Borrowed symbol pointers are valid only while the
handle stays open.

The typed surface adds `loadPlugin`, `symOrNull`, typed `sym`, and
`RTLD_LOCAL`/`RTLD_GLOBAL` control. The descriptor surface is one exported
accessor (`plugin_descriptor`) returning an `extern struct` with an
`abi_version` field.

---

## Structs

### `const DlHandle = struct`

A dynamically loaded shared library handle.
Drop-managed resource: scope exit or `close()` invokes `dlclose` (idempotent).


**Fields:**

- `raw`

**Methods:**

- `fn close(...)`
- `fn sym(...)`

  Resolve symbol `name` in this library. Returns the raw symbol address
  as `*anyopaque`. Callers can cast to a typed function pointer via
  `@ptrCast(...)`.

- `fn symOrNull(...)`

  Resolve `name` or return `null` when the symbol is absent.

- `fn symTyped(...)`

  Resolve `name` and cast to `T` under `trust`.


### `const Plugin = struct`

A loaded plugin: owns the `DlHandle` and the resolved descriptor table.


**Fields:**

- `handle`
- `api`

**Methods:**

- `fn close(...)`

## Functions

### `fn claimAnyopaque(`pointer`)`

Claim manufactured/FFI `*anyopaque` as checked.


### `fn recordFailure(`symbol`)`

### `fn lastMissingSymbol(``)`

The symbol name from the most recent `SymbolMissing` (or null).


### `fn lastFailureMessage(``)`

The last `dlerror()` text captured alongside a failure (or null).


### `fn dlopen(`path, lazy`)`

Open a shared library at `path` (`null` opens the main program executable).
If `lazy` is true, unresolved symbols are resolved as code is executed (RTLD_LAZY);
otherwise, all undefined symbols are resolved immediately (RTLD_NOW).
Scope defaults to `global` for compatibility with the unscoped entry point.


### `fn dlopenScoped(`path, lazy, scope`)`

Open with explicit `RTLD_LOCAL` / `RTLD_GLOBAL` control.


### `fn classifyOpenFailure(``)`

### `fn dlerror(``)`

Retrieve the most recent error message from a dynamic linking call, or `null`.


### `fn loadPlugin(`path, expected_abi`)`

Load a plugin via the typed descriptor accessor.

Resolves `plugin_descriptor`, calls it to obtain `Api` by value, and
validates `api.abi_version == expected_abi`. `Api` must be an `extern
struct` whose first field is `abi_version: u32`.


## Enums

### `const Scope = enum`

- `.local`
- `.global`

