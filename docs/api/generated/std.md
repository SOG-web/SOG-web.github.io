---
title: "std"
description: "Generated API reference for std."
sidebar:
  label: "std"
---

# API Reference: `std`

Source: `lib.ara`

Declaration reference generated from SIR by `araba doc` (imports are not resolved by the single-file path).

---

The Ara standard library root.

`@import("std")` returns this container. Each member re-exports one domain
module (`std.mem`, `std.collections`, `std.text`, `std.io`, `std.fs`,
`std.net`, `std.time`, `std.sync`, `std.crypto`, `std.hash`,
`std.encoding`, `std.compress`, `std.log`, `std.testing`, `std.math`,
`std.debug`, `std.meta`, `std.cli`, `std.readline`, `std.datatypes`,
`std.eventbus`, `std.pool`, `std.rand`).

## Allocator model

There is no hidden global allocator. Code that allocates takes an explicit
`*const dyn std.mem.alloc.Allocator` (usually `std.mem.alloc.SmpAllocator`).
At runtime, `runtime.process` installs a default allocator into the ambient
`App`/`context`; library code should still accept an allocator parameter so
it stays testable.

## Example

`@import("std")` returns this root container, but declarations are reached
by importing the leaf module directly. Exit code `0`.

```ara
const math = @import("std.math");

fn main() u8 {
if (math.max(i32, 1, 2) != 2) return 1;
return 0;
}
```

Qualified access through the root (`std.math.max`) is not accepted yet,
so every example imports the specific leaf module
(`@import("std.mem.mem")`, `@import("std.io.io")`, ...).

---

## Submodules

- [`std.cli`](/docs/api/generated/std/cli)
- [`std.collections`](/docs/api/generated/std/collections)
- [`std.compress`](/docs/api/generated/std/compress)
- [`std.console`](/docs/api/generated/std/console)
- [`std.crypto`](/docs/api/generated/std/crypto)
- [`std.datatypes`](/docs/api/generated/std/datatypes)
- [`std.debug`](/docs/api/generated/std/debug)
- [`std.debug_dwarf`](/docs/api/generated/std/debug_dwarf)
- [`std.encoding`](/docs/api/generated/std/encoding)
- [`std.eventbus`](/docs/api/generated/std/eventbus)
- [`std.fmt`](/docs/api/generated/std/fmt)
- [`std.fs`](/docs/api/generated/std/fs)
- [`std.hash`](/docs/api/generated/std/hash)
- [`std.io`](/docs/api/generated/std/io)
- [`std.log`](/docs/api/generated/std/log)
- [`std.math`](/docs/api/generated/std/math)
- [`std.mem`](/docs/api/generated/std/mem)
- [`std.meta`](/docs/api/generated/std/meta)
- [`std.net`](/docs/api/generated/std/net)
- [`std.os`](/docs/api/generated/std/os)
- [`std.platform`](/docs/api/generated/std/platform)
- [`std.pool`](/docs/api/generated/std/pool)
- [`std.process`](/docs/api/generated/std/process)
- [`std.rand`](/docs/api/generated/std/rand)
- [`std.readline`](/docs/api/generated/std/readline)
- [`std.str`](/docs/api/generated/std/str)
- [`std.sync`](/docs/api/generated/std/sync)
- [`std.testing`](/docs/api/generated/std/testing)
- [`std.text`](/docs/api/generated/std/text)
- [`std.time`](/docs/api/generated/std/time)

