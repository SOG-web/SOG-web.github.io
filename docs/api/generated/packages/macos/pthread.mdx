---
title: "macos.pthread"
description: "Generated API reference for macos.pthread."
sidebar:
  label: "macos.pthread"
---

# API Reference: `macos.pthread`

Source: `macos/src/pthread.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

The pthread subset the Darwin hosted path needs, over `<pthread.h>` (part
of the `macos` package).

Import as `const pthread = @import("macos.pthread");`. `Mutex` wraps the
Darwin opaque mutex record; `self` exposes the calling thread's identity as
an integer.

C boundary: the opaque record is a private field and every call goes
through `darwin_uapi`; `self` converts the raw `pthread_t` pointer to a
`usize` so no `[*c]` is exposed.

Ownership: `Mutex.init` allocates an OS mutex the caller releases with
`destroy`. A `Mutex` must not be copied while held.

Runnable example (exit code `42`):

```ara
const pthread = @import("macos.pthread");

fn main() u8 {
if (pthread.self() == 0) {
return 1;
}
var mutex = pthread.Mutex.init() orelse return 2;
if (mutex.lock() != 0) {
return 3;
}
if (mutex.unlock() != 0) {
return 4;
}
if (mutex.destroy() != 0) {
return 5;
}
return 42;
}
```

---

## Structs

### `const Mutex = struct`

A Darwin `pthread_mutex_t` (default attributes). Create with `init` (which
fails with `null` only on resource exhaustion) and release with `destroy`.


**Fields:**

- `inner`

**Methods:**

- `fn init(...)`

  `pthread_mutex_init` with default attributes. Returns `null` when the
  OS cannot create the mutex.

- `fn lock(...)`

  `pthread_mutex_lock`: block until the mutex is held. Returns the raw
  pthread error code (`0` on success).

- `fn unlock(...)`

  `pthread_mutex_unlock`: release the mutex. Returns the raw pthread error
  code (`0` on success).

- `fn destroy(...)`

  `pthread_mutex_destroy`: release the OS mutex. Returns the raw pthread
  error code (`0` on success).


## Functions

### `fn self(``)`

`pthread_self`: the calling thread's identity, converted from the opaque
`pthread_t` pointer to an integer. `0` means the call failed (it does not
fail on Darwin).


