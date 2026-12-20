---
title: Exporting to C
description: Make Ara functions callable from C with export(.c), take variable arguments, pass Ara functions to C as callbacks, and generate a C header.
sidebar:
  label: Exporting to C
---

<ChapterHeader part="Part V · Systems" minutes={8} status="c.interop" needs="Types, layout and ABI" needsHref="/docs/guide/c-interop-layout" />

Calling C is half of the boundary. The other half is letting C call you: an
existing C program or library should be able to use a function you wrote in Ara.
The word for this is **exporting**. An exported function gets a name C can link
against and the C calling convention.

<Objectives>
  <li>export an Ara function and call it from C</li>
  <li>write a variadic export</li>
  <li>pass an Ara function to C as a callback</li>
  <li>generate a C header for your exports</li>
</Objectives>

## Export a function

Mark a function with `export(.c)`. The `name` argument sets the **symbol**, the
name the linker uses and C sees:

```ara
export(.c, name = "araba_add")
fn add(left: c_int, right: c_int) c_int {
    return left + right;
}
```

The compiler rejects a direct Ara call to an exported function (`A3009`), so the
caller is C. The next program declares the symbol in an inline `c` block, calls
it from C, and returns the result:

<Program
  file="roundtrip.ara"
  code={`c {
    int araba_add(int left, int right);
    static inline int run_from_c(void) {
        return araba_add(20, 22);
    }
}

export(.c, name = "araba_add")
fn add(left: c_int, right: c_int) c_int {
    return left + right;
}

fn main() u8 {
    return @truncate(u8, c.run_from_c());
}`}
  exit={42}
  note="The C helper calls the exported Ara function through its plain C declaration."
/>

An exported signature may use only C-safe types: C primitives such as `c_int`
and `c_char`, raw pointers, and `extern struct` values. Do not export error
unions, Ara slices, resources, `dyn` interfaces or generic functions, because C
has no way to represent them.

## Variadic exports

A function that takes a variable number of arguments, like `printf`, is
**variadic**. An exported one reads its extra arguments with `c.va_list`,
`@vaStart`, `@vaArg` and `@vaEnd`:

<Program
  file="sum.ara"
  code={`export(.c, name = "araba_sum")
fn sum(count: c_int, ...) c_int {
    var args: c.va_list = undefined;
    @vaStart(args, count);
    var total: c_int = 0;
    var i: c_int = 0;
    while (i < count) {
        total = total + @vaArg(args, c_int);
        i = i + 1;
    }
    @vaEnd(args);
    return total;
}

fn main() u8 {
    return 0;
}`}
  exit={0}
  note="main only makes the file build on its own. C is the caller of araba_sum."
/>

## Passing Ara functions as C callbacks

A **callback** is a function you give to other code so that it can call you back.
C's `qsort` sorts any array and asks you for a comparison function. You can pass
the address of an `export(.c)` function, or pass an ordinary non-generic,
non-`context`, C-ABI-compatible Ara function (`&compareInts`) directly where a
`callconv(.c)` callback is expected — the compiler synthesizes an internal C-ABI
callback thunk automatically while keeping `compareInts` callable from Ara:

<Program
  file="sort.ara"
  code={`const libc = @import("stdlib.h");

export(.c, name = "compareInts")
fn compareInts(a: [*c]const void, b: [*c]const void) c_int {
    const pa: [*c]const c_int = @ptrCast([*c]const c_int, a);
    const pb: [*c]const c_int = @ptrCast([*c]const c_int, b);
    return trust { pa[0] - pb[0] };
}

fn sortInts(data: [*c]void, count: usize, size: usize, cmp: [*c]export(.c) fn([*c]const void, [*c]const void) c_int) void {
    libc.qsort(data, count, size, cmp);
}

fn main() u8 {
    var values: [4]c_int = [3, 1, 4, 1];
    const view = values[..];
    sortInts(@ptrCast([*c]void, &view[0]), 4, 4, &compareInts);
    return @truncate(u8, values[0]);
}`}
  exit={1}
  note="After sorting, the first value is 1, so main returns 1."
/>

The comparator takes `const void *` because that is what `qsort` declares. A
generic wrapper that forwards a caller's callback must spell the parameter as a C
callable pointer, `[*c]export(.c) fn(...)`, as `sortInts` does.

Without `export(.c)`, a `fn(...)` type is an ordinary Ara function pointer, and it
does not satisfy a C parameter. Only functions that capture nothing can cross the
boundary, so a closure cannot be a C callback yet. See
[Closures & callables](/docs/guide/closures-and-callables).

## Generate a C header

C code needs a declaration to call your exports. `araba emit-h` writes one:

```sh
araba emit-h --output=emit.h emit.ara
```

For the `araba_add` export above, it writes `ARABA_EXPORT int araba_add(int left, int right);`
inside an `extern "C"` guard, with the standard includes. One gap remains: a
function-pointer field in an exported struct can come out as a plain pointer, so a
C program that receives a struct of callbacks may need a hand-written declaration
for that field. See [Developer tools](/docs/guide/developer-tools).

## C++

Ara has no C++ frontend. You reach C++ through a C shim, either generated or
already present. See [C++ interop](/docs/guide/cpp-interop).

<Recap>
- `export(.c, name = "...")` gives a function the C ABI and a C-visible symbol.
- Exported signatures use only C-safe types.
- `export(.c)` function addresses are valid C callbacks. Closures are not.
- `araba emit-h` writes the C header for your exports.
</Recap>

<NextUp prev="Types, layout and ABI" prevHref="/docs/guide/c-interop-layout" next="C++ interop" nextHref="/docs/guide/cpp-interop" />
