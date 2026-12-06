---
title: Calling C
description: Import a C header with @import and call its functions, pass pointers and strings across the boundary, check printf formats at compile time, and build your own C code into a package.
sidebar:
  label: Calling C
---

<ChapterHeader part="Part V · Systems" minutes={14} status="c.interop" needs="Memory" needsHref="/docs/guide/memory" />

C is the language that most operating systems and libraries are written in, so
sooner or later a program wants to call it. Ara lets you do that by reading C's
own **header files**. A header is a text file that lists the functions and types a
C library offers, without their code. The compiler reads the header and gives you
typed Ara declarations, so you never write a binding by hand.

<Objectives>
  <li>import a C header and call its functions</li>
  <li>pass pointers and strings to C, and know which conversions are automatic</li>
  <li>read a C `printf` format error at compile time</li>
  <li>build your own C code into a package, and clean up a C handle</li>
</Objectives>

This chapter is about **calling** C. The next two cover how C types are laid out
in memory ([Types, layout and ABI](/docs/guide/c-interop-layout)) and how C
calls back into Ara ([Exporting to C](/docs/guide/c-interop-exporting)).

<ComingFrom
  rust={`Rust needs an \`extern\` block and, usually, a generated \`-sys\` crate. Ara reads the header itself, so \`@import("stdlib.h")\` is the whole binding.`}
  zig={`Zig's \`@cImport\` plays the same role, and \`@import("….h")\` is its counterpart. Ara adds rules for \`const\`, pointer coercions and cleanup of C handles.`}
  c="You already know the header. The compiler reads the same header with the same target's C library, so a wrong argument type is a compile error rather than an undefined call."
/>

## Import a C header

A string literal that ends in `.h` tells the compiler to read a C header. Any
other literal names an Ara module. The name you bind is the namespace for
everything the header declares:

<Program
  file="main.ara"
  code={`const stdlib = @import("stdlib.h");
const math = @import("math.h");

fn main() u8 {
    const p = stdlib.malloc(16);
    if (p == null) return 1;
    stdlib.free(p);
    if (math.sqrt(4.0) != 2.0) return 2;
    return 42;
}`}
  exit={42}
  note="malloc and free come from stdlib.h, sqrt from math.h. Both are linked from the C library automatically."
/>

A C call looks like any other Ara call. `malloc` returns a pointer that may be
null, so the program compares it with `null` before it uses it. Passing `p` to
`free`, and comparing it with `null`, both rely on automatic pointer conversions.
[Pointers and conversions](#pointers-and-conversions) lists exactly which ones.

A header name may be simple (`stdlib.h`) or include-style (`sys/mman.h`). The
compiler rejects absolute paths, `..`, URLs, environment variables, and any name
that is not under a declared include root. System headers come from the C library
of the target you build for. Package headers come from the include roots the
package declares.

### C type names

A C struct or union is available under its tag, and an anonymous one under the
typedef that names it (`typedef struct { ... } Pair;` is `Pair`). A typedef of a
struct declared under a different tag is exported as well, as an alias of that
struct, so the typedef and the tag name one type. The same holds for a typedef of
a C pointer to `void` or to a struct, the usual shape of an opaque handle. This is
what makes the portable spelling work on every C library, whatever name the
library uses for the struct underneath:

<Program
  file="mutex.ara"
  code={`const pthread = @import("pthread.h");

fn main() u8 {
    var lock: pthread.pthread_mutex_t = undefined;
    if (pthread.pthread_mutex_init(&lock, null) != 0) return 1;
    _ = pthread.pthread_mutex_lock(&lock);
    _ = pthread.pthread_mutex_unlock(&lock);
    _ = pthread.pthread_mutex_destroy(&lock);
    return 42;
}`}
  exit={42}
  note="On Darwin pthread_mutex_t is a typedef of struct _opaque_pthread_mutex_t; on glibc it names an anonymous union. Both spell it pthread_mutex_t."
/>

Every typedef is a name you can use, not only the aggregate and handle ones: a
typedef of a primitive (`pid_t`, `size_t`), of an enum, or of a function pointer
(`sig_t`) names the same type its C declaration does. Names C reserves for the
implementation, a leading `__` or `_` followed by a capital letter, are imported
like any other name, because platforms publish real API under them: Darwin's
`_SC_PAGESIZE` and `_NSGetExecutablePath` are examples. An object-like macro is a
getter, so you call it:

<Program
  file="sysconf.ara"
  code={`const unistd = @import("unistd.h");

fn main() u8 {
    const pid: unistd.pid_t = unistd.getpid();
    const page = unistd.sysconf(unistd._SC_PAGESIZE());
    const cpus = unistd.sysconf(unistd._SC_NPROCESSORS_ONLN());
    if (pid <= 0 or page < 4096 or cpus < 1) return 1;
    return 42;
}`}
  exit={42}
  note="Darwin defines _SC_PAGESIZE only as a macro; glibc declares it as an enum constant and a macro. The same spelling works on both."
/>

When you cross-compile to a glibc target, the headers are read for the glibc
version the program links against, so declarations glibc added later, such as
`getrandom`, are present.

### Records, unions, and complex numbers

Every C record keeps C's layout: Clang computes each size and field offset, and
Ara uses them. A record C leaves unnamed still gets a name, built from where it
is used:

- the type of field `F` in record `P` is `P__F`;
- a C11 anonymous member of `P` (a nested `struct` or `union` with no field
  name) is field `__anon0`, `__anon1`, … of type `P__anon0`, …, and its own
  fields can be named directly, as in C: `s.l` and `s.__anon0.l` are the same
  field;
- the record behind a variable or typedef `N` is `N__record`.

A field of a C union is read and written in place, like C: every member starts
at the union's first byte. `_Complex T` is the record `_Complex_T`
(`_Complex_double`, `_Complex_float`) with fields `re` and `im`, which is the
layout C gives it, and it passes to and from C functions by value.
`@offsetOf(T, "field")` reports a field's byte offset, and accepts a dotted path
for nested fields:

<Program
  file="complex.ara"
  code={`const m = @import("complex.h");

fn main() u8 {
    const z: m._Complex_double = .{ .re = 3.0, .im = 4.0 };
    if (m.cabs(z) != 5.0) return 1;
    const root = m.csqrt(.{ .re = -4.0, .im = 0.0 });
    if (root.re != 0.0 or root.im != 2.0) return 2;
    if (@offsetOf(m._Complex_double, "im") != 8) return 3;
    return 42;
}`}
  exit={42}
/>

A C global variable is read and assigned like an Ara one (`unistd.optind = 1`),
unless C declares it `const`. An array declared without a size, such as
`extern char *tzname[];`, is the pointer C turns it into, so `time.tzname[0]`
reads the first name.

### Header discovery in function bodies

You can also import a header inside a function. It uses the same include roots as
a file-level import: the owning package's own sources and its declared roots, not
the directory you started the compiler from. Two packages can use the same local
name for different headers without clashing, and a dependency uses its own roots.
Within one package, target branches can bind one local name to different
headers, each branch getting its own:

```ara
comptime if (builtin.os == .macos) {
    const c_malloc = @import("malloc/malloc.h");
    return c_malloc.malloc_size(pointer);
}
comptime if (builtin.os == .linux) {
    const c_malloc = @import("malloc.h");
    return c_malloc.malloc_usable_size(pointer);
}
```

A branch the compiler does not take at compile time can name a missing or broken
target-only header without failing the build. If a branch that is taken reaches
a header that fails to translate, the compiler reports `A5007`. Fix the header
and the next build picks it up.

## Standard C modules

The toolchain ships the standard C headers and picks the right ones for the
target. You bind them with the same `@import`.

Some libraries ship inside the Ara source tree. zlib, a compression library, is
compiled from its own sources, so you do not need a system copy. Import it by its
header name:

<Program
  file="zlib.ara"
  code={`const zlib = @import("zlib.h");

fn main() u8 {
    var src: [11]u8 = [72, 101, 108, 108, 111, 44, 32, 122, 108, 105, 98];
    var compressed: [64]u8 = [0];
    var compressed_len: c_ulong = 64;
    if (zlib.compress(&compressed[0], &compressed_len, &src[0], 11) != 0) return 1;
    return 42;
}`}
  exit={42}
  note="Only the core deflate, inflate, compress, uncompress and crc32 API is compiled in. The gzFile file helpers are not."
/>

`compress` writes into `compressed` and updates `compressed_len` through a
pointer, which is the usual C way to return more than one result.

## Pointers and conversions

An imported C pointer has type `[*c]T`. It is a plain machine address. It may be
null, it may point to one item or to many, and nothing records how many. Reading
through it is unchecked, so you track the length yourself.

The compiler converts safe Ara values to C types for you at call and assignment
boundaries, and the conversions cost nothing at run time. Here are the six rules:

| # | Rule | Source → Target | Before → after |
| --- | --- | --- | --- |
| 1 | Layout-compatible primitives | `u32` ↔ `c_uint`, `usize` ↔ `c_ulong`, `u16` ↔ `c_ushort` | `math.sqrt(x as f64)` → `math.sqrt(x)` |
| 2 | Universal `void *` | `*T`, `[*]T`, `?*T` → `[*c]void` | `@ptrCast([*c]void, buf.ptr)` → `buf.ptr` |
| 3 | Pointer to C pointer | `*T`, `[*]T` → `[*c]T` | `@ptrCast([*c]c_ushort, &rows)` → `&rows` |
| 4 | `null` and optionals | `null`, `?*T` → `[*c]T` | `@ptrFromInt([*c]void, 0)` → `null` |
| 5 | Array and string literals | `[N]T`, `"lit"`, `"""lit"""`, `r"lit"`, a `const` naming a literal → `[*c]T` | `libc.puts(&msg[0])` → `libc.puts("Hi")`, `libc.puts(banner)` |
| 6 | Callbacks | `export(.c) fn` → `[*c]fn` | `&compareInts` (see [callbacks](/docs/guide/c-interop-exporting#passing-ara-functions-as-c-callbacks)) |

The following fragments show some of them. They need a surrounding program, so
they are not runnable alone:

```ara
// Rule 3: *u16 becomes [*c]c_ushort with no cast.
var rows: u16 = 0;
c_get_winsize(&rows);

// Rule 2: [*]u8 becomes [*c]void.
libc.free(buffer.ptr);

// Rule 5: a string literal is zero-terminated static data, so it is safe.
stdio.printf("Count: %d\n", 42);

// Rule 5 again: a `const` bound to a literal stands for that literal, here a
// multi-line one.
const usage = """usage: tool <file>
  -v  verbose""";
_ = stdio.puts(usage);
```

### Automatic C Type Coercions — No More `@ptrCast` Boilerplate

Code written before these rules used explicit `@ptrCast([*c]...)` and still
compiles. Remove the casts when you touch the code. `araba fmt` does not remove
them for you.

Conversions go one way automatically: from safe Ara to C. The reverse is explicit,
and the type you spell in the cast carries your claim:

| Conversion | Automatic? | Why |
| --- | --- | --- |
| `*T` → `[*c]T` | yes | A non-null safe pointer becomes a C pointer |
| `[*c]T` → `*T` | no: `@ptrCast(*T, p)` | C may have given you null or a wrong type |
| `"literal"` → `[*c]c_char` | yes | Literals are zero-terminated static data |
| `"""multi-line"""`, `r"raw"` → `[*c]c_char` | yes | Every literal form is zero-terminated static data |
| `const name = "literal"` (module, imported, or local) → `[*c]c_char` | yes | The name stands for its literal, so it is zero-terminated too |
| `var` string, `str` parameter, or `[]const u8` slice → `[*c]c_char` | no: use `.ptr` and mind the terminator | Its bytes are only known at run time, with a length and no terminator |
| `ptr.*` or `ptr[i]` on `[*c]T` | ordinary | Unchecked, like `[*]T` |

An ordinary C call needs no `trust`. A layout-compatible pointer cast does not
either. `trust` is for three things at this boundary: adopting a manufactured
address as a checked pointer (`A3036`, through a `trust fn` claim), suppressing
cleanup with `@forget`, and inline assembly. Wrapping a pointer builtin in a
`trust { ... }` block is rejected with `A3028`. See
[Pointers & memory](/docs/guide/memory/trust-and-raw) for
the full rules, and [`trust`](/docs/language-reference/keywords/trust) for the
keyword.

### Unsigned lengths at signed C integer boundaries

Many C functions take a length or an index as `int`, but Ara slices report their length as `usize`. `@truncate(c_int, length)` keeps only the low bits and does **not** check that the value fits, so a very large length can turn into zero, a negative number, or a smaller index. Check the value first, in the wrapper that talks to C:

```ara
pub const C_INT_MAX: usize = 2147483647;

pub fn toCInt(value: usize) SqlError!c_int {
    if (value > C_INT_MAX) return error.Range;
    return @truncate(c_int, value);
}
```

Use this for every index, text or blob length, or other `usize` you pass to a signed C integer. The caller then gets the wrapper's own error instead of a quietly changed argument. A fallible `where` constraint on the parameter adds a compile-time check: a value known to be too large reports `A4025`, while a runtime value still returns the error. The [SQLite package](/docs/api/packages/databases#sqlite) does this for all of its bindings and column accessors.

## `const` is enforced

A C pointer's `const` survives the import. A `const char *` arrives as
`[*c]const c_char`, and writing through it is a compile error. Going the other
way is free: a writable pointer or a read-only view is accepted where C wants
`const`, with no `@constCast` and no `trust`.

<Program
  file="const.ara"
  code={`const string = @import("string.h");

fn main() u8 {
    // strlen declares \`const char *\`. A read-only view satisfies it directly.
    const read_only: []const u8 = "ara";
    if (string.strlen(read_only.ptr) != 3) return 1;

    // strchr declares \`char *\`, so the result is writable storage.
    var buffer: [4]u8 = [104, 105, 0, 0];
    const found = string.strchr(@ptrCast([*c]u8, &buffer[0]), 0);
    found[0] = 0x21;
    return 42;
}`}
  exit={42}
/>

Writing through a `const` result is rejected. `gai_strerror` returns
`const char *`:

<CompilerSays
  code={`const netdb = @import("netdb.h");

fn main() u8 {
    const message = netdb.gai_strerror(2);
    message[0] = 0x41;
    return 0;
}`}
  mark={5}
  error="A3008"
  message="cannot assign to a read-only value"
  help="declare the binding with `var` if mutation is intended"
  at="main.ara:5:5"
/>

C writes qualifiers in declaration order, so position matters. `const char **`
means "pointer to pointer to const char", and it projects to
`[*c][*c]const c_char`. A pointer's own trailing `const`, as in `char *const *`,
has no representation in the type, so the compiler drops it.

## A slice is not a C string

A C function that takes a path reads bytes until it finds a `0`, called the
**terminator**. An Ara slice carries a length instead, so `slice.ptr` is not a C
string unless a zero happens to follow. A `[:0]const u8` guarantees a terminator
after its last byte, but a sub-slice of it does not, and a plain `[]const u8`
says nothing at all.

A string literal is the exception: it is stored with a terminator, so C accepts
it directly, and so does a `const` that names one. A long script or query can
be a multi-line constant and still go straight to C:

```ara
const sqlite = @import("sqlite3.h");

const schema = """create table kv (
    key text primary key,
    value text
)""";

// sqlite.sqlite3_exec(db, schema, null, null, null)
```

For every other string, at each Ara-to-C string boundary, copy the bytes into a
buffer and write the terminator yourself:

<Program
  file="cstr.ara"
  code={`const string = @import("string.h");

fn main() u8 {
    var buf: [8]u8 = undefined;
    const name = "ara";
    var i: usize = 0;
    while (i < name.len) : (i += 1) {
        buf[i] = name.asBytes()[i];
    }
    buf[name.len] = 0;
    return @truncate(u8, string.strlen(@ptrCast([*c]const u8, &buf[0])));
}`}
  exit={3}
  note="strlen counts up to the terminator we wrote, so it returns 3."
/>

Check for two problems while you copy. An **interior zero byte** stops C early, so
it opens a shorter name than the caller gave. A **length at or over the buffer
size** makes C read a truncated name, which can also be a real file. Report both
as errors rather than opening something else. The standard library's `std.fs`
does exactly this: it returns `error.InvalidPath` for an interior zero and
`error.NameTooLong` for a path that does not fit.

For less trivial cases, `std.mem.cstr` has helpers such as `stringPtr`, `bufPtr`,
`cStrLen`, `fromNullTerminated` and `buildCStringArray`.

## Compile-time `printf` format checking

C's `printf` takes a format string such as `"%d"` and trusts you to pass matching
arguments. When the callee is a known `printf`-family function, Ara checks a
literal format string against the argument types at compile time:

<Program
  file="printf.ara"
  code={`const stdio = @import("stdio.h");

fn main() u8 {
    stdio.printf("Count: %d, Rate: %.2f\\n", 42, 3.14);
    return 42;
}`}
  output="Count: 42, Rate: 3.14"
  exit={42}
/>

Pass the wrong kind of value and the build fails. Here an `int` goes to a `%s`:

<CompilerSays
  code={`const stdio = @import("stdio.h");

fn main() u8 {
    const n: c_int = 12345;
    stdio.printf("User: %s\\n", n);
    return 0;
}`}
  mark={5}
  error="A3050"
  message="format specifier '%s' expects a string or pointer"
  help="ensure argument type matches the C format specifier"
  at="main.ara:5:32"
/>

A format held in a variable, such as `const fmt: []const u8`, is not checked.

## Macros and `errno`

A C **macro** is a name the C preprocessor replaces with other text, so it has no
function to link against. The compiler asks Clang what each macro is, by
expanding it in small probe declarations against the same headers, and
translates it from Clang's answer:

- an integer constant expression, whatever its spelling (a cast such as
  `CLOCKS_PER_SEC`, `((clock_t)1000000)`, or an expression over other macros
  such as `ACCESSPERMS`), becomes a constant of the type Clang gives it;
- any other value (a `double` such as `HUGE_VAL`, a pointer, a string, a call)
  becomes a generated getter that expands the macro in C;
- a name for a type (`#define MY_INT unsigned int`) becomes a type alias;
- a brace initializer such as `PTHREAD_MUTEX_INITIALIZER` becomes a getter that
  returns the struct its name spells (`pthread_mutex_t`), when Clang accepts it
  as that struct's initializer;
- a function-like macro that Clang accepts with integer (`long`) arguments,
  such as `WEXITSTATUS` or `htons`, becomes a function, and so does one that
  expands to a statement;
- a function-like macro that needs other argument types becomes a function
  with the types Clang's own diagnostics ask for: `FD_SET(fd, set)` takes a
  `c_int` and a `[*c]fd_set`, and `__sfeof(p)`, which reads `p->_flags`,
  takes a pointer to the record that has that field;
- a macro that pastes a literal suffix onto its argument (`INT64_C`,
  `UINT64_C`) converts its argument to the type of the result;
- a macro that names a member path of a record becomes a field of that record:
  macOS spells `#define sa_handler __sigaction_u.__sa_handler` and
  `#define st_mtime st_mtimespec.tv_sec`, glibc spells them through
  `__sigaction_handler` and `st_mtim`, and on both `act.sa_handler = handler`,
  `st.st_mtime`, `&st.st_mtime`, and `@offsetOf(stat.stat, "st_mtime")` mean
  what they mean in C.

Every macro, constant or not, is called like a function. A C name that is an
Ara keyword, such as the function `select`, keeps its C spelling and is written
as the quoted identifier `@"select"` (or bare after `.`, as in `sel.select`):

<Program
  file="fdset.ara"
  code={`const sel = @import("sys/select.h");
const unistd = @import("unistd.h");

fn main() u8 {
    var fds: [2]c_int = undefined;
    if (unistd.pipe(&fds[0]) != 0) return 1;
    var set: sel.fd_set = undefined;
    sel.FD_ZERO(&set);
    sel.FD_SET(fds[0], &set);
    var byte: [1]u8 = .{7};
    _ = unistd.write(fds[1], &byte[0], 1);
    var timeout: sel.timeval = .{ .tv_sec = 1, .tv_usec = 0 };
    if (sel.select(fds[0] + 1, &set, null, null, &timeout) != 1) return 2;
    if (sel.FD_ISSET(fds[0], &set) == 0) return 3;
    return 42;
}`}
  exit={42}
/>

The other kinds:

<Program
  file="macros.ara"
  code={`const time = @import("time.h");
const stat = @import("sys/stat.h");
const math = @import("math.h");
const pthread = @import("pthread.h");
const wait = @import("sys/wait.h");

fn main() u8 {
    if (time.CLOCKS_PER_SEC() != 1000000) return 1;
    if (stat.ACCESSPERMS() != 511) return 2;
    if (math.HUGE_VAL() < 1.0e308) return 3;
    var mutex: pthread.pthread_mutex_t = pthread.PTHREAD_MUTEX_INITIALIZER();
    if (pthread.pthread_mutex_lock(&mutex) != 0) return 4;
    _ = pthread.pthread_mutex_unlock(&mutex);
    if (wait.WEXITSTATUS(42 << 8) != 42) return 5;
    return 42;
}`}
  exit={42}
/>

`errno`, the thread-local error number that C library calls set on failure, is
handled the same way, with no C file:

<Program
  file="errno.ara"
  code={`const errno = @import("errno.h");

fn main() u8 {
    errno.set_errno(0);
    _ = errno.errno();
    return 42;
}`}
  exit={42}
/>

The direction is that every C declaration, of any age or size, is usable from
Ara, and the translation is automatic: nothing is written by hand. Some macros
are not values or types at all (an empty marker, an `__attribute__`, a
`_Pragma`), some take a type name as an argument (`offsetof`), and a few
shapes are not translated yet: macros that paste tokens into new names
and the few C types with no
Ara equivalent yet (`_BitInt(N)`, `_Atomic(T)`). The
compiler records each with its spelling and the reason, and never drops a name
silently. Using one is a hard error, `A5030`, that names the
declaration and says why it could not be translated, so a gap shows up at its
first use rather than as a missing name:

```text
error[A5030]: C declaration 'cz' (imported as 'c') was not translated: return type '_BitInt(48)' is not supported
```

`araba translate-c` lists the same entries as `// unsupported:` lines. `c.check()` and `c.nonnull()` lift a failure reported through
`errno` or a null return into an Ara error.

Use `@import("header.h")` for ordinary interop. If you need a reviewable Ara file
for the same binding, run `araba translate-c [--target=triple] <header.h>`. The
printed file is a snapshot, so edits you make to it no longer follow the header.

## Your own C code

A header that needs preprocessor defines, a C source file, include directories or
extra libraries is declared as a typed **C module** in `build.ara`, then imported
by its header name. A plain system header needs none of that.

### C module example

A small C library is a header, a source file, and a `build.ara` that connects
them. Ara imports the header and calls the functions:

<FileTree tree={`addon/
  araba.aon
  build.ara     # declares the addon C module
  main.ara
  addon.h
  addon.c`} />

The C side is ordinary C. The header declares a struct and two functions, and the
source file defines them:

```c
/* addon.h */
#ifndef DEMO_ADDON_H
#define DEMO_ADDON_H

typedef struct {
    int left;
    int right;
} Pair;

int addon_sum(Pair value);
Pair addon_pair(int left, int right);

#endif
```

```c
/* addon.c */
#include "addon.h"

int addon_sum(Pair value) {
    return value.left + value.right;
}

Pair addon_pair(int left, int right) {
    return (Pair){ left, right };
}
```

```ara
// build.ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("main.ara") });
    const addon = try b.addCModule(.{
        .name = "addon",
        .headers = [b.path("addon.h")],
        .sources = [b.path("addon.c")],
    });
    try b.addCModuleImport(.{ .module = root, .c_module = addon });
    try b.exportModule("$root", root);
}
```

```ara
// main.ara
const addon = @import("addon.h");

fn main() u8 {
    const pair = addon.addon_pair(20, 22);
    return @truncate(u8, addon.addon_sum(pair));
}
```

Run it with `araba build`. The program exits with `42`. `build.ara` binds the build
API as `build_api` because the configure function is itself named `build`.
`araba.aon`, the package manifest, carries no native source tables; the C module
lives in `build.ara`.

:::note[Not run on every host]
The configure step compiles the standard build module, which does not compile on
every macOS host yet. The package above is shown as a listing for that reason.
:::

A directory also works as a `headers`, `sources` or `objects` input. It expands to
every matching file (`.h`, `.c`, `.o`) in a stable order, and the file list is part
of the cache key, so adding a file rebuilds the module.

### Linking an existing library

To link a static archive (`.a`), an object file (`.o`) or a system library (`-l`),
declare it on the C module. Every path is a typed `Path`; there is no plain string
form at this boundary:

```ara
const pq = try b.addCModule(.{
    .name = "pq",
    .headers = [b.path("libpq-fe.h")],
    .include_dirs = [b.systemPath("/usr/local/include")],
    .library_dirs = [b.systemPath("/usr/local/lib")],
    .libraries = ["pq"],
});
try b.addCModuleImport(.{ .module = root, .c_module = pq });
```

Ara then imports it with `const pq = @import("libpq-fe.h");`.

`examples/lua_embed` does this with LuaJIT: one C module lists `lua.h`,
`lauxlib.h`, and `lualib.h`, and the program runs a Lua script, registers an
Ara function that Lua calls (`lua_register`), and reads a Lua global back. The
Lua API's macros (`luaL_dostring`, `lua_getglobal`, `lua_tostring`, `lua_pop`)
translate like its functions. That example shows a system library through C.
For Lua itself you need none of it: Lua 5.4 ships with Ara, and
`@import("game.lua")` imports a Lua file directly ([Embedded Lua](/docs/guide/lua)).

### Inline C

A short `static inline` helper can live in a `c { ... }` block. The block is parsed
as C and compiled with your program, and its names are reached through the `c`
namespace:

<Program
  file="inline_c.ara"
  code={`c {
    static inline int compute_sum(int a, int b) {
        return a + b;
    }
}

pub fn main() u8 {
    const value: i32 = c.compute_sum(20, 22);
    if (value == 42) {
        return 0;
    }
    return 1;
}`}
  exit={0}
/>

Use a header and a `build.ara` module for anything that needs its own translation
unit or reusable linkage.

## Cleaning up a C handle

A C resource with a destructor, such as a `FILE *` that needs `fclose`, can clean
itself up. Mark a struct with `@(resource, c_handle(destructor))`, naming the C
function that releases the handle. The compiler generates the cleanup and calls
the destructor once when the value goes out of scope, so you do not write a
`drop fn`:

<Program
  file="handle.ara"
  code={`const stdio = @import("stdio.h");

@(resource, c_handle(stdio.fclose))
pub const File = struct {
    handle: [*c]void,
};

pub fn main() u8 {
    const raw = stdio.tmpfile();
    if (raw == null) {
        return 1;
    }
    const file: File = .{ .handle = raw };
    _ = stdio.fputs("closed automatically\\n", file.handle);
    return 0; // generated drop glue calls stdio.fclose(file.handle)
}`}
  exit={0}
  note="fputs writes to a temporary file, so nothing appears on the terminal. The file is closed when main returns."
/>

`c_handle` is only a C destructor adapter. For Ara-owned resources, write a
`drop fn` as in [Moves, drops, parameters](/docs/guide/memory/moves-and-drops).

<QuickCheck
  question="A C function declares `const char *`. You hold a `[]const u8` view and pass `view.ptr`. Do you need a cast?"
  options={[
    "*No for constness. A read-only pointer satisfies a `const T *` parameter. The zero terminator is a separate concern.",
    "Yes, you need `@constCast` first",
    "Yes, you need a `trust` block around the call",
  ]}
  explain={`No cast is needed for constness. The separate question is the terminator: a slice has a length, not a zero, so C reads past the slice unless the bytes end in zero.`}
  hint="The rule is about constness, not ownership. What still needs care is the zero terminator."
/>

<Recap>
- `@import("name.h")` reads a C header. Defines, sources and libraries come from a C module in `build.ara`.
- Safe Ara pointers convert to C pointers automatically. The reverse is an explicit `@ptrCast`.
- String literals of every form, and `const` names bound to them, pass to C as zero-terminated strings. A `var`, parameter, or slice does not.
- A C `const` is enforced, and a read-only view can be passed where C expects `const`.
- A C string needs a zero terminator. Copy the bytes and write it yourself.
- `@(resource, c_handle(fn))` closes a C handle when the value goes out of scope.
</Recap>

<NextUp prev="Concurrency" prevHref="/docs/guide/concurrency" next="C types, layout and ABI" nextHref="/docs/guide/c-interop-layout" />
