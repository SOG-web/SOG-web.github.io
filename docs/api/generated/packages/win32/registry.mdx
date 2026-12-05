---
title: "win32.registry"
description: "Generated API reference for win32.registry."
sidebar:
  label: "win32.registry"
---

# API Reference: `win32.registry`

Source: `win32/src/registry.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Win32 registry access (part of the `win32` package).

Import as `const registry = @import("win32.registry");`. Provides
`RegOpenKeyExW`/`RegCreateKeyExW`, typed `RegQueryValueExW` reads (string,
`REG_DWORD`, and `REG_QWORD`), typed writes, `RegDeleteValueW`,
`RegEnumValueW`/`RegEnumKeyExW` enumeration, `RegQueryInfoKey`, and
`RegCloseKey` as the drop-managed `Key` resource. New applications should
prefer the registry-free configuration path in `win32.environment`
(environment variables, current directory, module path) and only use the
registry to read settings another component already wrote.

Platform scope: Windows. Off Windows the predefined roots are `null` and
every operation fails with `error.Failed`; the host fixture pins that.

C boundary: every call goes through `win32_shim`; the public surface exposes
the `Key` resource, `RootKey`, slices of `u16`, `u32`/`u64`, and
`Win32Error` — never a `[*c]`. Paths/names are NUL-terminated UTF-16 and
must outlive the call. Ownership: `Key` owns the `HKEY` and releases it via
`close()`/`drop fn`; query/set/delete/enum borrow it.

Complete runnable example (`araba main.ara out && ./out`; exit code `42` on
any host: off Windows the open fails, which the example accepts):

```ara
const win32 = @import("win32");
const registry = @import("win32.registry");

fn main() u8 {
if (registry.KEY_READ() == 0 or registry.REG_SZ() == 0) {
return 1;
}
var subkey: [32]u16 = [0];
const len = win32.utf8ToUtf16("Software", subkey[0..]) orelse return 2;
var key = registry.Key.open(.current_user, subkey[0..len + 1], registry.KEY_READ()) catch {
return 42;
};
key.close();
return 42;
}
```

---

## Structs

### `const KeyInfo = struct`

Counts and size hints from `RegQueryInfoKey`.


**Fields:**

- `subkey_count`
- `max_subkey_units`
- `value_count`
- `max_value_name_units`
- `max_value_data_bytes`

### `const EnumValue = struct`

One `RegEnumValueW` result: name length (excluding NUL), Win32 value type,
and data byte count written into the caller buffer.


**Fields:**

- `name_units`
- `value_type`
- `data_len`

### `const Key = struct`

An open registry key. Owned and drop-managed: `close()`/`drop fn` release
the `HKEY` idempotently.


**Fields:**

- `handle`

**Methods:**

- `fn open(...)`

  `RegOpenKeyExW`: open `subkey_utf16` (NUL-terminated) under `root` with
  `access` (`KEY_READ()`/`KEY_WRITE()`/`KEY_ALL_ACCESS()`, optionally
  or-ed with `KEY_WOW64_64KEY()`/`KEY_WOW64_32KEY()`). Returns an owning
  `Key`; fails with the mapped `Win32Error` (always `error.Failed` off
  Windows). Uses `...`; no `[*c]` is exposed.

- `fn create(...)`

  `RegCreateKeyExW`: open or create `subkey_utf16` under `root`. Returns
  an owning `Key`; fails with the mapped `Win32Error` (always
  `error.Failed` off Windows). Uses `...`; no `[*c]` is exposed.

- `fn rawOrFail(...)`
- `fn queryString(...)`

  `RegQueryValueExW` for a string value: read the NUL-terminated UTF-16
  value named `name_utf16` into `out` and return the code-unit count
  excluding the trailing NUL. Accepts `REG_SZ`/`REG_EXPAND_SZ`; a
  different type fails with `error.InvalidData`, and a value that does not
  fit fails with `error.InsufficientBuffer`. Fails with the mapped
  `Win32Error` (always `error.Failed` off Windows).

- `fn queryDword(...)`

  `RegQueryValueExW` for a `REG_DWORD` value: read the little-endian
  32-bit value named `name_utf16`. A different type fails with
  `error.InvalidData`; fails with the mapped `Win32Error` (always
  `error.Failed` off Windows).

- `fn queryQword(...)`

  `RegQueryValueExW` for a `REG_QWORD` value: read the little-endian
  64-bit value named `name_utf16`. A different type fails with
  `error.InvalidData`; fails with the mapped `Win32Error` (always
  `error.Failed` off Windows).

- `fn setString(...)`

  `RegSetValueExW` for a `REG_SZ` value: store `value_utf16` (which must
  include its trailing NUL) under `name_utf16`. Fails with the mapped
  `Win32Error` (always `error.Failed` off Windows).

- `fn setDword(...)`

  `RegSetValueExW` for a `REG_DWORD` value: store `value` under
  `name_utf16`. Fails with the mapped `Win32Error` (always
  `error.Failed` off Windows).

- `fn setQword(...)`

  `RegSetValueExW` for a `REG_QWORD` value: store `value` under
  `name_utf16`. Fails with the mapped `Win32Error` (always
  `error.Failed` off Windows).

- `fn deleteValue(...)`

  `RegDeleteValueW`: remove the value named `name_utf16`. Fails with the
  mapped `Win32Error` (always `error.Failed` off Windows).

- `fn enumValue(...)`

  `RegEnumValueW`: read the value at zero-based `index` into `name`
  (UTF-16, receives a trailing NUL) and optional `data` bytes. Returns
  `error.NoMoreItems` when the enumeration is exhausted. Fails with the
  mapped `Win32Error` (always `error.Failed` off Windows for a closed or
  unavailable key). No `[*c]` is exposed.

- `fn enumKey(...)`

  `RegEnumKeyExW`: read the subkey name at zero-based `index` into `name`
  (UTF-16) and return the code-unit count excluding NUL. Returns
  `error.NoMoreItems` when exhausted. Fails with the mapped `Win32Error`
  (always `error.Failed` off Windows).

- `fn queryInfo(...)`

  `RegQueryInfoKey`: return subkey/value counts and max name/data sizes.
  Fails with the mapped `Win32Error` (always `error.Failed` off Windows).

- `fn close(...)`

  `RegCloseKey`: release the key. Idempotent; never fails (an error is
  discarded). `Key` is drop-managed, so this also runs at scope exit.


## Functions

### `fn KEY_READ(``)`

Registry key access rights for `open`/`create`; combine with bitwise-or.

Read the key's values and subkeys.


### `fn KEY_WRITE(``)`

Set or create the key's values.


### `fn KEY_ALL_ACCESS(``)`

Full access, including creating subkeys and links.


### `fn KEY_WOW64_64KEY(``)`

Access the 64-bit registry view from a 32-bit process (`KEY_WOW64_64KEY`).


### `fn KEY_WOW64_32KEY(``)`

Access the 32-bit registry view (`KEY_WOW64_32KEY`).


### `fn REG_SZ(``)`

`RegQueryValueExW` value types. The typed query accessors check the returned
type against these.

A NUL-terminated `REG_SZ` string.


### `fn REG_EXPAND_SZ(``)`

A NUL-terminated `REG_EXPAND_SZ` string (contains `%VAR%` references).


### `fn REG_DWORD(``)`

A little-endian 32-bit integer.


### `fn REG_QWORD(``)`

A little-endian 64-bit integer (`REG_QWORD`).


### `fn REG_MULTI_SZ(``)`

A double-NUL-terminated `REG_MULTI_SZ` string list.


### `fn REG_BINARY(``)`

Raw bytes.


### `fn rootRaw(`root`)`

### `fn openCurrentUser(`subkey_utf16`)`

Open a key under `HKEY_CURRENT_USER` for reading. Convenience for
`Key.open(.current_user, subkey_utf16, KEY_READ())`.


### `fn openLocalMachine(`subkey_utf16`)`

Open a key under `HKEY_LOCAL_MACHINE` for reading. Convenience for
`Key.open(.local_machine, subkey_utf16, KEY_READ())`.


## Enums

### `const RootKey = enum`

- `.current_user`
- `.local_machine`

