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
`std.net`, `std.time`, `std.sync`, `std.atomic`, `std.crypto`, `std.hash`,
`std.encoding`, `std.compress`, `std.log`, `std.console`, `std.testing`,
`std.math`, `std.debug`, `std.meta`, `std.cli`, `std.readline`,
`std.eventbus`, `std.rand`, `std.os`, `std.process`, `std.platform`,
`std.term`).

## Ara-native domain layout

- **Core & Memory:** `std.mem` (slice/buffer primitives + `alloc`, `arena`, `slab`, `smp`, `safe`, `page`, `pool`, `bytes`, `cstr`, `endian`, `c`)
- **Containers:** `std.collections` (`array_list`, `hash_map`, `array_hash_map`, `bit_set`, `byte_queue`, `deque`, `ring_buffer`, `priority_queue` incl. `Heap`, `hash_set`, `sorted_set`, `linked_list`, `bloom_filter`, `bstree`, `fsm`, `quadtree`, `pool`, `iter`, `slice`, `cmp`, `option`)
- **Text & Formatting:** `std.text` (`str`, `string`, `fmt`, `template`, `render`, `strconv`, `unicode`, `regexp`, `glob`, `mime`, `secret`)
- **I/O, Files & Logging:** `std.io`, `std.fs`, `std.log`, `std.console`, `std.readline`, `std.cli`
- **Concurrency & Time:** `std.sync`, `std.atomic`, `std.time`, `std.eventbus`
- **Networking & Encoding:** `std.net`, `std.encoding`, `std.compress`
- **Security, Math & Random:** `std.crypto`, `std.hash`, `std.rand`, `std.math`
- **OS, Tooling & Testing:** `std.os`, `std.process`, `std.platform`, `std.debug`, `std.meta`, `std.testing`

## Allocator model

There is no hidden global allocator. Code that allocates takes an explicit
`*const dyn std.mem.alloc.Allocator` (usually `std.mem.alloc.SmpAllocator`).
At runtime, `runtime.process` installs a default allocator into the ambient
`App`/`context`; library code should still accept an allocator parameter so
it stays testable.

## Example

`@import("std")` returns this root container, but declarations are reached
by importing the domain or leaf module directly. Exit code `0`.

```ara
const math = @import("std.math");

fn main() u8 {
if (math.max(i32, 1, 2) != 2) return 1;
return 0;
}
```

Qualified access through the root (`std.math.max`) is not accepted yet,
so every example imports the specific module directly
(`@import("std.mem")`, `@import("std.io")`, `@import("std.collections.array_list")`, ...).

---

## Submodules

- [`std.atomic`](/docs/api/generated/std/atomic)
- [`std.cli`](/docs/api/generated/std/cli)
- [`std.collections`](/docs/api/generated/std/collections)
- [`std.compress`](/docs/api/generated/std/compress)
- [`std.console`](/docs/api/generated/std/console)
- [`std.crypto`](/docs/api/generated/std/crypto)
- [`std.debug`](/docs/api/generated/std/debug)
- [`std.debug_dwarf`](/docs/api/generated/std/debug_dwarf)
- [`std.encoding`](/docs/api/generated/std/encoding)
- [`std.eventbus`](/docs/api/generated/std/eventbus)
- [`std.fs`](/docs/api/generated/std/fs)
- [`std.hash`](/docs/api/generated/std/hash)
- [`std.io`](/docs/api/generated/std/io)
- [`std.log`](/docs/api/generated/std/log)
- [`std.lua`](/docs/api/generated/std/lua)
- [`std.math`](/docs/api/generated/std/math)
- [`std.mem`](/docs/api/generated/std/mem)
- [`std.meta`](/docs/api/generated/std/meta)
- [`std.net`](/docs/api/generated/std/net)
- [`std.os`](/docs/api/generated/std/os)
- [`std.platform`](/docs/api/generated/std/platform)
- [`std.process`](/docs/api/generated/std/process)
- [`std.rand`](/docs/api/generated/std/rand)
- [`std.readline`](/docs/api/generated/std/readline)
- [`std.sync`](/docs/api/generated/std/sync)
- [`std.term`](/docs/api/generated/std/term)
- [`std.testing`](/docs/api/generated/std/testing)
- [`std.text`](/docs/api/generated/std/text)
- [`std.time`](/docs/api/generated/std/time)

