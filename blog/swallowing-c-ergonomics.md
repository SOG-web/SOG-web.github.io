---
title: "Ara Swallows C — and the Native Surface Beneath It"
description: "How Ara treats C as a compiler-supported input — .h-dispatched @import containers configured in build.ara, zero-cost coercions with a one-way boundary, honest layout and ABI at the edge — and how Ara's own primitives retire C shims for Unicode width, TOML, crypto, and atomics, up through the targets it promoted from unsupported, the C it keeps on purpose, generated C ABI shims for C++, and Lua 5.4 built in as the embedded scripting language."
date: 2026-09-18
type: blog
authors: ["The Ara Team"]
---

Languages that won systems programming — C++, Zig, Objective-C — did so by **assimilating C**, not isolating it. Ara has treated C as an ABI substrate with Clang as the layout oracle since the earliest design. This dispatch describes the committed C model, where native configuration lives, the ergonomics that remove binding ceremony, the places where the boundary quietly disagreed with the target and how they were made honest, how Ara's own primitives retire vendored C shims under a differential vector harness, and the native surface beneath it all: text and bytes, wide atomics and data layout, two targets promoted from unsupported once something could actually execute their binaries, the C that stays on purpose with a machine-checked ledger, C++ reached through generated shims without ever growing a C++ frontend, and Lua, a C library Ara now ships as a language you can import.

## 1. One import grammar, two deterministic branches

Ara files use a single literal import expression. A `.h` suffix dispatches to the C frontend; everything else resolves Ara/package modules.

```ara
const std = @import("std");
const math = @import("math.h");
const sqlite = @import("sqlite3.h");
```

There is deliberately **no second import grammar**. Header lookup is limited to selected toolchain roots and package/build-declared include roots; absolute paths, `..`, URIs, environment expansion, and ambiguity are rejected. Defines, paired sources, libraries, and flags are associated with the header key in the typed graph, and every transitive/target/frontend/link input participates in cache identity.

| Source owns                         | Package/build configuration owns                          |
| ----------------------------------- | --------------------------------------------------------- |
| `const math = @import("math.h");`   | Declared include roots and source paths                   |
| Header key, local alias, member use | Defines and preprocessing/compile flags                   |
| Typed calls into the container      | Libraries, objects, frameworks, and deterministic linkage |

### Hello, C

```ara
const math = @import("math.h");
const stdio = @import("stdio.h");

fn calculate_hypotenuse(a: f64, b: f64) f64 {
    return math.sqrt(a * a + b * b);
}

fn main() u8 {
    const dist = calculate_hypotenuse(3.0, 4.0);
    stdio.printf("distance: %.2f\n", dist); // "literal" → [*c]const c_char
    return 0;
}
```

No handwritten bindings, no manifest per file, no `&msg[0]`.

### Lvalue macros become accessors

`errno` is not a symbol. On glibc it is `#define errno (*__errno_location())`;
Darwin and mingw use the same lvalue shape with a different accessor. A binding
generator that projects only functions, constants, and records cannot express it,
so `packages/posix` carried a six-line C file whose only job was to let Ara read
and write that macro.

That file is gone, because the same declaration model extended rather than a second
translator being added. An object-like *expression* macro already projects as a
zero-argument getter; when the macro body is an assignable unary `*` — the `errno`
pattern — a matching setter is synthesized too, so `packages/posix` writes
`errno.errno()` and `errno.set_errno(v)` against `@import("errno.h")`. The
generated C expands the macro by spelling, which means the preprocessor still owns
the real expansion and Ara never pretends to know the accessor's identity.

Two properties come with that projection rather than being promised separately.
Macro names and declaration lists are sorted, so the same inputs and target give
byte-identical shim output and identical `araba translate-c` text on every run; and
`araba translate-c --target=<triple>` selects the same ABI a live `@import` would
under that target, with the printed bindings and the imported `CModule` derived
from one analysis so they cannot disagree. Prefer live `@import` for ordinary
interop; reach for `translate-c` when you want a reviewable, versioned snapshot of
exactly that surface.

Statement-shaped function-like macros (glibc's `__FD_ZERO` and friends) still
surface as a structured unsupported diagnostic — the synthesized surface is integer
function-like macros plus errno-style lvalues, and typed parameter projection for
the `FD_SET` class can grow along the same path.

## 2. The manifest stops describing C

For a while, `araba.aon` had two jobs. It described what a package *is* — name, version, dependencies, features, published files — and it also described how that package talks to C: a `c_modules` table listing headers, include roots, defines, sources, objects, and libraries.

Those are different kinds of things. Identity is static data resolved before any package code runs. Native configuration is part of the build: it depends on the selected target, the profile, the toolchain, and the package's own logic. Keeping both in a literal-data manifest meant the manifest had to grow a small build language, and the build graph had to reach back into the manifest to discover native inputs.

`c_modules` is gone. `araba.aon` is identity only, and native/C configuration lives in `build.ara`. Even the editor followed through: the language server's `araba.aon` completion and hover once listed `c_modules` and its members, so a user following the editor wrote a field the loader rejects; those entries are retired, and the editor now exposes only the fields the manifest actually accepts.

### Where a C module goes

A package that needs C declares it as typed graph nodes and binds it to the modules that may import it:

```ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;
const Define = build_api.Define;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{ .name = "$root", .root = b.path("src/main.ara") });
    const addon = try b.addCModule(.{
        .name = "addon",
        .headers = ["addon.h"],
        .sources = ["addon.c"],
        .defines = [Define { .name = "FEATURE", .value = "1" }],
    });
    try b.addCModuleImport(.{ .module = root, .c_module = addon });
    try b.exportModule("$root", root);
}
```

Source keeps using ordinary literal imports. `const config = @import("config.h");` dispatches to the C frontend through the header key `.name = "config.h"` bound above; `const addon = @import("addon");` resolves by the C module's own name. The binding chooses the namespace; the graph owns the compilation and link inputs.

The standard library followed the same path. `std/araba.aon` shrank to identity plus dependencies and declared inputs, and `std/build.ara` now declares all fifteen of its C modules — zlib, mbedTLS, libuv, PCRE2, zstd, brotli, lzma, and the runtime shims — as typed nodes.

### One representation, two consumers

The loader and the configured graph share one type. A configured `build.ara` turns its `CModule` nodes into package-keyed bindings: name-keyed bindings answer extensionless imports, header-keyed bindings answer `.h` imports. The driver resolves each binding against the package that declared it and hands the loader the registry. Resolution no longer reads a manifest for native data, and the loader never executes a build program to resolve an import.

That has a consequence for direct-file mode. `araba <file.ara> <out>` has no package build step, but a root `build.ara` may still declare native inputs. The driver configures the root package and its non-injected dependencies, then compiles the requested source. Repeated invocations reuse a content-addressed configure cache keyed by the build program, the resolved context, the selected features and options, and the exports it received.

There is one genuine cycle in this design, and it is worth naming: `std/build.ara` is itself an Ara program. Compiling it loads `std.meta.build`, which loads `std.mem.alloc`, which loads `std.mem.smp`, which imports `@import("araba_runtime")` — whose configuration is declared by the very program being compiled. The escape is compiler-owned: a generated, compiler-injected bootstrap section supplies the toolchain packages' native configuration only while their own build programs are being configured, and only when no configured `build.ara` binding exists for the package. It is name-keyed, so a header list naming a system header such as `stdlib.h` is never mistaken for a header key. It is not a user-facing file format, and there is no second place to declare native code.

What the single home for native configuration unlocks:

- One place to look for how a package talks to C, and it is the same place that describes its artifacts.
- Native configuration participates in target/profile selection and graph diagnostics instead of being flat manifest data.
- Cache identity is built from the configured graph — headers, includes, defines, sources, objects, libraries, and the build program itself.
- The manifest grammar stays small enough to parse without evaluation.

### Linux kernel ABI is a package, not a `std` dump

A platform package is the natural unit for this. Portable `std` names capabilities; raw kernel ABI does not belong in it. `packages/linux` sits beside `posix`, `macos`, and `win32` and owns the Linux-specific surface: `syscall0`..`syscall6` for the x86_64 Linux ABI (arguments in `rdi`/`rsi`/`rdx`/`r8`/`r9`, result in `rax`), typed wrappers over the uapi headers for epoll, eventfd, timerfd, signalfd, inotify, `io_uring`, `statx`, `prctl`, pidfd, and futex, plus `errnoFromRaw` over the shared `posix.mapErrno`. Public signatures expose no `[*c]`; the pointer crossings sit inside `trust { ... }`.

The split is explicit: **Linux-specific surface is raw syscall against uapi headers**, while calls that overlap POSIX (`mmap`, `open`/`openat`, sockets) stay on `posix` and go through libc. Portable `std` never imports `sys/epoll.h` or `linux/*.h`.

Each header under `packages/linux/c/stubs/` `include_next`s the real uapi on `__linux__` and ships a minimal typed fallback elsewhere, so a non-Linux host can still type-check the package. Pinning those fallbacks against the kernel is what caught a genuine drift: the stub had `IORING_OP_STATX` as `22`, because it skipped `FILES_UPDATE`, while real Linux uapi numbers it `21`. A header dump nobody compiles would have carried that forever. Every `SYS_*` number here is x86_64; aarch64 differs in registers, instruction, and numbers, and that is a separate piece of work rather than a silent reuse.

## 3. Six zero-cost coercions, and a one-way boundary

The strict type check used to demand syntactic identity: `u32` did not equal `c_uint`, and `*T` did not equal `[*c]T`, even when both were the same address. The result was `@ptrCast` noise that obscured the places where a real contract was being asserted. Six coercions fix that, all at zero runtime cost:

```
┌────────────────────────────────────────────────────────────────────────┐
│                          ZERO-COST C COERCIONS                          │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Layout-compatible primitives:  u32 ↔ c_uint, usize ↔ c_ulong         │
│ 2. Universal C void pointer:      *T, [*]T, ?*T ──► [*c]void            │
│ 3. Pointer decay:                 *T, [*]T ──────► [*c]T                │
│ 4. Null literal & optionals:      null, ?*T ─────► [*c]T                │
│ 5. Array & string decay:          [N]T, "literal" ─► [*c]T              │
│ 6. C callbacks:                   export(.c) fn ──► [*c]fn              │
└────────────────────────────────────────────────────────────────────────┘
```

A few in code:

```ara
c_get_winsize(&rows);                            // *u16 → [*c]c_ushort
zlib.compress(&dst[0], &len, &src[0], src.len);  // *u8 → [*c]u8; *c_ulong → implicit
libc.free(buf.ptr);                              // [*]u8 → [*c]void
return null;                                     // null → [*c]void
libc.puts("Hi");                                 // "literal" → [*c]const c_char
export(.c) fn cmp(a: [*c]const void, b: [*c]const void) c_int { return 0; }
libc.qsort(base, n, sz, &cmp);                   // &cmp → [*c]fn
```

The boundary is **unidirectional**:

| Conversion                  | Implicit?         | Reason                          |
| --------------------------- | ----------------- | ------------------------------- |
| `*T` → `[*c]T`              | ✅                | safe → permissive               |
| `[*c]T` → `*T`              | ❌ raw type/`trust` | C pointer may be null/dangling |
| `"lit"` → `[*c]c_char`      | ✅                | `.rodata`, `\0` guaranteed      |
| `[]const u8` → `[*c]c_char` | ❌ `.ptr`/`cstr`  | fat pointer, no `\0` guarantee  |
| `*T` → `[*c]void`           | ✅                | upcast                          |
| `[*c]void` → `*T`           | ❌ raw type/`trust` | unchecked downcast            |

Every place a C pointer is interpreted as a checked Ara pointer is still visible and greppable: the escape lives in the **raw type**, and `trust` is reserved for `forget` and unproved-result claims.

### The qualifier the import used to throw away

There was a seventh thing missing, and it was not a coercion at all — it was a piece of the C declaration that simply did not survive the import. `const T *` came in as a mutable `[*c]T`, so a write through a pointer C had declared read-only was accepted from fully checked Ara code:

```ara
libc.strcpy(buffer, "clobber me");   // buffer is a `const char *` in the header
```

Nothing about the call was unusual. The type simply claimed the memory was the caller's to change, and the type checker believed it, because the qualifier was gone before it got there. The frontend now peels every pointer level and projects the base type's `const` onto the **innermost** pointer, in C's declaration order — `const char **` is pointer-to-pointer-to-const-char, and a pointer's own trailing `const` is dropped because `[*c]T` already implies exactly one pointee level. So `const char *` imports as `[*c]const c_char` and the write is rejected at the assignment with a span on the offending store.

The innermost level is the one that decides it. An earlier attempt put the qualifier on the outer level: that rejects `table[0] = p` while still accepting `table[0][0] = 'x'`, which is a write to memory C declares const, wearing a fix's clothing. The unit test pins the distinction for exactly that reason.

This is not only a diagnostic change. The write is refused for the whole path — the place is derived non-mutable, the assignment never reaches codegen — and the ABI is untouched, since the qualifier lives in the type, not the lowering. A C function that genuinely hands back writable storage still does: `char *cq_pick(char *, int)` keeps its mutable result, which is the `strchr` shape, and both directions are covered by fixtures rather than by assertion.

Two consequences worth stating, because they are the honest cost of taking C's word for it:

- **Widening still costs a cast, exactly as it does in C.** Converting `char **` to `const char **` is a constraint violation in C, and it is one here. That is why three call sites in the standard library needed updating when this landed, and why the rule is stated rather than smoothed over.
- **Read-only helpers in `std` had the same defect pointing the other way.** `cstr.fromNullTerminated` took a *mutable* `c_char` pointer for a function that only ever reads, which made a genuinely read-only C string — a `const char *` out-parameter, a string literal, a `const` struct member — impossible to pass without a cast. It is `[*c]const c_char` now, and the slice it returns is built const rather than laundering the address through a mutable pointer on the way out.

A mutable pointee still coerces to a const one implicitly, because that direction is safe. What does not coerce is the direction C itself does not allow.

## 4. Where the boundary quietly disagreed with the target

A typed mirror of a C record should have the same size, alignment, and field offsets as the C record. For most records it did. This section is about the places where it did not — all of them found, and all of them made honest.

### Packed means packed

```ara
const P = packed struct {
    a: u32,
    b: u64,
};

fn main() u8 {
    // C `__attribute__((packed))` for `{ uint32_t; uint64_t; }` is 12/1.
    if (@sizeOf(P) != 12) return 1;
    if (@alignOf(P) != 1) return 2;
    return 42;
}
```

The parser accepted `packed`, but the layout pass ignored it: `@sizeOf(P)` was 16 and `@alignOf(P)` was 8, exactly the default struct layout. A real package had worked around this by holding `struct epoll_event` as a `[12]u8` image with hand-written little-endian accessors guarding the stride.

`packed struct` now implements the C `__attribute__((packed))` / `#pragma pack(1)` rule: every field begins at the running byte sum of the fields before it, there is no interior or tail padding, and the record's alignment is 1. The math lives in one place, and reflection (`@sizeOf`, `@alignOf`, field offsets) and codegen derive from it together — the emitted LLVM body is a packed `<{ ... }>` record, and even a packed constant is spelled `<{ ... }>`. The Linux package now exposes `EpollEvent` as a real `packed struct`, and the paired C/Ara layout oracle compares a packed record's size and alignment against Clang on every advertised target. Sub-byte integer types are still not available, so `packed` does not yet perform *bit-level* packing of sub-byte fields; bit-fields in imported C records are carried by Clang's own layout and are unchanged.

### Octal is not decimal

The C frontend's macro evaluator fed a leading-zero literal to a generic integer parser that treats `02000000` as decimal. A `#define` body of `02000000` translated to `2000000`, not `524288` (`0x80000`). The literal lexer now selects the radix explicitly — `0x` hex, `0b` binary, `0o` octal, C leading-zero octal, otherwise decimal — and rejects a non-octal digit (`09`) instead of silently falling back:

```console
$ araba translate-c flags.h
pub const TFD_CLOEXEC: c_int = 524288;
```

### Scalar types belong to the target, not the host

Three typedefs were spelled from a fixed host-shaped table. `int_fast16_t`/`int_fast32_t` were `isize` — that lines up on glibc LP64 and i686 by accident, but on LLP64 Windows x64 `int_fast16_t` is 32 bits while `isize` is 64, so a translated signature was silently wrong. `intmax_t`/`uintmax_t` were hardcoded to 64 bits. `long double` had no mapping at all, so any header that used it failed.

The fast/`intmax` typedefs are now derived from the selected target and its C library: 64-bit `long` on glibc LP64, 32-bit `int` on i686 and LLP64 mingw, and the exact-width `int16_t`/`int32_t` on Darwin. `long double` has a `c_long_double` primitive whose precision and storage come from target info — 80-bit x87 in 16 bytes on x86, 128-bit on AArch64/PowerPC, 64-bit under MSVC — with the LLVM type selected as `x86_fp80`, `fp128`, or `double`. `@sizeOf(c_long_double)` and `@alignOf(c_long_double)` agree with Clang on every advertised target.

### An array argument was a copy, not an address

A `[N]T` value passed to a `[*]T` parameter was accepted by the type checker but lowered as the whole array value, so the callee dereferenced a by-value stack copy:

```llvm
; callee is (ptr), caller passed an array
%t0 = load [4 x i8], ptr %local0
%t1 = call i8 @first([4 x i8] %t0)
```

The program compiled and then crashed. `[N]T -> []T` slice decay had always worked; the many-pointer target was simply missing the same rewrite. Lowering now takes the element address for every `[N]T -> [*]T` binding — a named place, a struct field, a compile-time literal (which gets read-only storage), and a non-constant temporary (which gets a hidden stack slot) — so the C callee reads and writes the caller's real bytes, proven by fixtures that forward each of those shapes across a real C function.

### The register boundary: now partly crossed

The harder case is an imported C aggregate the psABI passes **in registers**. The reason it was broken is not the representation: it is that Clang performs the psABI coercion in its own frontend (an 8-byte `{int, int}` becomes an `i64` parameter, `{double, long}` becomes `(double, i64)`, AAPCS64 yields `[2 x i64]`), while LLVM's backend does not apply that classification to a raw aggregate IR type. Passing `%struct` directly assigns each field to its own register, so the C callee reads the wrong one — `{int, int}` went out as `x` in `%edi`/`y` in `%esi` while the C callee expected both packed in `%rdi`.

The coercion now covers the x86_64 System V **single- and multi-eightbyte** cases, reproducing Clang exactly: an 8-byte `{int, int}` travels as `i64`, a small union as `i32`, `{char, char, char}` as `i24`, `{float, float}` as `<2 x float>`, and a two-eightbyte `{double, long}` as the parameter pair `(double, i64)` with the literal `{ double, i64 }` return. The same coercion applies when Ara **exports** an `extern struct` through `export(.c)`, and to calls through a C function pointer; on Win64 a 1/2/4/8-byte aggregate crosses as one integer. The ABI oracle passes struct, union, `i24`, `<2 x float>`, and multi-eightbyte arguments and returns against a real C callee, and a round-trip fixture sends an exported aggregate through a C caller.

What remains fails loudly with `error[A5008]` rather than miscompiling: AAPCS64 register records, records with bit-fields or packed storage, and an x87 `long double` member. A boundary that refuses is honest; a boundary that silently miscompiles is not.

## 5. Resources and sums complete the C story

C has no destructors and no sum types; Ara does.

`@(resource)` marks a move-only type; `linear struct` makes it **linear**, so it must be consumed on every path (`A3047`/`A3048` otherwise). That is how a fallible `close()` becomes mandatory instead of optional:

```ara
pub const Socket = linear struct {
    const Self = @This();

    fd: i32,
    pub fn close(self: move Self) !void {
        if (std.os.close(self.fd) != 0) return error.IoError;
    }
};
```

Payload-bearing sums use tagged unions and exhaustive `switch`:

```ara
pub const NetworkStatus = union(enum) {
    connected: u32,
    disconnected: void,
    reconnecting: u8,
};

fn report(status: NetworkStatus) void {
    switch (status) {
        .connected => |ip| std.io.print("{}\n", .{ip}),
        .disconnected => std.io.print("Offline\n", .{}),
        .reconnecting(n) if n > 3 => std.io.print("Giving up\n", .{n}),
        .reconnecting => |n| std.io.print("Retry {}\n", .{n}),
    }
}
```

## 6. Strings, bytes, and C: where the lines are

Text and bytes are the source of endless subtle bugs: an index computed in bytes used as a character position, a length in code points passed to an API expecting bytes, or a C string assumed to be UTF-8. Ara makes the distinctions explicit in the type system while keeping the common case frictionless.

Five concepts, not four:

- **`str`** — a borrowed, UTF-8 validated view (pointer and length), the everyday text type.
- **`String`** — an owned, growable UTF-8 buffer.
- **`[]u8`** — raw bytes: buffers, files, protocol payloads, where "text" is an assumption, not a type.
- **`char`** — one Unicode scalar. `'λ'` is a `char`, not a silent `u8`.
- **`CStr`/`CString`** — nul-terminated C strings, borrowed and owned, which are neither length-delimited nor guaranteed UTF-8. Interior nul is rejected at construction.

Making these distinct means a function that needs text takes `str`, and a function that needs bytes takes `[]u8`, and the compiler refuses to silently cross the line.

The reason string handling is annoying in explicit languages is prefixes: every call site restating what the type already says. Ara resolves the literal against its expected type, so the common case reads naturally while the type is still exact. No `b"..."` or `c"..."` prefix is required when the type is already written:

```ara
const text: str = "hello";
const bytes: []const u8 = "hello";
const mode: CStr = "rb";

fn greet(name: str) void { ... }
fn hash(data: []const u8) u64 { ... }
fn open(path: CStr) !File { ... }

greet("hello");            // str
_ = hash("hello");          // bytes, no redundant prefix
_ = open("data.txt");       // nul-terminated C string
```

The literal is never silently reinterpreted; it is *resolved* against the expected type, with a diagnostic when the expectation is ambiguous. And resolution never invents an allocator because an annotation looked convenient — `const s: String = "hello"` is an error whose repair names `try String.from(allocator, "hello")`. Contextual typing is a spelling convenience, not an allocation policy.

Indexes are a separate line again. `text[3]` on a `str` is rejected: byte offset, code point position, and grapheme position are three different questions, and the language does not pick one for you. Ask for the one you mean.

Ownership is the same as everywhere else. `String` is a resource: affine, deterministically dropped, with slices into it tracked by the same provenance rules as any other view. A `str` borrowed from a `String` cannot outlive it, and freeing or reallocating the owner while a view is live is rejected — no separate string-lifetime mechanism, because none is needed. Growing and cloning a `String` take an allocator and can fail, and moving owned text across tasks follows the same `Send`/`Sync` rules as any other resource. The owned algorithms are ordinary library code in `std.text.string`.

A C string is not a `str` with a different name. Converting between them is explicit because it loses or needs information: a `str` may contain interior nul bytes, and a `CStr` may contain arbitrary bytes. The compiler rejects implicit conversions in both directions, so "this looks like text" never quietly becomes "this is text." Making the four types distinct buys correctness (byte offsets, character positions, and nul-terminated lengths stop being interchangeable by accident), interoperability (the C boundary is honest about what it can and cannot promise), and performance (a borrowed `str` is two words and requires no allocation or copy).

## 7. Retiring C under differential proof

Importing C is half the story. The other half is *not needing* C: several `std` capabilities were thin Ara faces over vendored C libraries, and each one has been retired by proving a pure-Ara replacement byte-for-byte.

Deleting a C library is easy. Deleting it *safely* means being able to say, with evidence, that the replacement produces identical results on every input the old one handled. `std.text.unicode.codepointWidth` used to call vendored utf8proc through a C shim. It now reads a generated table, and utf8proc is gone.

### The surface was smaller than the tree

utf8proc is 18.8k lines of C. The Ara-facing surface was one call: `utf8proc_charwidth(codepoint)`. The shim also exposed a "first grapheme length", but it returned the first *codepoint's* byte length — not a UAX #29 grapheme break — and nothing called it. Grapheme iteration was already pure Ara. So the port was not an algorithm rewrite; it was carrying the UAX #11 width data.

The width table is run-length encoded into **938 constant-width ranges** over the full `0..0x10FFFF` scalar space. `codepointWidth` binary-searches them and returns `0`, `1`, or `2`; scalars outside the range report `1`, matching utf8proc's fallback. That is small enough to read and review, and it removed the last C dependency from `std.text`.

### Parity, not a sample

A handful of hand-picked strings proves nothing. A width table can be wrong on the code point nobody thought to test. So the port was gated on the full range:

```
$ python3 tools/vector_harness.py diff \
    --vectors tests/vectors/unicode_width.vec \
    --oracle /tmp/unicode_width_oracle \
    --candidate /tmp/unicode_width_producer
PASS differential unicode.width: 1114112 inputs, candidate == oracle
(sha256 21b2bfecc992ddb944fb6dce74b79d78dbed4e2e86aa91fb81ef190dc9dbbda5)
```

The oracle is the compiled `utf8proc_charwidth()`; the candidate is an Ara program using the new table. The harness feeds both the same `1,114,112` scalars, compares every result, and reports the first mismatch with its record index and the SHA-256 of both streams. Zero mismatches is the only passing number. The generator self-checks the same way before writing the table. Only then did the C sources, headers, module, and vendored tree get deleted.

### One harness for every port

The differential is useful only while both implementations exist. The durable artifact is the committed vector set. `tests/vectors/unicode_width.vec` stores the full range compactly as 938 `R` records (start, end, expected width), plus a `B` record kind for exact byte documents, so a decoder or parser can commit its real corpus too. The harness owns the format and the producer protocol — read hex requests on stdin, write `hex` or `ERR:<code>` lines — and offers `check`, `diff`, `record`, and `expand`. After deletion, the vector suite compiles each domain's Ara producer and checks it against the committed vector, so a regression in the port fails with the first mismatching input and no manual step is involved.

### Second subject: TOML, where the hard part was a float

The Unicode port was a data-table swap. The next retirement replaced an *algorithm*: `std.encoding.toml` was a thin Ara face over vendored tomlc17 behind a C shim, and it is now an ordinary Ara parser. The vector format needed one addition along the way — an explicit `-` for the empty input/output, because an empty hex field is indistinguishable from an absent one and the empty document is a real case.

The parser reproduces the retired *flattened* surface, not the whole datum tree: nested table paths joined with `.`, decoded strings, decimal integers, `true`/`false`, and `%.17g` floats. tomlc17 rejects, inside that flatten, exactly the values a flat string table cannot hold — arrays, arrays-of-tables, and date/time values — so those stay `error.Invalid` rather than silently changing shape. Header, dotted-key, and inline-table redefinition rules were ported from tomlc17's own algorithm so that *error* behaviour agrees too, not just successful parses.

The subtle part is a float. tomlc17 does `strtod()` and then `snprintf("%.17g")`, and neither stock `std` helper is exact enough to reproduce that: the existing decimal parser accumulates rounding error on long mantissas, and the existing `%g` formatter has no exponent form at all. So the TOML float core does both directions with `std.math.big`, rounding decimal text to binary64 the way a correct libc does — including `strtod`'s `ERANGE` refusal of subnormals and overflow — and rendering `%.17g` with `%g`'s fixed/scientific switch and trailing-zero stripping. It had to compare the value against exact powers of ten to pick the decimal exponent; counting digits is ambiguous for values just below `10^n`, which is exactly where `1e-170` sits.

```
$ python3 tools/vector_harness.py check \
    --vectors tests/vectors/toml.vec \
    --producer /tmp/toml_producer
PASS toml: 8051 vectors match ... (tomlc17 R260414)
```

`tests/vectors/toml.vec` holds 8,051 documents: the TOML v1.0 specification's example, a curated surface-and-malformed corpus, and 7,900 seeded-random documents. The float core was checked separately against libc on 20,029 decimal literals and 20,016 random doubles, zero mismatches in both. Only then were the C sources, headers, module, and vendored tree deleted.

The two algorithms that were *already* pure — XXH32/XXH64 and xoshiro256** — now have durable domains too, locked against the seed-0 values captured from the vendored C they replaced, with committed vectors covering the seeded and boundary ranges around them. The pattern generalizes: add the vectors, run the differential against the C oracle, delete the C.

What stays honest: the grapheme-cluster story is unchanged (`nextGrapheme` remains the documented UAX #29 subset); the TOML reader is pinned to the exposed flat table, matching the retired reader's rejections; and the width table records its Unicode version and generator command, so a future bump means re-proving parity rather than trusting an edit.

### Third subject: curve25519, where the bug was a mask width

The Unicode and TOML retirements removed the last *portable* C from `std.text` and `std.encoding`. `std.crypto` was the harder case: digests, Poly1305, HKDF, AES, AES-GCM and ChaCha20-Poly1305 had already come off the hosted shim, and what remained was the awkward middle — Ed25519 and X25519 behind Monocypher, `CryptoRandom` behind an mbedTLS CTR-DRBG, and `secureZero` behind `crypto_wipe`.

The Ara curve is a 5×51-bit field implementation with a Montgomery ladder for X25519 and extended Edwards group ops for Ed25519, plus Barrett reduction modulo the group order. Signing looked correct early on and was not. The Barrett step conditionally subtracts `L` using a mask; Monocypher's mask is 32 bits wide and the first Ara port used a full-width `u64` ones-mask. For some SHA-512 hashes that produced a perfectly valid `R = [r]B` and a wrong `S = (k·a + r) mod L` — and RFC 8032 TEST1 still passed, because that particular hash never hits the divergent branch. Widening the differential to nonempty messages before deleting anything is what surfaced it. `std.crypto` is now pure Ara apart from OS entropy and TLS, which is mbedTLS by intent; the byte-identical comparison runs against the retired 4.0.2 oracle on RFC 8032 TEST1, additional nonempty messages, and RFC 7748 §6.1. `secureZero` became sequential-consistency atomic byte stores plus a fence, so the erasure survives as a real store rather than an optimizable dead one, and the DRBG is HMAC-SHA256 per SP 800-90A with a seeded `initSeeded` entry point so known-answer tests can pin the stream without touching the kernel.

### A façade can go without the library going

Three retirements were not algorithm ports at all. `std.compress` bound zlib and zstd through their public headers, but brotli and xz still went through thin C façades that did nothing except call one entry point with a fixed quality knob; `std.text.regexp` reached PCRE2 through a 134-line shim that hid `pcre2_code *` and flattened match calls. Those shims are deleted. `@import("brotli")`, `@import("lzma")` and `@import("pcre2")` now name vendor trees listed once as typed C modules, and Ara calls the public API directly — including the width-suffixed symbols (`pcre2_compile_8`, `pcre2_match_8`), because the C frontend does not project `#define pcre2_compile pcre2_compile_8` aliases as callables and the 8-bit build exports only the suffixed names.

The public Ara surface did not move: `brotliCompress`/`brotliDecompress`/`brotliCompressBound`, the `lzma*` equivalents, and `compile`/`isMatch`/`find`/`findPrefix` with captures and named groups, with the same quality-6 and `LZMA_PRESET_DEFAULT` + CRC-64 defaults. Where an unclean C enumeration cannot be built from an Ara integer tag, one small bridge stays — brotli's `BROTLI_MODE_GENERIC` — or the constant is coerced through the projected callable (`LZMA_CHECK_CRC64()`), rather than reintroducing a whole façade.

Saying this plainly matters, because the temptation after a shim deletion is to imply the dependency is gone. It is not: brotli, liblzma, and PCRE2 are still vendored C, and a pure-Ara codec or regexp engine is long-horizon work gated on the same differential harness. The shim was never the hard part. Removing it makes the boundary honest *before* any engine port starts, so the next deletion is measured against a library, not against a layer of indirection that made the count look better.

## 8. Wide atomics, no runtime: the layout bug behind `cmpxchg16b`

An atomic read-modify-write on a `u128` cell is the kind of small program that should just work:

```ara
fn main() u8 {
    var cell: u128 = 0;
    const old = @atomicRmw(&cell, .add, 5, .seq_cst);
    if (old != 0) return 1;
    if (cell != 5) return 2;
    return 42;
}
```

It did not. The compiler emitted the object successfully, and then the link failed:

```
Undefined symbols for architecture x86_64:
  "___atomic_fetch_add_16", referenced from:
      _araba.$root.main in main.tmp.o
```

On x86_64, LLVM can only expand a 16-byte `atomicrmw` inline if the target has `cmpxchg16b` (`cx16`). Ara created its LLVM target machine on the `generic` CPU, whose baseline omits it — so LLVM took the portable path and called `__atomic_fetch_add_16`, a helper that lives in `libatomic` (Linux) or compiler-rt, neither of which is part of a default hosted link. The compiler cannot decide from the source whether a `u128` cell is lock-free; that is a property of the selected target.

The fix is to make the x86_64 target machine honest about the hardware. Every x86_64 CPU shipped since roughly 2006 implements `cmpxchg16b`, and the clang driver already assumes it on Darwin (its default `penryn`/`nehalem` CPU). Enabling `+cx16` makes LLVM expand the operation into a `cmpxchg16b` retry loop with no runtime dependency. aarch64 already does the equivalent with the `ldaxp`/`stlxp` exclusive pair, so nothing was needed there. After the change, the same program links, returns 42, and its object references **zero** `__atomic_*` symbols.

### The bug the fix uncovered

Enabling the inline expansion immediately turned a link error into a segmentation fault. A misaligned `cmpxchg16b` traps, and the cell was not aligned:

```
%local0 = alloca i128      ; parsed as align 8, not the ABI's 16
...
lock cmpxchg16b -0x18(%rbp)   ; -24 mod 16 != 0
```

The cause was not the atomic at all. The backend emits LLVM IR as text, and the libLLVM shim was parsing that text *before* copying the target machine's data layout onto the module. LLVM's textual parser assigns a concrete alignment to every `alloca` or global that omits one, using the layout in effect at parse time. Parsing first and setting the data layout afterwards does not revisit those decisions, so an `i128` local — ABI-aligned to 16 — was baked in at `align 8`. That was latent while the 16-byte RMW lowered to a libcall; the inline `cmpxchg16b` made it observable. The shim now prepends `target datalayout` and `target triple` to the IR text before parsing, so every alignment is computed against the real target layout. The same fix removes the whole class of parse-time alignment errors for over-aligned types, not just this one.

### The contract

`@atomicRmw` lowers directly to LLVM `atomicrmw` for integer and pointer cells and expands inline on the supported targets:

| Target   | Inline width     | Expansion                       |
| -------- | ---------------- | ------------------------------- |
| x86_64   | 16 bytes (`u128`) | `cmpxchg16b` retry loop         |
| aarch64  | 16 bytes (`u128`) | `ldaxp` / `stlxp` exclusive pair |
| ≤ 8-byte cells | pointer width | a single locked/exclusive instruction |

No `libatomic` or compiler-rt is required for these widths, hosted or freestanding. The behaviour is pinned by tests covering the 128-bit `add`/`sub`/`and`/`or`/`xor`/`xchg` paths plus a pointer-width control.

### The C11 atomic shim, deleted

Inline 128-bit RMW was the last piece of a larger removal. `std.sync.atomic` used to call four C functions in a file called `sync_atomics.c` — load, store, compare-exchange, and fence, each dispatched by width through `<stdatomic.h>`. That file is gone. The same Ara API now lowers to LLVM atomic instructions through builtins that run the whole pipeline, parser to machine code:

```ara
pub fn loadU64(ptr: *u64, order: MemoryOrder) u64 {
    switch (order) {
        .seq_cst => return @atomicLoad(ptr, .seq_cst),
        // …
    }
}

pub fn compareExchangeU64(
    ptr: *u64,
    expected: *u64,
    desired: u64,
    success: MemoryOrder,
    failure: MemoryOrder,
) bool {
    return @cmpxchgStrong(ptr, expected, desired, .seq_cst, .seq_cst);
}
```

`@cmpxchgStrong` keeps the C11 shape deliberately: `expected` is a mutable `*T` updated with the observed value on failure, and the result is `bool`, so a loop written against the C documentation reads the same in Ara. Fetch-add and friends were already on that path. Load, store, CAS and fence closing the gap means hosted and freestanding share one atomic substrate instead of one that quietly requires a C library on one side.

Deleting the atomic shim does **not** make hosted Ara C-free, and pretending otherwise would be exactly the kind of claim this post exists to avoid. Threads, process spawn, sockets, the evented runqueue, entropy, and Windows page primitives still sit behind the runtime. What changed is that each of those now has a named owner and a classification — builtin, libc header, platform package, or keep-C, with both the POSIX and the Windows owner written down. The ledger is [C-standard / libc boundary](/docs/design/c-standard-boundary); atomics join the "no shim" column alongside the `errno` accessors above.

## 9. Two targets left "unsupported", and what it took to promote them

Porting a Zig-style allocator tower left one honest gap. A `brk`-style allocator grows the program break on Linux with `brk(2)`, and on WebAssembly it grows linear memory with `@wasmMemoryGrow(0, pages)`. The Linux arm ported exactly; the wasm arm had nowhere to land, because Ara had no wasm target and no `memory.grow` builtin. Faking an allocation would have been worse than refusing, so the port refused — every `alloc` returned `error.OutOfMemory` — until the primitive itself landed.

`@wasmMemoryGrow(index, delta_pages)` is now a first-class builtin across the whole pipeline: parser, sema, typed HIR/MIR, and the LLVM backend, where it lowers to the `llvm.wasm.memory.grow` intrinsic. It returns `isize` — the previous page count, or the `-1` sentinel when the memory cannot grow. It is also **wasm-only**. On any other target, sema rejects it with a structured `error[A5005]` that names the selected triple. There is no "grow zero pages and continue" fallback and no silent `0`, because a builtin whose entire meaning is tied to linear memory has no sound non-wasm reading. The compile-level tests assert the emitted IR declares and calls the intrinsic for a `wasm32-wasi` target, and that a host target gets the A5005 diagnostic — neither needs a linked wasm artifact, which is the point.

The allocator's wasm branch now takes the `@wasmMemoryGrow` path under a `comptime (builtin.is_wasm and builtin.single_threaded)` predicate: on a non-wasm build the arm is pruned before sema, so the wasm-only builtin is never even analyzed; on a multi-threaded wasm build the predicate is false and the allocator keeps refusing, because the single-threaded ownership obligation on the program break is real. Wasm fixes the page size at 64 KiB, which is exactly the big-page quantum the allocator already uses.

It would have been easy to add a wasm row to the target matrix and call the work done. Ara did the opposite at the time: `--target=wasm32-wasi` failed up front with a structured A5005 that names the target, instead of compiling through to a link-time failure. The reason was that "the compiler implements a primitive" and "the toolchain can produce a runnable program" are different claims, and there was no wasm object/link path and no WASI runtime. A capability claim is a contract; it is better left false and explicit than advertising a target whose binaries nobody can run.

### wasm32-wasi: from refused to runnable

That is the part that has since changed, and the promotion had to earn it end to end rather than at the compile step alone.

- **Object emission** goes through LLVM's wasm backend with the `wasm32` data layout and triple.
- **Linking** uses `zig cc -target wasm32-wasi`, which pulls wasi-libc's crt1. The hosted trampoline emits `__main_argc_argv` (clang's WASI renaming of `main(int, char**)`); freestanding `export(.c, name = "main")` additionally gets a `__main_void` alias, otherwise crt1 fails on `undefined_weak:main`.
- **Runtime policy** means wasm builds default to single-threaded, so the `comptime` predicate above selects the `memory.grow` arm without requiring a flag on every invocation.
- **Word width** mattered too: the allocator's size-class tables had to cover a 32-bit `usize`, not just the 64-bit hosts they were written against.
- **The gate** compiles three fixtures — hosted hello, freestanding main, and an allocator that actually grows — and runs each under wasmtime, expecting exit 42.

`wasm32-wasi` is now preview / tier 2 with that named gate. What stays off is equally explicit: hosted `App` and libuv, C-module boundaries, full WASI I/O, threading and atomics, browser glue, and wasm64. This is the object/link/WASI-runtime slice the allocator needed, not a general WASI platform.

```ara
const brk = @import("std.mem.brk");

fn main() u8 {
    var owner = brk.BrkAllocator.init();
    const a = owner.allocator();
    const block = a.allocBytes(64) catch return 1;
    a.free(u8, block);
    return 42;
}
```

```sh
araba main.ara out.wasm --target=wasm32-wasi --profile=release-safe
wasmtime out.wasm   # exits 42
```

### aarch64-linux: compile-time proof is not execution

The same discipline held the aarch64 Linux row at unsupported for a different reason. The AAPCS64 record layout and `va_list` shape were implemented and checked against a compile-time ABI oracle long before anything could run there, so a C header or `export(.c)` boundary on `linux-aarch64` was rejected with A5005 rather than advertised. The missing half was an executor, and cross-compiling CI does not get one for free.

AArch64 binaries are produced by the same `zig cc` foreign-triple path as other cross targets, linked against an AArch64 glibc sysroot. Linux CI installs `qemu-user-static` plus `libc6-dev-arm64-cross`, and the runner invokes `qemu-aarch64-static -L /usr/aarch64-linux-gnu` so the guest dynamic linker and libc resolve. Under that, a hosted hello and the ABI oracle — aggregates, callbacks, variadics — are compiled for aarch64 and expected to exit 42, and the step is pulled into the end-to-end suite on Linux hosts.

Emulation caught something the compile-time oracle could not: on AAPCS64, memory-class C arguments have to be emitted as a plain `ptr`, not SysV's `ptr byval(T)`. LLVM's AArch64 backend does not place a `byval` pointer in `x0`, so the SysV spelling silently mis-passed records whose layout the model said was fine. Same source, same layout proof, different ABI rule about how the value *arrives*.

`linux-aarch64` is preview / tier 2 / emulated, with the C boundary and hosted runtime advertised and platform packages, TLS, networking, filesystem, process, and DAP still off. A native arm64 runner, syscall validation on real hardware, and the Windows half of the same promotion — where the hosted smoke test stays parked behind a MinGW `stdlib.h` pointer-macro projection — remain open.

```sh
araba main.ara out --target=aarch64-linux-gnu --profile=release-safe
qemu-aarch64-static -L /usr/aarch64-linux-gnu ./out   # exits 42
```

Both promotions follow one rule: a capability row changes only when there is a named gate that executes the binary, not when the compiler merely *could*. That is why the honest "no" stayed in place as long as it did, and why the "yes" now says preview and emulated rather than production.


## 10. C++: generated C ABI shims, not a C++ frontend

C++ is the elephant in the room, and the answer is deliberate. C++ has overload resolution, templates that must be instantiated, non-trivial copy/move constructors and destructors, exceptions, RTTI, vtables, and no single ABI (Itanium vs MSVC) with an unstable standard-library ABI. Parsing arbitrary C++ as first-class Ara declarations would mean building a C++ frontend and a C++ object model — and it would fight Ara's move/drop/provenance design.

So the model is two things, and both now exist in the compiler:

1. **Generated C ABI shims.** A real C++ translation unit owns every C++ construct and exports a plain C ABI; `bindgen-cxx` (libclang → a shim plus Ara bindings) generates that shim. Classes become opaque handles, methods become functions, destructors become `drop fn`, exceptions are caught in the shim and returned as error unions, and overloads are disambiguated by parameter type.
2. **A restricted `@import("*.hpp")`** for the subset that is already C-compatible — `extern "C"`, POD/standard-layout, non-template, `noexcept` — with a structured `A4015` diagnostic pointing at the shim path for everything else.

### Before (hand-written shim)

```cpp
// engine.hpp
class Engine {
public:
    Engine();
    int run(const std::string& input);
    ~Engine();
};
```

Writing the `extern "C"` thunks, exception handling, and destructor glue by hand is possible, and the compiler compiles and links those C++ translation units in a C module. That hand-written path is the proof the generated shape follows.

### After (`bindgen-cxx`)

```sh
python3 tools/bindgen_cxx/bindgen_cxx.py \
    --header widget.hpp --package widget --out-dir build/generated
```

generates `widget_shim.h`, `widget_shim.cpp`, and:

```ara
// build/generated/widget.ara — generated
pub const Widget = struct {
    handle: [*c]void,

    pub fn create() Error!Self { ... }
    pub fn create_i32(seed: i32) Error!Self { ... }
    pub fn add(self: *Self, amount: i32) Error!i32 { ... }

    drop fn(self: *Self) void { c.Widget_free(self.handle); }
};

pub fn widget_scale_i32(x: i32) Error!i32 { ... }
pub fn widget_scale_i32_i32(x: i32, y: i32) Error!i32 { ... }
```

```ara
const widget = @import("widget");

fn main() u8 {
    var w = widget.Widget.create() catch return 1;
    const n = w.add(3) catch return 2; // C++ throw -> error.CxxException
    drop w;                            // runs ~Widget() exactly once
    return 0;
}
```

The generator is deterministic: every flag that changes the surface (`--std`, `--include`, `--define`, `--cxx-flag`, `--instantiate`) is a typed input, and `--check` fails when the checked-in files drift. The interop fixtures build the library plus the generated shim and assert a live-object counter returns to zero after the drops.

And the restricted direct import, with its rejection diagnostic:

```ara
const geo = @import("geo.hpp"); // extern "C" + POD/standard-layout, non-template, noexcept
```

```
error[A4015]: restricted import of C++ header 'engine.hpp' rejected at line 9:
  'Engine': a C++ `class` has no C ABI; ...
  = help: ... generate bindings with `bindgen-cxx` over the C++ header
```

Both paths are covered by the test suite, alongside the accepted and rejected `.hpp` fixtures.

**Out of scope, explicitly:** a C++ frontend, STL containers as native Ara types, exceptions crossing the boundary, RTTI-driven dispatch, and full template metaprogramming. The bet is the same one that made C work: own the ABI, generate the ceremony, and keep the language model intact.

## 11. Lua: the scripting language that ships with the compiler

C programs have embedded Lua for configuration, game logic, plugins, and user scripts for decades, because it is small, fast, and plain ISO C. Ara now does the same by default. Lua 5.4.7 is vendored into the standard library and compiled from source like any other C module, so a program that uses Lua needs nothing installed, on any target Ara builds for ([RFC 0031](/docs/rfcs/0031-embedded-lua)).

The interesting part is not the vendoring. It is that a `.lua` file goes through the same import a C header does:

```lua
-- game.lua
---@param n integer
---@return integer
function fib(n)
  if n < 2 then return n end
  return fib(n - 1) + fib(n - 2)
end
```

```ara
const game = @import("game.lua");

fn main() u8 {
    const value = game.fib(10) catch return 1;   // 55
    return if (value == 55) 0 else 2;
}
```

At compile time Lua's own parser checks the file, so a broken script fails the build instead of the first run that reaches it. The compiler reads the file's interface: every top-level `function`, plus the members of a returned module table. It types each member from the `---@param` and `---@return` annotations that Lua's language server already uses: `integer` is `i64`, `number` is `f64`, a `string` result is copied into a caller-supplied buffer, and anything unannotated is a `lua.Value` handle. Every call returns `lua.LuaError!T`, because Lua can raise at run time. The result is an ordinary generated Ara module that carries the Lua source inside the program, so the binary runs where the `.lua` file does not exist.

The other direction is one attribute. `export(.lua)` makes a top-level Ara function a Lua global in every state the program creates. The compiler generates the C-ABI trampoline and the registration code, and it checks integer arguments against the parameter's range, so a Lua value that does not fit an Ara `u8` is Lua's own "bad argument" error rather than a silent truncation. A parameter type with no Lua value is `A5032` at compile time.

```ara
export(.lua)
fn damage(base: i64, bonus: i64) i64 {
    return base + bonus;
}
```

When the Lua is short, it can live in the Ara file. A file-scope `lua { ... }` block is read with Lua's lexical rules, so a `}` in a string, a comment, a long bracket, or a table constructor does not end it. Its annotated functions are members of `lua`:

```ara
lua {
    ---@param a integer
    ---@param b integer
    ---@return integer
    function add(a, b) return a + b end
}

fn main() u8 {
    const sum = lua.add(20, 22) catch return 1;
    return @truncate(u8, sum);                     // 42
}
```

The block's Lua keeps the file's byte offsets, so Lua's line numbers are the `.ara` file's. A syntax error inside the block is `A5031` at that line and column, and a run-time error reads `main.ara:33: boom`. `lua` is not a keyword: only `lua {` at file scope starts a block.

Because every Lua member is an ordinary module member, the editor needed no Lua mode for completion, hover, or type checking. Two things were added for it. Go-to-definition moves from a generated member to the Lua function that defines it, in the `.lua` file or in the block. An imported file's syntax error is reported inside that `.lua` file, with the `@import` as its import site, the same way a broken Ara module is. The tree-sitter grammar reads a block's body with an external scanner and injects the Lua grammar, so editors highlight it as Lua.

For code that arrives at run time, `std.lua` is the hands-on API: a state of your own, `run` and `runFile`, globals, and Ara functions registered for Lua, with `lua.c` exposing Lua's whole C API when the wrappers do not cover something.

The status is **preview**, gated by the unit and end-to-end suites on macOS and `x86_64-linux-gnu`. What crosses the boundary is deliberately narrow today: integers, `f64`, `bool`, C strings, and `lua.Value` handles. Tables do not yet map to Ara structs, a Lua function with several results keeps the first, and an Ara error union is not yet turned into a Lua error. The [Embedded Lua guide](/docs/guide/lua) has the full type map.

## 12. What stays C, and why that is written down

Ara no longer pretends every C dependency is temporary. After the façade retirements and the pure-Ara crypto port, eight libraries remain on purpose — and that retention is an auditable contract rather than tribal knowledge.

The set is [the Tier-0 C ledger](https://github.com/SOG-web/araba/blob/master/third-party-tier0.json): mbedTLS, PCRE2, libarchive, SQLite, zlib, zstd, liblzma, and brotli. Each entry records the version pin, upstream, SPDX license, a SHA-256 digest of the vendored tree, the C modules that import it, the package that owns it, the security advisory feed, and the tests that gate a version bump. mbedTLS is reached only from the TLS layer, libarchive only through its one archive module. Monocypher is not on the list; the curve port above deleted it.

A ledger nobody checks is a comment, so the file is compiled against reality. The Tier-0 check fails when a version pin, an importer in a build program, a tree hash, or the release SBOM disagrees with the ledger — meaning an unnoticed re-vendor or a forgotten SBOM line is a red build, not a discovery during an incident. The SBOM enumerates every Tier-0 component, so the dependency list a reviewer or a security team reads is generated from the same record rather than transcribed.

The bump procedure is deliberately narrow: triage the advisory, re-vendor, refresh the recorded hash, update the offline advisory snapshot where needed, then run the named gates. What this is *not* matters as much: it is not a re-vendoring project and not a promise to port these engines. A pure-Ara codec or regexp engine stays long-horizon work, gated on the same differential harness that retired Unicode widths and TOML. The point of the ledger is narrower — "which C do we ship, and why" gets one machine-checkable answer, so a security bump has an owner, a recorded pin, and an SBOM line before anyone has to reconstruct them under pressure. Details in [Tier-0 C retention](/docs/design/tier0-c).

## 13. The same discipline, one editor buffer over

The boundary problem is not unique to C. `araba-lsp` faces it between *producers*: an editor sends a keystroke, not a file, and a language server can be correct about the compiler and still be wrong about the buffer.

`textDocument/didChange` is incremental. Each event is either a partial range replacement (in a negotiated UTF-8/16/32 position encoding) or a whole-document replacement, and the events are ordered. The subtle rule is that a whole-document event makes every event before it irrelevant: replaying those ranges against the new text is at best wasted work and at worst corruption. The server applies content changes through one helper that scans backward to the **last** whole-document event, starts from that text, and applies only the partial events after it — machinery adapted from the Zig Language Server's tested helper, with the same provenance discipline: adapted files carry a per-file header in the notices list, the donor checkout is a reference and never a dependency, and one donor bug is deliberately not carried over (its text-edit comparator is not a strict weak ordering on nested ranges; the port orders by start, then end, so the sort gets a comparator it can trust).

Fast truth and slow truth are also different truths. The fast tier lexes and parses in milliseconds so a syntax error appears during typing; the full compiler pass (lexer → parser → SIR → sema) is debounced because it is far heavier. Both produce `textDocument/publishDiagnostics`, and previously each wrote its own notification — until timing handed you this sequence: the full pass computes diagnostics for revision 7, the user types revision 8, the fast parser publishes a syntax error for 8, and revision 7's result arrives and replaces it. The compiler was right; the editor now shows stale diagnostics.

Diagnostics are now stored per `(tag, uri)` — `.syntax`, `.compiler`, and a `.build` tag reserved for build-on-save — where each entry carries the document version it was computed from and owns its diagnostic list in its own arena. A push whose version is older than the stored entry is dropped. The full pass clears the superseded `.syntax` tag, so a later clean analysis does not leave a stale parse error behind. A published document is one merged, version-stamped notification, and `didClose` or a watched-file deletion clears every tag for a URI and publishes one empty snapshot — which is what makes a closed file's squiggles actually disappear. It is not a second type model: each diagnostic is already built from compiler facts; the collection only holds and merges them, exactly as the C boundary only mirrors what the target already says.

## 14. What's next

The committed direction for native code is:

- move the hosted evented I/O path off its C `epoll_*` shim and onto the raw Linux package, so the kernel ABI has one owner per platform;
- grow macro projection past expression and errno-style lvalues to typed parameter passing for statement-shaped function-like macros;
- carry `wasm32-wasi` and `linux-aarch64` past preview — full WASI I/O and a hosted `App` on one side, platform packages, syscalls and TLS on real arm64 hardware on the other, plus the Windows runner blocked by its `stdlib.h` pointer-macro projection;
- extend `bindgen-cxx` beyond the first slice — class templates (explicit `--instantiate` names are declared today but their methods are not yet thunked), POD structs by value, and function-local `.hpp` imports;
- widen the Lua boundary: `---@class` tables as Ara structs, multiple results, `[]const u8` strings, and Ara error unions raised as Lua errors;
- finish the remaining register-boundary coercions, which today refuse loudly with `A5008` rather than guess;
- keep the C error bridge, `printf` format verification (`A3050`), and the vector-harness migrations moving as separate, verified steps — the codec engines and the regexp engine are the remaining candidates, and each is long-horizon.

Ara's bet has not changed: the fastest path to a new systems language is not pretending C does not exist. It is making C a first-class dialect, with Ara's ownership, effects, and determinism layered on top — and extending the same discipline to C++ through generated ABI shims, to vendored C libraries through differential vector proofs, to native text and wide atomics through honest types and layouts, to retained C through a ledger that fails a build, and to a target by refusing it until something can actually run its binaries.

## Further reading

- [C Interop Guide](/docs/guide/c-interop)
- [Embedded Lua guide](/docs/guide/lua) and [RFC 0031](/docs/rfcs/0031-embedded-lua)
- [Memory Behavior — Affine & Linear](/docs/guide/memory)
- [Pattern Matching — Union vs Enum](/docs/guide/pattern-matching)
- [Build configuration guide](/docs/guide/developer-tools)
- [C standard and libc boundary](/docs/design/c-standard-boundary)
- [Tier-0 C retention](/docs/design/tier0-c)
- [Language reference](/docs/language-reference)
- [Contribute on GitHub](https://github.com/SOG-web/araba)
