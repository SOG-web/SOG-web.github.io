---
title: "macos.lock"
description: "Generated API reference for macos.lock."
sidebar:
  label: "macos.lock"
---

# API Reference: `macos.lock`

Source: `macos/src/lock.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

`os_unfair_lock` over `<os/lock.h>` (part of the `macos` package).

Import as `const lock = @import("macos.lock");`. `UnfairLock` is the modern,
priority-inheriting replacement for `OSSpinLock`; it is a plain value with no
kernel object to release.

C boundary: the C struct lives in a private field and every call goes
through `darwin_uapi`; the public surface exposes only the Ara-native
`UnfairLock` and `bool`/`void`. No `[*c]`.

Ownership: `init` owns nothing and needs no `destroy`; the value must not be
copied or moved while locked (the kernel tracks the owning thread by
address).

Runnable example (exit code `42`):

```ara
const lock = @import("macos.lock");

fn main() u8 {
var unfair = lock.UnfairLock.init();
unfair.lock();
unfair.unlock();
if (unfair.tryLock()) {
unfair.unlock();
}
return 42;
}
```

---

## Structs

### `const UnfairLock = struct`

An `os_unfair_lock`. Create it with `init`, then `lock`/`unlock`.


**Fields:**

- `inner`

**Methods:**

- `fn init(...)`

  A zero-initialized lock (`OS_UNFAIR_LOCK_INIT`). Takes no arguments.

- `fn lock(...)`

  `os_unfair_lock_lock`: block until the calling thread owns the lock.
  Borrows the lock for the duration of the call.

- `fn tryLock(...)`

  `os_unfair_lock_trylock`: attempt to acquire the lock without blocking.
  Returns `true` when the calling thread now owns it.

- `fn unlock(...)`

  `os_unfair_lock_unlock`: release the lock. The calling thread must own
  it.


