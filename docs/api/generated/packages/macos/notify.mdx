---
title: "macos.notify"
description: "Generated API reference for macos.notify."
sidebar:
  label: "macos.notify"
---

# API Reference: `macos.notify`

Source: `macos/src/notify.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

Darwin notification-center client over `<notify.h>` (part of the `macos`
package).

Import as `const notify = @import("macos.notify");`. Each call returns the
raw `uint32_t` `NOTIFY_STATUS_*` code from the API (compare it against
`statusOk()`); this mirrors libSystem rather than inventing a second error
taxonomy.

C boundary: names cross as `[:0]const u8` (NUL-terminated, so `name.ptr` is
valid for the call); token/state pointers are ordinary Ara pointers. No
`[*c]` is exposed.

Ownership: `statusOK`/`post` own nothing; `registerCheck` returns a token
the caller releases with `cancel`.

Runnable example (exit code `42`):

```ara
const notify = @import("macos.notify");

fn main() u8 {
var token: i32 = 0;
if (notify.registerCheck("com.araba.example.check", &token) != notify.statusOk()) {
return 1;
}
var state: u64 = 0;
if (notify.getState(token, &state) != notify.statusOk()) {
return 2;
}
if (notify.post("com.araba.ola118.example") != notify.statusOk()) {
return 3;
}
if (notify.cancel(token) != notify.statusOk()) {
return 4;
}
return 42;
}
```

---

## Functions

### `fn statusOk(``)`

`NOTIFY_STATUS_OK`: the call succeeded.


### `fn statusInvalidName(``)`

`NOTIFY_STATUS_INVALID_NAME`: the name was malformed or too long.


### `fn statusInvalidToken(``)`

`NOTIFY_STATUS_INVALID_TOKEN`: the token is not a live registration.


### `fn statusNotAuthorized(``)`

`NOTIFY_STATUS_NOT_AUTHORIZED`: the process may not use the name.


### `fn statusServerNotFound(``)`

`NOTIFY_STATUS_SERVER_NOT_FOUND`: the notification server is unavailable.


### `fn post(`name`)`

`notify_post`: post `name`, waking every registered observer.


### `fn registerCheck(`name, token`)`

`notify_register_check`: allocate a check token for `name`.


### `fn check(`token, changed`)`

`notify_check`: report whether `token` has changed since the last check.


### `fn setState(`token, state`)`

`notify_set_state`: store the 64-bit `state` against `token`.


### `fn getState(`token, state`)`

`notify_get_state`: read the 64-bit state stored against `token`.


### `fn cancel(`token`)`

`notify_cancel`: release `token`.


### `fn isValidToken(`token`)`

`notify_is_valid_token`: whether `token` is a currently live registration.


