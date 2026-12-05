---
title: "macos.sysctl"
description: "Generated API reference for macos.sysctl."
sidebar:
  label: "macos.sysctl"
---

# API Reference: `macos.sysctl`

Source: `macos/src/sysctl.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

`sysctl(3)` over `<sys/sysctl.h>` (part of the `macos` package).

Import as `const sysctl = @import("macos.sysctl");`. The typed entry points
read a scalar or a byte buffer by name; the `CTL_*`/`KERN_*`/`HW_*` accessors
name the well-known keys so callers need not spell the raw integers.

C boundary: `sysctlbyname` runs through `...` where the output
buffer pointer crosses; failures are mapped through `posix.errnoError` into
the shared `posix.Errno` set. No `[*c]` is exposed.

Ownership: the caller owns `out`; the module writes `[0..n]` and returns the
byte count `n` (which includes a trailing NUL for string keys). Nothing is
retained.

Runnable example (exit code `42`):

```ara
const sysctl = @import("macos.sysctl");

fn main() u8 {
const ncpu = sysctl.u32ByMib(sysctl.ctlHw(), sysctl.hwNcpu()) catch return 1;
if (ncpu == 0) {
return 2;
}
var buffer: [256]u8 = undefined;
const n = sysctl.stringByMib(sysctl.ctlKern(), sysctl.kernOsType(), buffer[0..]) catch return 3;
if (n == 0) {
return 4;
}
return 42;
}
```

---

## Functions

### `fn ctlKern(``)`

`CTL_KERN`: the "high kernel" top-level control.


### `fn ctlHw(``)`

`CTL_HW`: generic CPU/IO information.


### `fn ctlVm(``)`

`CTL_VM`: virtual-memory information.


### `fn kernOsType(``)`

`KERN_OSTYPE`: the operating-system name (e.g. `Darwin`).


### `fn kernOsRelease(``)`

`KERN_OSRELEASE`: the kernel release string.


### `fn kernOsVersion(``)`

`KERN_OSVERSION`: the OS build number.


### `fn kernVersion(``)`

`KERN_VERSION`: the kernel compile-time version string.


### `fn kernHostname(``)`

`KERN_HOSTNAME`: the host name.


### `fn hwMachine(``)`

`HW_MACHINE`: the machine class.


### `fn hwModel(``)`

`HW_MODEL`: the specific machine model.


### `fn hwNcpu(``)`

`HW_NCPU`: the number of logical CPUs.


### `fn hwPagesize(``)`

`HW_PAGESIZE`: the software page size in bytes.


### `fn hwMemsize(``)`

`HW_MEMSIZE`: physical RAM in bytes (`u64`).


### `fn errnoFailure(``)`

### `fn byMib(`level, name, out`)`

Read the two-level `sysctl` key `(level, name)` (for example
`(ctlHw(), hwNcpu())`) into `out`, returning the number of bytes written.


### `fn u32ByMib(`level, name`)`

Read a 32-bit integer `sysctl` value by two-level key.


### `fn u64ByMib(`level, name`)`

Read a 64-bit integer `sysctl` value by two-level key.


### `fn stringByMib(`level, name, out`)`

Read a `sysctl` string by two-level key into `out` and return its length
excluding the trailing NUL.


### `fn byName(`name, out`)`

Read the `sysctl` value `name` into `out`, returning the number of bytes
written (including any trailing NUL for string keys).

On failure maps the current `errno` into `posix.Errno`; read
`posix.errnoValue` immediately after if the exact code matters.


### `fn u32ByName(`name`)`

Read a 32-bit integer `sysctl` value by name.


### `fn u64ByName(`name`)`

Read a 64-bit integer `sysctl` value by name.


### `fn stringByName(`name, out`)`

Read a `sysctl` string by name into `out` and return its length excluding
the trailing NUL (or the whole written length when the C call did not
NUL-terminate).


