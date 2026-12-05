---
title: C++ interop
description: Reach a C++ library through a generated or hand-written extern "C" shim, or import a header that is already within the C-compatible subset. Classes, exceptions, templates and ABI policy.
sidebar:
  label: C++ interop
  icon: braces
  order: 16
---

<ChapterHeader part="Part V · Systems" minutes={9} status="c.interop-cxx" needs="Exporting to C" needsHref="/docs/guide/c-interop-exporting" />

Ara cannot read C++ directly, but it can use a C++ library. This page shows two
ways: let a tool generate a small C layer around the library, or import a header
that is already written in the plain, C-compatible style.

<Objectives>
  <li>choose between a generated shim and a direct header import</li>
  <li>use a C++ class from Ara without any exception crossing the boundary</li>
  <li>read the `A4015` diagnostic for a header the compiler cannot import</li>
</Objectives>

## Why C++ needs a shim

Three C++ ideas make direct calls hard, and each is worth knowing by name:

- **Name mangling.** C++ allows two functions with the same name and different
  parameters (overloads), so the compiler encodes the parameter types into the
  symbol name. `scale(int)` might become `_Z5scalei`. The encoding differs between
  compilers, so Ara cannot guess it.
- **Template instantiation.** A template such as `Box<T>` is a recipe, not code.
  The C++ compiler produces real code for each concrete use, such as `Box<int>`,
  and that code only exists if some translation unit asks for it. Ara has to ask
  for each one by name.
- **ABI.** As in [Types, layout and ABI](/docs/guide/c-interop-layout), the ABI is
  the binary agreement about layout and calls. C's is simple and stable. C++ has
  several (the Itanium ABI on Linux and macOS, another on Windows) and also
  involves exceptions and virtual tables.

So Ara has **no C++ frontend**. Instead, the C++ side is wrapped in an
`extern "C"` shim, a thin layer that has plain C names and types, and Ara calls
the shim like any C library. This works on the host only. The shim uses the
Itanium ABI on POSIX systems; the Windows ABI is not validated.

1. **A generated shim.** `bindgen-cxx` reads a C++ header with libclang and writes
   a C++ file that exposes a plain C interface, plus an Ara binding over it. Use it
   for anything richer than plain C.
2. **A restricted direct import.** If a header is already C-compatible, `@import("geo.hpp")`
   works with no shim, and the compiler checks that the header stays in that subset.

A normal `.h` import is unchanged.

## Generated shims: `bindgen-cxx`

```sh
python3 tools/bindgen_cxx/bindgen_cxx.py \
    --header engine.hpp --package engine --out-dir build/generated
```

This emits three files:

| file | contents |
| --- | --- |
| `engine_shim.h` | the plain C ABI a `.h` import binds |
| `engine_shim.cpp` | a C++ translation unit that implements it and catches every exception |
| `engine.ara` | the Ara binding over the shim |

Add `engine_shim.cpp` to a C module's `sources` (alongside the library's
own `.cpp` files), list `engine_shim.h` in `headers`, and import `engine.ara` as
a module. The generated shape is:

```ara
pub const Engine = struct {
    handle: [*c]void,

    pub fn create() Error!Engine { ... }

    pub fn run(self: *Engine, input: []const u8) Error!i32 { ... }

    drop fn(self: *Engine) void { c.Engine_free(self.handle); }
};
```

So the caller writes ordinary Ara:

```ara
const engine = @import("engine");

fn main() u8 {
    var e = engine.Engine.create() catch return 1;
    const n = e.run("hello") catch return 2;
    drop e; // runs the C++ destructor exactly once
    return 0;
}
```

Each thunk wraps the C++ call in `try { ... } catch (...) { return <sentinel>; }`
and the binding turns the sentinel into `error.CxxException`. **No C++ exception
crosses the boundary.** Overloaded functions are disambiguated by parameter type
(`widget_scale(int)` becomes `widget_scale_i32`), and enum values cross the ABI
as `int`.

The checked-in files reproduce deterministically from the header; every knob
that changes the surface is an explicit, cacheable input: `--std`, `--include`,
`--define`, `--cxx-flag`, and `--instantiate 'Name<Args>'` (which emits an
explicit `template class Name<Args>;`). `--check` fails if the checked-in files
have drifted. `tools/bindgen_cxx/README.md` lists every flag and residual.

## Restricted `@import("*.hpp")`

When the header is already C-compatible, import it directly — no shim:

```cpp
// geo.hpp
enum GeoStatus { GeoOk = 0, GeoBad = 1 };
struct GeoPoint { int x; int y; };
extern "C" int geo_add(int a, int b);
extern "C" GeoStatus geo_status(void);
extern "C" const GeoPoint* geo_origin(void);
```

```ara
const geo = @import("geo.hpp");

fn main() u8 {
    if (geo.geo_add(2, 3) != 5) return 1;
    if (geo.geo_status() != .GeoBad) return 2;
    const origin = geo.geo_origin();
    if (origin.*.x != 1) return 3;
    return 0;
}
```

The accepted subset is: `extern "C"` functions and variables; `struct`/`union`
and `enum` that are POD/standard-layout, non-template, and non-`class`; plain
typedefs (including typedef'd anonymous aggregates); and named POD types
declared in sibling headers next to the imported entry. Declarations are read
from the header, so the synthesized C surface is exactly what the header
declared — never a guessed ABI.

Everything else is rejected at the import site:

```
error[A4015]: restricted import of C++ header 'engine.hpp' rejected at line 9:
  'Engine': a C++ `class` has no C ABI; use a `struct` with public data members
  or generate bindings with `bindgen-cxx`
 --> main.ara:3:16
  |
3 | const engine = @import("engine.hpp");
  |                ^^^^^^^^^^^^^^^^^^^^^ Unsupported C++ construct in a restricted header import
  |
  = help: wrap the declaration in `extern "C"`, or generate bindings with
    `bindgen-cxx` over the C++ header
```

Function-local `.hpp` imports are not part of the first slice: a restricted C++
header is supported at container scope.

## Policy

- **ABI.** Itanium C++ ABI on POSIX behind the generated `extern "C"` shim. MSVC
  on Windows is not validated yet.
- **Standard library.** The shim compiles against the toolchain's default C++
  standard library (libc++ on macOS, libstdc++ on Linux); pin it in `build.ara`
  when it matters.
- **Exceptions.** The shim catches everything (`catch (...)`) and converts it to
  a status code; the binding surfaces `error.CxxException`. `noexcept` is
  recommended for hot paths, and no exception may cross the boundary.
- **RTTI/vtables.** Not modeled. Virtual dispatch stays inside C++.
- **References.** `T&` is a borrow, `T&&` a move, and `T` a value in the
  generated binding; the covered first slice passes scalars, `const char*`,
  `const std::string&`, class pointers, and enums.
- **Naming.** A class becomes an opaque handle type; methods are functions;
  overloads are disambiguated by parameter type; namespaces are flattened with
  `_`-joined prefixes.

## Worked examples

- `tests/bootstrap/cxx_interop/` — a compiled C++ library with a **hand-written**
  shim and an Ara caller.
- `tests/bootstrap/cxx_bindgen/` — the same shape with **generated**
  `widget_shim.h/.cpp`/`widget.ara`, including a live-object counter that proves
  every `drop fn` ran the destructor.
- `tests/bootstrap/cxx_restricted/` — a direct restricted `@import("geo.hpp")`.
- `tests/bootstrap/cxx_reject/` — a `class Engine` header rejected with A4015.

## Residuals

Not covered by the curated slice: class templates bound generically (explicit
`--instantiate` names and their methods are thunked), STL containers beyond
`const std::string&` / `std::string_view`, default arguments, `operator`
overloads, variadic forwarding, and function-local `.hpp` imports. Anything
outside the subset is reported and skipped by the generator or rejected by the
restricted import — never guessed.

<QuickCheck
  question="A C++ header declares `class Engine`. What does a direct `@import(&quot;engine.hpp&quot;)` do?"
  options={[
    "*It is rejected with A4015, and the message points to bindgen-cxx",
    "It imports the class as an Ara struct",
    "It compiles the class with a hidden C++ frontend",
  ]}
  explain={`A C++ class has no C ABI, so only a generated shim can reach it.`}
/>

<Recap>
- Ara has no C++ frontend. C++ is reached through an `extern "C"` shim.
- `bindgen-cxx` generates the shim and the Ara binding. Classes become handles, and a destructor becomes a `drop fn`.
- Every exception is caught in the shim and surfaces as `error.CxxException`.
- A C-compatible header can be imported directly. Anything else is rejected with `A4015`.
</Recap>

<NextUp prev="Exporting to C" prevHref="/docs/guide/c-interop-exporting" next="Targets & cross-compiling" nextHref="/docs/guide/targets" />
