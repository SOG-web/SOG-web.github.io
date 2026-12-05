---
title: C types, layout and ABI
description: How C scalars and structs are laid out in memory, how aggregates are passed by value under a target's calling convention, and how headers resolve when you cross compile.
sidebar:
  label: Types, layout and ABI
---

<ChapterHeader part="Part V · Systems" minutes={10} status="c.interop" needs="Calling C" needsHref="/docs/guide/c-interop" />

Calling a C function works only if both sides agree on how every value looks in
memory and how it travels to the function. That agreement is the **ABI**
(application binary interface). It fixes the size and alignment of each type, the
order of struct fields, and which registers or stack slots carry arguments. This
page explains the parts of the ABI you meet when you cross the C boundary.

<Objectives>
  <li>explain what an ABI, a calling convention and `extern struct` mean</li>
  <li>check a struct's size and alignment against what C expects</li>
  <li>pass a C struct by value, and know when to pass a pointer instead</li>
  <li>build against another target's C headers from your own machine</li>
</Objectives>

## Why layout matters

A C `struct { char tag; int value; }` is not five bytes. The compiler inserts
**padding** so that `value` starts on a multiple of 4. The rules for padding and
for the size of `int` come from the target platform, and C code compiled for that
target depends on them. An ordinary Ara `struct` is free to reorder or repack its
fields, so it cannot be handed to C. An `extern struct` uses C's layout rules
exactly:

<Program
  file="layout.ara"
  code={`const Pair = extern struct {
    left: c_int,
    right: c_int,
};

const Mixed = extern struct {
    tag: u8,
    value: c_int,
};

fn main() u8 {
    if (@sizeOf(Pair) != 8) return 1;
    if (@sizeOf(Mixed) != 8) return 2;
    if (@alignOf(Mixed) != 4) return 3;
    return 42;
}`}
  exit={42}
  note="Mixed holds 1 + 4 bytes of data, but three bytes of padding follow tag, so it is 8 bytes."
/>

Use [`extern struct`](/docs/language-reference/keywords/extern) for any type that
crosses the boundary, and `@sizeOf` and `@alignOf` to check it against the C
side. Types imported from a header are already laid out the C way.

## Target-dependent scalar types

`c_int`, `c_long` and friends are the C compiler's own types, and some of their
sizes change with the target. The compiler follows the target you selected and
its C library, not your machine:

- `int_fast16_t` and `int_fast32_t` (and the unsigned forms) are 64-bit on glibc
  on 64-bit Linux, 32-bit on i686 and on Windows x64, and the exact-width
  `int16_t` and `int32_t` on macOS.
- `intmax_t` and `uintmax_t` are `long` when `long` is 64-bit, and `long long`
  otherwise.
- `long double` has its own type, `c_long_double`. Its precision comes from the
  target: 80-bit x87 stored in 16 bytes on x86, 128-bit on AArch64 and PowerPC,
  and 64-bit under MSVC. `@sizeOf` and `@alignOf` match Clang for every
  supported target.

## Structs passed by value

A **calling convention** is the target's rule for where each argument and result
goes: which registers, which stack slots. C passes a struct by value by copying
it, and the convention decides how the copy travels. Ara follows the convention
of the selected target and matches what Clang does:

<Program
  file="byval.ara"
  code={`c {
    typedef struct { int left; int right; } Pair;
    static inline Pair make_pair(int l, int r) { Pair p = { l, r }; return p; }
    static inline int sum_pair(Pair p) { return p.left + p.right; }
}

fn main() u8 {
    const p = c.make_pair(20, 22);
    return @truncate(u8, c.sum_pair(p));
}`}
  exit={42}
  note="Pair is returned and passed by value. On x86-64 System V it travels as one 64-bit integer."
/>

On x86-64 System V (Linux and macOS on Intel), a record small enough for
registers is passed in them. A `struct { int x; int y; }` moves as one `i64`, a
`struct { float a; float b; }` as two floats in one vector register, and a
`struct { double d; long l; }` as the pair `(double, i64)`. Larger records go in
memory: the caller makes a copy on the stack (`byval`) or gives the callee a
hidden result pointer (`sret`). On Windows x64, a 1, 2, 4 or 8-byte record
crosses as one integer.

The same rules apply when Ara exports an `extern struct` with `export(.c)`, and
when a call goes through a C function pointer.

Some records cannot be passed in registers: AArch64 register records, bit-fields,
packed storage, and anything with an x87 `long double` member. The compiler
rejects them with `A5008` instead of generating wrong code. Pass those by
pointer.

## Pointers from C

A `[*c]T` you receive from C may be null and may point to one item or many. Read
through it freely. To work with it as a checked pointer, spell the target type in
a cast:

```ara
const maybe = addon.addon_maybe_pair(1);
if (maybe == null) return 1;

// The spelled target type is the claim. No trust block is involved.
const pairs: [*]addon.Pair = @ptrCast([*]addon.Pair, maybe);
const first = pairs[0];
```

Casting into a checked single-item pointer (`*T`) is also ordinary when the
layout matches. An address you build with `@ptrFromInt` cannot stand in for a
checked pointer (`A3036`) until a `trust fn` vouches for it. See
[Pointers & memory](/docs/guide/memory/trust-and-raw).

## Cross-target system headers

A direct `@import` of a system header uses the **selected target's** C library,
not the host's. For a cross build, the compiler reads the target's own headers
from the same Zig toolchain that does the cross link, so no include flag is
needed. This program maps a page of memory with `mmap`, and it builds for 64-bit
ARM Linux from any host:

```sh
araba --target=aarch64-linux-gnu mmap.ara mmap
```

```ara
const mman = @import("sys/mman.h");

fn main() u8 {
    const size: usize = 4096;
    const address = mman.mmap(null, size, mman.PROT_READ(), mman.MAP_PRIVATE() | mman.MAP_ANON(), -1, 0);
    if (address == null) return 1;
    const bytes: []u8 = @ptrSlice(@ptrCast([*]u8, address), size);
    bytes[0] = 0x4f;
    _ = mman.munmap(address, size);
    return 42;
}
```

The program compiles on this host. Run the result on an AArch64 Linux machine or
under QEMU user mode, because a Linux binary does not run on macOS. A header the
target's C library does not ship still fails, and `A5007` lists the roots the
compiler searched. See [Targets & cross-compiling](/docs/guide/targets) for target
triples.

<QuickCheck
  question="Why can you not pass an ordinary Ara `struct` to a C function by value?"
  options={[
    "*Its field order and padding are not fixed to C's layout rules",
    "Ara structs are always larger than 16 bytes",
    "C cannot receive structs at all",
  ]}
  explain={`Only an extern struct promises C's layout. Types imported from a header already have it.`}
/>

<Recap>
- The ABI fixes sizes, alignment, field order and how arguments travel.
- Use `extern struct` for anything C sees, and check it with `@sizeOf` and `@alignOf`.
- Small structs by value follow the target's calling convention. Records the compiler cannot place are rejected with `A5008`.
- System headers come from the selected target's C library, so cross builds just work.
</Recap>

<NextUp prev="Calling C" prevHref="/docs/guide/c-interop" next="Exporting to C" nextHref="/docs/guide/c-interop-exporting" />
