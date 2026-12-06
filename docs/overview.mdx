---
title: Language Overview
description: A non-normative, comprehensive tour of Ara's language surface, memory model, contracts, native strings, concurrency, C interop, and toolchain map.
sidebar:
  label: Language Overview
  icon: compass
  order: 2
---

# Language Overview

Ara is a statically typed, compiled systems language with deterministic scope
cleanup, explicit ownership and capability choices, checked provenance for the
ordinary pointer/slice surface, and a first-class C boundary. This page is a
**non-normative tour**: it gives one useful path through the implemented language
and points to the pages that own the details. It is intentionally not an
exhaustive manual and it does not maintain a second support matrix.

The source of truth is split by concern:

- [Language reference](/docs/language-reference) and its mechanically checked
  [surface inventory](/docs/language-reference/surface) own the committed final
  syntax, contracts, diagnostics, and semantics.
- [`capabilities.json`](../capabilities.json) and
  [`target-capabilities.json`](../target-capabilities.json) are the
  registry sources for surface and target status; their generated view is
  [`CAPABILITIES.md`](../CAPABILITIES.md). Do not infer support from a code
  example in this page.
- [Release gates and known limitations](/docs/design/release-gates) own the
  readiness language. A stable label is meaningful only together with its
  named CI gate.
- The accepted design records are [RFC 0015](/rfcs/zig-shaped-containers-and-syntax),
  [RFC 0012](/rfcs/safe-borrowing), [RFC 0007](/rfcs/comptime),
  [RFC 0006](/rfcs/concurrency-io), [RFC 0008](/rfcs/packages-builds),
  [RFC 0011](/rfcs/modules-imports), and [RFC 0023](/rfcs/tuple-packs-and-callables).

:::note[Committed final syntax]
Examples use the committed final container-oriented syntax. Every file is an
implicit root container; named types and contracts are `const Name = struct
{ ... };`, `enum`, `union`, `error`, `trait`, and `interface` bindings; imports
are literal-only `@import` bindings; and the pre-cutover declaration-style
containers, `import` statements, `match`, and old loop binders are not
compatibility spellings. The bootstrap and repository corpus have migrated;
the remaining self-host equivalence work is tracked separately.
:::

## First program

The hosted entry point receives a `*process.App` when it needs ambient
capabilities. The following is a complete runnable program.

```ara
const process = @import("runtime.process");

fn main(app: *process.App) u8 {
    app.console.print("Hello, Ara!\n");
    return 0;
}
```

With the built compiler, `araba hello.ara hello && ./hello` prints the message
and exits with status `0`. For package workflows, start with the
[quickstart](/docs/guide/quickstart), then use the feature map below.

## Feature map

| Area | What to know first | Canonical follow-up |
| --- | --- | --- |
| Roots and imports | Files are containers; `@import` returns a root container; `pub` controls visibility. | [Modules and imports](/docs/guide/01-basics#entry-point), [RFC 0011](/rfcs/modules-imports) |
| Values and aggregates | Containers, tuples, arrays, slices, enums, unions, literals, defaults, and layout modifiers. | [Basics](/docs/guide/01-basics), [Structs and methods](/docs/guide/02-structs-and-methods) |
| Contracts and polymorphism | `trait`, `interface`, `impl`, `extend`, static bounds, witnesses, and explicit `dyn`. | [Interfaces and traits](/docs/guide/05-interfaces), [Extensions](/docs/guide/08-extensions) |
| Strings and text | `str`, `char`, byte slices, owned `String`/`CString`, and C-string invariants. | [Native strings](/docs/language-reference/native-strings) |
| Errors and control | Error sets, `try`, `catch`, `defer`, `errdefer`, exhaustive `switch`, `guard`, and labeled values. | [Errors and cleanup](/docs/guide/11-errors-and-cleanup), [Pattern matching](/docs/guide/06-pattern-matching) |
| Memory and concurrency | `move`/`drop`, checked versus raw pointers, `Cell`/`RefCell`, `Send`/`Sync`, tasks, queues, and `select`. | [Memory behavior](/docs/guide/memory), [Exclusivity](/docs/language-reference/exclusivity), [Concurrency safety](/docs/language-reference/concurrency-safety) |
| Compile time | Type factories, comptime evaluation, reflection, builtins, and generated declarations. | [Comptime](/docs/guide/04-generics-and-inheritance#1-generic-type-factories-and-functions), [Surface](/docs/language-reference/surface#compile-time-evaluation) |
| C and C++ | `.h` dispatch, C ABI/coercions, exported callbacks, and the restricted C++ bridge. | [C interop](/docs/guide/c-interop), [C++ interop](/docs/guide/cpp-interop) |
| Embedded Lua | Built-in Lua 5.4, `@import("x.lua")` typed modules, and `std.lua`. | [Embedded Lua](/docs/guide/lua) |
| Tooling and packages | `araba.aon`, typed `build.ara`, the nine-field `process.App`, formatter behavior, profiles, and targets. | [Developer tools](/docs/guide/14-developer-tools), [Standard library](/docs/api/std), [Targets](/docs/design/release-gates#tooling-and-targets) |

## Learning path

1. Read [Chapter 1: Basics](/docs/guide/01-basics) and compile the first program.
2. Learn containers, literals, ownership, and the distinction between a value
   and a resource in [Chapters 2–3](/docs/guide/02-structs-and-methods).
3. Choose static or dynamic polymorphism in [Chapter 5](/docs/guide/05-interfaces),
   then read [extensions](/docs/guide/08-extensions) and [closures](/docs/guide/07-closures-and-callables).
4. Use [errors and cleanup](/docs/guide/11-errors-and-cleanup) before reaching
   for raw pointers; use [exclusive containers](/docs/language-reference/exclusivity)
   for dynamic aliasing that remains inside one owner.
5. Add C only when the boundary is real: start with [C interoperability](/docs/guide/c-interop),
   and treat the C++ restrictions on the linked page as intentional.
6. Finish with the [package and toolchain guide](/docs/guide/14-developer-tools),
   the [API index](/docs/api), and the [release-gate dashboard](/docs/design/release-gates).

## 1. Files, roots, and imports

Every file has an implicit, ordered, compile-time root container. `@This()` at
file scope denotes that root. A non-`.h` import literal is a logical Ara or
package module name and returns its root container; a `.h` literal invokes the
C frontend and returns a generated C root container. The local name is chosen
by an ordinary `const` binding.

- There is no declaration-style import, wildcard import, ambient search path,
  or runtime module object.
- `pub const alias = @import("logical.module");` re-exports a root.
  `pub const Name = module.Name;` re-exports a selected public member.
- Declarations are private by default. A public API cannot expose a private
  type, error set, trait bound, or root container.
- Imports are discovered before ordinary semantic evaluation. Comptime code
  cannot invent an import string or make imports conditional at runtime.
- A logical module maps to either `path.ara` or `path/mod.ara`; having both is
  an ambiguous module source. `lib.ara` is the package entry point when a
  package is imported by its package name.

The standard library root re-exports domains, but current examples use direct
leaf imports because qualified access through nested re-export containers is
not the general leaf-module spelling yet. For example, the current allocator
path is `@import("std.mem.alloc")`.

### Visibility, re-exports, and cycles

Module import cycles are legal: the resolver processes the strongly connected
component before checking bodies. A cycle still fails when it creates an
actually invalid semantic cycle, such as infinitely recursive by-value layout,
inheritance, a non-terminating alias, or cyclic top-level comptime evaluation.
Pointer indirection is enough to break a type-layout cycle.

This is different from a package dependency cycle. Path/workspace package
strongly connected components are allowed and co-compile; build-step and
`module_deps` cycles are errors. The distinction is a graph rule, not a reason
to reject an otherwise valid mutual module import.

## 2. Bindings, literals, and primitive types

`const` bindings are immutable; `var` bindings are mutable. Redeclaring a
visible name is an error, and an ordinary local scope does not silently
shadow. `undefined` creates typed storage whose contents are unspecified until
written; it is a declaration of storage, not an implicit value.

A complete binding example is runnable:

```ara
fn main() u8 {
    const speed: u64 = 299792458;
    const default_byte = 255; // u8 when no context supplies another type
    var count: u8 = 0;
    count += 1;
    if (count != 1 or speed == 0) return 1;
    return 0;
}
```

Top-level `var` is different from a local: it is a real, addressable mutable
global. Its initializer must still be a compile-time constant, and the current
top-level global surface accepts scalar integer, float, and boolean values.
`threadlocal var` gives each target thread an independent copy.

Defaults are ordinary expressions. Struct fields can have defaults, and
trailing function/interface-method parameters can have defaults. A default
function parameter may use a context capability, but defaults do not travel
through a function-pointer value or a callable struct field: those values carry
only their structural parameter and return types. This keeps a callable field
from retaining defaults from whichever function was assigned most recently.

### Primitive inventory

| Family | Types and meaning |
| --- | --- |
| Signed integers | `i8`, `i16`, `i32`, `i64`, `i128`, `isize` |
| Unsigned integers | `u8`, `u16`, `u32`, `u64`, `u128`, `usize` |
| Floating point | `f16`, `f32`, `f64`, `f128` |
| Boolean/control | `bool` (`true`, `false`), `void`, `noreturn` |
| Metatype | `type`, for compile-time type values |
| Unicode scalar | `char`, a 32-bit Unicode scalar value; it is not C `char` |
| C scalars | `c_char`, `c_short`, `c_ushort`, `c_int`, `c_uint`, `c_long`, `c_ulong`, `c_longlong`, `c_ulonglong`, `c_long_double` |
| C varargs | `c.va_list`, whose size and operations follow the selected target ABI |
| Opaque FFI value | `anyopaque`, used only behind a pointer |
| Function/callable values | `fn(Args, ...) R`, `*const fn(Args, ...) R`, closure values, and `export(.c) fn` for C callbacks |

C scalar widths, signedness, alignment, and `c_long_double` representation are
selected-target facts. Do not substitute a host width for a target ABI; the
C ABI oracle and the [target registry](../target-capabilities.json) own those
answers.

### Literal defaults and forms

- An all-literal integer expression with no other context defaults to `u8`,
  not `i32`. A typed destination, parameter, return, field, call argument, or
  other integer operand supplies the context. Mixed integer arithmetic adopts
  the non-literal operand's type before range checking.
- A character literal such as `'A'` defaults to `char`. An expected `u8`
  accepts one representable byte; a non-ASCII scalar is not silently narrowed.
- A string literal defaults to the native borrowed UTF-8 view `str`, not
  implicitly to `[]const u8`, `String`, or `CStr`. The expected type selects
  another representation.
- Decimal, `0x`, `0o`, and `0b` integer forms, digit separators, raw strings,
  multiline strings, character escapes, and comptime interpolation are
  supported. Conversion spellings include `as`, `@intCast`, `@truncate`,
  `@saturate`, and `@bitCast`; a potentially lossy conversion is not implicit.
- Ordinary `+`, `-`, and `*` follow the selected profile's checked/wrapping
  policy. `+%`, `-%`, and `*%` always wrap; `+|`, `-|`, and `*|` always
  saturate. The [profile model](/docs/design/profiles) and
  [numbers guide](/docs/guide/01-basics#numbers-operators-and-conversions)
  explain the axes.

## 3. Native strings and owned text

Ara keeps text, bytes, ownership, and C-string representation separate:

| Type | Ownership and invariant | Typical use |
| --- | --- | --- |
| `str` | Borrowed, immutable `{ptr,len}` view of valid UTF-8; may contain NUL | Text literals and borrowed text |
| `String` | Owned, move-only UTF-8 resource backed by an explicit allocator | Growable owned text |
| `[]const u8` / `[]u8` | Borrowed byte slices; no UTF-8 promise | Binary data and bytes |
| `CStr` | Borrowed NUL-terminated view with no interior NUL; need not be UTF-8 | C string input |
| `CString` | Owned NUL-terminated resource with no interior NUL | Owned C string output |
| `char` | One Unicode scalar value | Character-level text operations |

Contextual literals never allocate. This is a **fragment (declarations only; not a complete entry point)**:

```ara
const text: str = "hello";
const bytes: []const u8 = "hello";
const terminated: [:0]const u8 = "hello";
const c_name: CStr = "hello";
```

A bare `String` or `CString` initializer is rejected: construct it explicitly
with an allocator. The current owned APIs live in `std.text.string`. This is
a complete runnable owned-text example:

```ara
const alloc = @import("std.mem.alloc");
const text = @import("std.text.string");

fn main() u8 {
    var allocator = alloc.SmpAllocator {};
    var owned = text.String.from(&allocator, "Ara") catch return 1;
    if (owned.asStr() != "Ara") return 2;
    return 0;
}
```

`String` and `CString` are resources and clean up at scope exit. Use
`StringBuilder` for incremental owned text and `std.mem.bytes.BytesBuilder` for
bytes. Integer indexing directly on `str` is rejected: choose `asBytes()`,
`codepoints()`, or `graphemes()` explicitly.

The native-string surface is classified as **preview** by
[`capabilities.json`](../capabilities.json), with the named `test-unit` and
`test-e2e` gates and the limitation that grapheme/codepoint indexing beyond
iterator APIs remains work. The [native-strings reference](/docs/language-reference/native-strings)
is the contract; the [text API](/docs/api/std/text) is the symbol map.

## 4. Aggregates, layouts, and inheritance

The main container forms are `struct`, `open struct`, `extern struct`,
`packed struct`, `enum`, `union`, `union(enum)`, `trait`, and `interface`.
Every direct field in a struct literal is initialized unless the field has a
default. A default expression is evaluated at each literal site; it may use
constants and comptime-known operations, but not other fields of that literal
or locals of the constructing function. This is a complete runnable example:

```ara
const Config = struct {
    name: []const u8 = "default",
    retries: u8 = 3,
    verbose: bool = false,
};

fn main() u8 {
    const config: Config = .{};
    if (config.retries != 3 or config.verbose) return 1;
    return 0;
}
```

`extern struct` requests the selected target's C record layout. `packed struct`
is byte-packed with alignment 1; sub-byte integer types are not available, so
Ara-authored `packed` records do not yet provide bit-level sub-byte fields.
`Pod` is structural: fixed arrays, integers/floats, and pointer-free,
destructor-free `extern`/`packed` aggregates made recursively from `Pod`
fields satisfy it. `std.mem.view`, `view_mut`, `view_slice`, and
`view_slice_mut` use that contract for checked size/alignment validation.

A concrete container can bind `const Self = @This();` for its own receiver
methods. In a `trait` or `interface`, `Self` means the implementing type.
`extend` does not create another concrete type: name the target directly
(`extend Counter { ... }`) or use the target binder (`extend T: Readable`).
Do not assume a `Self` alias in an extension.

Multiple struct inheritance uses `open struct` bases and explicit base
subobjects. Base order is layout-significant; derived fields and bases drop in
reverse order. `virtual fn`, `override fn`, and `final fn` provide virtual
methods, while `as(Type)` and `as_unchecked(Type)` provide checked and
reviewed downcast/crosscast operations. See [Chapter 4](/docs/guide/04-generics-and-inheritance)
for the full inheritance surface and its tests.

The declaration attributes are part of the visible surface:

| Attribute | Meaning |
| --- | --- |
| `@(resource)` | Affine resource with move-only ownership and scope cleanup. |
| `linear` (container modifier) | Linear resource contract; it implies resource ownership and requires consumption. |
| `@(discardable)` | Allows an affine resource result to be discarded at statement level. |
| `@(stable_address)` | Declares storage-stability facts used by owner/provenance analysis. |
| `@(may_reallocate)` | Declares that a method may invalidate views into its receiver. |
| `@(secret)` | Redacts a type or field at the formatting/panic boundary. |
| `@(c_handle(...))` | Carries the C-handle resource contract and its destructor metadata. |
| `@(plugin_export)` | Emits the versioned plugin descriptor for an interface binding. |

`@effects(...)` is the separate function effect ceiling, and `@(checked)` is
the opt-in runtime check for an undecidable `where` predicate. The complete
attribute inventory and applicability are mechanically checked on the
[surface page](/docs/language-reference/surface#declaration-attributes).

## 5. Control flow, patterns, and final values

Ara uses one exhaustive `switch`; `match` is not an alias. `switch` can be a
statement or expression and supports enum/tuple/struct/optional/error-union
payloads, ranges, alternatives, guards, move-aware bindings, and `_`.

`if` and labeled blocks can produce values, but ordinary function bodies do not
implicitly return their final expression. A value block must leave through
`break :label value` (or diverge). The following is a complete runnable
example:

```ara
fn classify(n: u8) u8 {
    return switch (n) {
        0 => 10,
        1..=9 => 20,
        _ => 30,
    };
}

fn main() u8 {
    const first = choose: {
        if (classify(0) == 10) break :choose 1;
        break :choose 0;
    };
    return if (first == 1) 0 else 1;
}
```

`while (condition) : (step) { ... }` runs its continue expression on explicit
continues and at the end of each iteration. `for (items) |item|` and
`while (iterator.next()) |item|` are the loop forms. Loops may carry labels;
`break :label value` and `continue :label` target an enclosing loop or value
block.

`guard (condition) else { ... }` exits the current function or block when the
condition is false; the `else` body must diverge. It also has a capture form
for optional/error-union payloads, and the captured binding remains visible
after a successful guard.

### Refinement types and `where`

A function, type factory, or `impl` can carry a compile-time `where` predicate.
A refinement type uses the same predicate after its base type. This is a
static contract, not an error union and not a runtime exception:

```ara
// Fragment: declarations only, not a complete entry point.
fn digit(value: u8) u8
where 0..=9 {
    return value;
}

const Digit = u8 where 0..=9;
```

A decidable false predicate is rejected at the call/conversion boundary
(`A4020` or `A4022`). An undecidable predicate is assumed by default so
ordinary code pays no runtime cost; mark the clause `@(checked)` when an
explicit runtime check is desired. Range sugar is a closed interval check,
and the predicate can use compile-time parameters, `@sizeOf`, `@alignOf`, and
integer comparisons. The canonical details are in the
[static-contracts section](/docs/language-reference#static-contracts-and-refinement-where).

## 6. Errors, options, and cleanup

An error set names recoverable failure cases, and `E!T` is either a `T` or an
error from `E`. Error sets can compose declared sets and add cases:

```ara
const Base = error {
    NotFound,
};

const ReadError = error(Base) {
    Invalid,
};

fn read(ok: bool) ReadError!u8 {
    if (!ok) return error.Invalid;
    return 7;
}

fn main() u8 {
    return read(true) catch 1;
}
```

`try`/`?` forwards an error, `catch` handles it, `orelse` supplies an optional
fallback, and `catch null` converts a failed error union to `null`. `if (expr)
|value|` and `while (expr) |value|` bind successful payloads. `switch` is the
exhaustive form when the full error or variant set matters. The error example
above is complete and runnable.

Cleanup is a lexical stack:

- `defer expression` runs on every exit from its scope, in LIFO order.
- `errdefer expression` runs only when the scope exits through an error.
- `drop value` runs resource cleanup immediately; implicit drop handles a
  resource left at scope exit.
- A `linear` resource must be consumed on every path. Its current linear
  diagnostics are **`A3047` (`linear_not_consumed`)** when it is still
  initialized at scope end and **`A3048` (`linear_branch_unconsumed`)** when
  consumption is inconsistent across branches. Do not reuse the old resource
  wording that associated those cases with `A3040`/`A3041`; the generated
  [diagnostics reference](/docs/language-reference/diagnostics) is authoritative.
- `trust { forget(value); }` is the explicit steal/cleanup-suppression boundary.
  It is not ordinary pointer arithmetic and it should be greppable.

`@effects(...)` is a separate optional function ceiling for allocation, I/O,
panic, async, blocking, atomics, unsafe/trust, and nondeterminism. Effects are
inferred even when the declaration attribute is omitted; the attribute is an
assertion, not a second required language mode. See [effects](/docs/language-reference/effects).

## 7. Ownership, resources, and checked/raw pointers

An unmarked parameter is a read-only borrow, `mut` is an exclusive borrow, and
`move` transfers ownership. Plain values copy; a type with cleanup, a resource
field/base, or a resource declaration is move-only. `drop fn` supplies
infallible cleanup. `@(resource)` is affine: move-only and silently cleaned at
scope exit. `linear struct` is linear: move-only and required to be
consumed. `@(discardable)` permits an affine resource result to be discarded
at statement level; it does not make a linear value consumable.

The pointer and view inventory is:

| Form | Meaning |
| --- | --- |
| `*T` / `*const T` | Checked, non-null, single-item mutable/shared pointer. |
| `[]T` / `[]const T` | Checked mutable/shared slice with pointer and length. |
| `[:0]T` / `[:0]const T` | Checked slice with a sentinel element at `.len`. |
| `[*]T` / `[*:0]T` | Unbounded many-item pointer, optionally sentinel-terminated; indexing is unchecked. |
| `[*c]T` / `[*c]const T` | Nullable, unchecked C pointer surface. The explicit spelling is available in Ara, but imported C pointee `const` projection has the limitation noted below. |
| `raw *T` / `raw *const T` / `raw []T` | Explicit unproved pointer/slice surface. |
| `*anyopaque` / `?*anyopaque` | Non-null or nullable opaque handle; it is never dereferenced as a value. |

The checked pointer/slice forms are `*T`, `*const T`, `[]T`, and `[]const T`.
The compiler records provenance roots and summaries rather than source-level
lifetime parameters. It diagnoses an escaping view (`A3029`/`A3035`), moving
or dropping an owner while a view is live (`A3031`/`A3032`), conflicting
shared/exclusive access (`A3033`/`A3034`), and reallocation invalidation
(`A3037`).

Raw/unproved forms are `raw *T`, `raw *const T`, `raw []T`, the unbounded
`[*]T`/sentinel many-item forms, and `[*c]T`. The C and many-item surfaces are
not checked views. Pointer builtins themselves are not wrapped in `trust`:

- `@ptrCast(Target, pointer)` produces exactly the target type you spell.
- `@ptrFromInt(Target, address)` is an unproved manufactured address and must
  target a raw/`[*]`/`[*c]` surface.
- A raw value does not silently become checked (`A3036`). Adopting a
  manufactured address into a checked `*T` is an explicit `trust fn` claim;
  layout-compatible `@ptrCast` of an already obtained C/raw pointer is a
  different, explicit cast direction. `trust { @ptrCast(...) }` is rejected
  (`A3028`).

**Status matters:** the registry classifies the checked provenance feature as
`preview`, not as a blanket “all memory is proven” promise. Its named
limitations include missing durable package-boundary summary serialization,
conservative owned-result fallbacks for indirect calls, and documented
standard-library storage-stability allowlists. FFI, `trust`, raw values, and
unproved pointer arithmetic remain explicit boundaries. The exact limitations
are in [`CAPABILITIES.md`](../CAPABILITIES.md) and the
[provenance reference](/docs/guide/memory).

### Runtime-checked containers

Static provenance does not need to reject every dynamically aliased pattern.
`std.sync.cell` makes the residual check visible in the type:

- `Cell(T)` is single-threaded, plain-value `get`/`set`/`replace`/`swap`, and
  is not `Sync`.
- `RefCell(T)` has `borrowShared`, `borrowExclusive`, and `tryBorrow*` forms.
  It returns affine `Ref`/`RefMut` guards; conflicting dynamic borrows panic
  or return `BorrowError.AlreadyBorrowed`.
- `SyncRefCell(T)` is the lock-backed variant and is `Sync` when `T: Send`.

These check aliasing, not use-after-free. The owner relationship and live
storage still come from the static analysis. The container implementation and
tests are covered by [runtime-checked exclusivity](/docs/language-reference/exclusivity)
and `tests/unit/std/cell_test.ara`.

### Recursive value types

Recursive document/tree values use an owning recursive slice, not a movable
self-pointer. This is a **schema fragment (not a complete allocator-backed
implementation)**:

```ara
const Value = struct {
    const Self = @This();

    kind: u8,
    items: []Value,
};
```

The slice is heap-backed child storage that moves with the owner; a recursive
`deinit` walks and frees it. A checked `next: ?*Node`/`self: *Node` field is
rejected because an inline or freely movable owner can invalidate its address.
Use owning slices for DOM-style trees, arena indices/address-stable storage
for intrusive graphs, or a raw pointer only at a deliberate trust boundary.
See [recursive value types](/docs/language-reference/recursive-types) and
`tests/bootstrap/recursive_tree.ara`.

## 8. Static traits, interfaces, witnesses, and extensions

`trait` is a static contract. It can declare associated types/constants and
methods; generic functions with `T: Trait` monomorphize and do not create a
runtime witness table. Blanket implementations are selected by specificity,
while unrelated overlapping blankets are rejected.

`interface` is a nominal dynamic contract. `impl Interface for Type` registers
a witness relationship, and `*const dyn Interface` explicitly requests
runtime witness-table dispatch. A public inherent method can itself be the
witness; an empty `impl` then reuses that method for both concrete and dynamic
calls. A non-public inherent method is not the public witness surface. Contract
methods are public contract operations even when the declaration does not
repeat `pub`; witness implementations in an `impl` body are written as `fn`.

This is a complete, runnable witness example:

```ara
const Speaker = interface {
    fn speak(self: *const Self) u8;
};

const Alarm = struct {
    level: u8,

    pub fn speak(self: *const Alarm) u8 {
        return self.level;
    }
};

impl Speaker for Alarm {}

fn play(value: *const dyn Speaker) u8 {
    return value.speak();
}

fn main() u8 {
    const alarm = Alarm { .level = 42 };
    if (alarm.speak() != 42 or play(&alarm) != 42) return 1;
    return 0;
}
```

`dyn` is explicit: a static `T: Interface` bound never erases a value and
never implies allocation. Dynamic casts use the witness relationship. The
[interfaces guide](/docs/guide/05-interfaces) covers default methods,
associated types, interface inheritance, and generic dispatch.

Extensions add inherent methods without changing the original declaration.
This is a complete runnable example:

```ara
const Counter = struct {
    value: u32,
};

extend Counter {
    fn increment(self: *Counter) void {
        self.value = self.value + 1;
    }
}

fn main() u8 {
    var counter = Counter { .value = 40 };
    counter.increment();
    return if (counter.value == 41) 0 else 1;
}
```

A generic `extend T: Readable { ... }` uses the binder `T` in its receivers.
There is no `pub` on each extension method; visibility follows the extended
type/module relationship. Extensions are statically selected, are not virtual
slots, and cannot add fields or alter layout. The [extensions guide](/docs/guide/08-extensions)
is canonical.

## 9. Closures, tuple packs, `Fn`, and `BoxFn`

Closure literals have an explicit capture list. A plain capture copies a
value, a pointer capture observes/mutates the pointed-to storage, and a
resource capture needs `move`. Nothing is captured implicitly. A closure is
normally a stack, non-escaping value; use an explicit allocator and the
current `std.sync.closure` API when it must be owned and erased.

Tuple packs are tuple types, not the `type<A, B>` constraint-set syntax:

- `()` is the empty pack.
- `(T,)` is a one-element pack; the trailing comma is significant.
- `(A, B, ...)` is a two-or-more-element pack.

`Fn(Args, R)` and `FnMut(Args, R)` are compiler-known callable contracts.
Their `call` method receives the pack as one tuple argument. This is a
**callable fragment (not a complete entry point)**:

```ara
fn apply(f: F: Fn((i32,), i32), args: (i32,)) i32 {
    return f.call(args);
}
```

`BoxFn(Args, R)` is the explicit homogeneous erased callable. The current
`std.sync.closure.erase` API takes the concrete closure type, tuple pack,
return type, allocator, moved closure, caller-supplied invoke trampoline, and
nested-resource drop trampoline. It performs one explicit heap allocation and
an indirect call; it does not choose an allocator implicitly. `BoxFn0`,
`BoxFn1`, and `BoxFn2` remain thin deprecated wrappers in the accepted
[RFC 0023](/rfcs/tuple-packs-and-callables) migration surface.

## 10. Compile-time evaluation and reflection

Compile-time code is ordinary Ara evaluated by the compiler's typed-MIR
interpreter under instruction, frame, call, and allocation budgets. It is
pure and hermetic: no I/O, threads, clocks, randomness, environment, C calls,
inline assembly, or host addresses. A non-terminating or budget-exhausting
query reports a structured comptime diagnostic rather than hanging the build.

Useful forms include:

- `comptime` parameters and locals, `comptime if`, `comptime for`, and
  `comptime { ... }`; `comptime generate { ... }` injects declarations into
  the enclosing scope.
- Type factories: `fn Name(comptime T: type, ...) type { return struct {
  ... }; }`, applied with `Name(T)`.
- Layout/reflection builtins: `@sizeOf`, `@alignOf`, `@typeName`,
  `@typeInfo`, `@TypeOf`, `@activeTag`, `@tagName`, and `@payload`.
- `reflect.kind`, `name`, `signed`, `byte_slice`, `field_count`, `fields`,
  `enum_cases`, `union_cases`, and `reflect.implements(T, Contract)`.
- `@validateTemplate`, `@renderStaticTemplate`, `@captureTemplate`,
  `@embedFile`, `@compileError`, and `@compileLog`; file embedding is limited
  to declared manifest inputs.
- `@import("builtin")` exposes the resolved target, profile, freestanding and
  single-threaded policy, and target predicates. `std.platform` is the
  supported target-selection front end.

The compile-time/optimizer surface is classified as **experimental** by the
registry, with `test-unit`, `test-optimizer`, `test-baselines`, and
`test-perf` named in its limitations. The [surface reference](/docs/language-reference/surface#compile-time-evaluation),
[RFC 0007](/rfcs/comptime), and [compile-time baseline](/docs/design/compile-time-baseline)
own the current evaluator/optimizer status; this overview does not turn those
gates into a broader stability claim.

## 11. Structured concurrency, `Send`/`Sync`, and `select`

Ara has no ambient event loop and no `async fn` syntax. The injected
`std.sync.concurrency.Io` capability owns task execution. The hosted default
is `ThreadedIo`; `InlineIo` is deterministic for tests, and `EventedIo` uses
the selected platform's event backend where available. `localAsync` is a
same-thread path whose `LocalFuture` is not transferable.

- `Io.async(A, R, f, args)` may run inline or later and returns a
  `Future(A, R)` without a start error.
- `Io.concurrent(...)` promises independent progress or returns
  `ConcurrencyError.ConcurrencyUnavailable` before starting.
- `Future` joins with `await`; dropping an unfinished future requests
  cancellation and joins it. `TaskGroup` owns unordered work, joins through
  `taskGroupAwait`, and cancels/joins on drop. There is no detached task API.
- `Queue(T)` is the bounded multi-producer/multi-consumer channel. `send`
  moves an element and `SendResult(T)` returns the unsent value on failure.
- `AsyncMutex`, `Mutex(T)`, atomics, and condition primitives are library
  types. The compiler enforces the transfer/share facts at task boundaries; it
  does not prove arbitrary application-level race freedom.

`Send` means ownership may cross a thread-capable task boundary. `Sync` means
shared access through `*const T` may cross. They are structural auto traits.
Thread-affine types opt out with `impl !Send for T {}` or `impl !Sync for T
{}`. A positive assertion is deliberately reviewed: `trust impl Send for
ForeignHandle {}` / `trust impl Sync for ForeignHandle {}`. A bare `dyn`
has no cross-thread promise unless its composition includes `+ Send` or `+ Sync`.

`select { ... }` is syntax over ready operations. It has queue receive/send,
future await, and clock deadline arms, with optional `else` for a
non-blocking poll. Arms are probed in written order; at most one deadline and
one final `else` are allowed:

```ara
// Schematic select fragment: q, f, and clock are local capability values.
select {
    q.receive() => |message| handle(message),
    f.await() => |value| finish(value),
    clock.sleepUntil(deadline) => giveUp(),
    else => tryAgain(),
}
```

A `select` arm body runs inside the wait, so an unlabeled `break`/`continue`
there is rejected; use a label to jump to an enclosing loop. The exact probe
operations and current `Queue`/`Future` methods are in the
[concurrency reference](/docs/language-reference/concurrency-safety) and
[concurrency API](/docs/api/std/sync). The runtime/concurrency capability is
classified as preview in the registry with `test-e2e`, `test-native`, and
`test-sanitizers` named as gates.

## 12. C interoperability and the C++ boundary

A `.h` import is a C root container. The C frontend uses the selected target
ABI, target/toolchain include roots, and package-declared roots. Headers,
defines, sources, objects, libraries, frameworks, and flags are typed build
inputs associated with the header import; `araba.aon` has no `c_modules` table.

This program is runnable when a hosted C target is available:

```ara
const stdio = @import("stdio.h");

fn main() u8 {
    stdio.printf("distance: %.2f\n", 5.0);
    return 0;
}
```

The C type inventory includes the `c_*` scalars above, `c.va_list`, imported
`extern` records/unions, C function pointers, and the C pointer forms
`[*c]T` and nullable C handles. `extern struct` is the specified aggregate
layout for a stable C boundary. C by-value aggregates follow Clang's selected
psABI; records that the current coercion cannot represent are rejected rather
than miscompiled.

The ergonomic coercions are directional:

| Direction | Rule |
| --- | --- |
| Ara to C | `*T`/`[*]T` to `[*c]T`, pointers to `[*c]void`, `null`/optionals to C pointers, layout-equivalent primitives, literals/arrays to C pointers, and `export(.c)` functions to C callback pointers. |
| C/raw back to checked Ara | Explicit `@ptrCast` after checking the value; a raw value never silently becomes checked. `@ptrCast` is not itself a reason to add `trust`. |
| Slice to C string | Explicit `.ptr` or a `std.mem.cstr` helper, because a dynamic slice may not have a trailing NUL. A true string literal/array has the compiler's NUL-terminated storage. |
| C const | The current frontend has a named limitation: C pointee `const` is not projected into `[*c]const T` yet. Do not infer a stronger const guarantee than the imported declaration provides. The explicit Ara `[*c]const T` spelling and C ABI still have separate semantics. |

Use `std.mem.cstr` for `stringPtr`, `bufPtr`, `constBufPtr`, length, and
argv-style helpers. A `export(.c)` function can be passed as a C callback;
only capture-less functions cross that boundary today. C variadics use
`c.va_list` and the target ABI. C import/export is classified by the registry
with `test-e2e` and `test-abi-oracle` named; the [C guide](/docs/guide/c-interop)
contains the full coercion and aggregate tables.

C++ is a narrower, preview boundary. There is no general C++ frontend. Use a
generated or hand-written `extern "C"` shim and Ara bindings, or import a
header already inside the restricted C-compatible subset. The bindgen-cxx
slice covers curated opaque classes, free functions/overloads, enums, POD
structs, and explicitly instantiated class-template methods; operators,
default arguments, variadics, broad STL use, and other C++ semantics require
a shim. The `.hpp` route is host-only, and MSVC/Windows C++ ABI validation is
not claimed. See [C++ interoperability](/docs/guide/cpp-interop) and the C++
entry in [`capabilities.json`](../capabilities.json).

## 13. Standard-library and runtime map

The standard library is explicit about ownership and capabilities. The
[standard-library API index](/docs/api/std) is the symbol-level reference; the
following is the current logical-path map, grouped to keep the overview useful
without copying every API page.

### Current logical paths

- **Root and aggregate roots:** `std` (`src/lib.ara`), `std.str`, `std.fmt`,
  `std.debug`.
- **Memory:** `std.mem`, `std.mem.mem`, `std.mem.alloc`,
  `std.mem.alloc_api`, `std.mem.page`, `std.mem.page_posix`,
  `std.mem.page_win32`, `std.mem.page_static`, `std.mem.large_cache`,
  `std.mem.slab`, `std.mem.smp`, `std.mem.buffer_first`, `std.mem.safe`,
  `std.mem.pool`, `std.mem.c_allocator`, `std.mem.arena`, `std.mem.brk`,
  `std.mem.heap`, `std.mem.bytes`, `std.mem.cstr`, `std.mem.endian`,
  `std.mem.c`.
- **Collections:** `std.collections`, `std.collections.array_list`,
  `std.collections.hash_map`, `std.collections.array_hash_map`,
  `std.collections.bit_set`, `std.collections.deque`,
  `std.collections.ring_buffer`, `std.collections.priority_queue`,
  `std.collections.iter`, `std.collections.slice`, `std.collections.cmp`,
  `std.collections.option`, `std.collections.hash_set`, and
  `std.collections.linked_list`.
- **Text:** `std.text`, `std.text.fmt`, `std.text.render`,
  `std.text.template`, `std.text.secret`, `std.text.str`,
  `std.text.string`, `std.text.strconv`, `std.text.unicode`, `std.text.mime`,
  and `std.text.regexp`.
- **I/O, filesystem, and OS:** `std.io`, `std.io.io`, `std.io.bufio`,
  `std.fs`, `std.fs.fs`, `std.fs.path`, `std.os`, `std.os.environment`,
  `std.os.tty`, `std.os.process_spawn`, `std.os.signal`, and `std.os.dl`.
- **Concurrency and synchronization:** `std.sync`, `std.sync.cell`,
  `std.sync.sync`, `std.sync.concurrency`, `std.sync.atomic`, and
  `std.sync.closure`.
- **Time and networking:** `std.time`, `std.time.timer`, `std.time.clock`,
  `std.time.epoch`, `std.time.stopwatch`, `std.time.time`, `std.net`,
  `std.net.ftp`, `std.net.evented`, `std.net.smtp`, `std.net.jsonrpc`,
  `std.net.ip`, `std.net.url`, `std.net.socket`, `std.net.tls`,
  `std.net.http`, `std.net.socks`, `std.net.uv`, `std.net.dns`,
  `std.net.http2`, and `std.net.websocket`.
- **Encoding and compression:** `std.encoding`, `std.encoding.cbor`,
  `std.encoding.toml`, `std.encoding.base64`, `std.encoding.base58`,
  `std.encoding.csv`, `std.encoding.leb128`, `std.encoding.html`,
  `std.encoding.toml_float`, `std.encoding.yaml`, `std.encoding.binary`,
  `std.encoding.base32`, `std.encoding.xml`, `std.encoding.hex`,
  `std.encoding.json`, `std.compress`, `std.compress.tar`,
  `std.compress.compress`, `std.compress.archive`, and `std.compress.zip`.
- **Hashing, crypto, and randomness:** `std.hash`, `std.hash.crc`,
  `std.hash.xxhash`, `std.hash.adler32`, `std.hash.siphash`,
  `std.hash.murmur`, `std.hash.fnv`, `std.hash.wyhash`, `std.crypto`,
  `std.crypto.random`, `std.crypto.uuid`, `std.crypto.curve25519`,
  `std.crypto.hash`, `std.crypto.crypto`, `std.rand`, `std.rand.xoshiro`,
  and `std.rand.rand`.
- **Other library roots:** `std.math`, `std.math.vec`, `std.math.complex`,
  `std.math.fractions`, `std.math.big`, `std.log`, `std.log.log`,
  `std.log.syslog`, `std.testing`, `std.testing.testing`,
  `std.testing.bench`, `std.meta`, `std.meta.semver`, `std.meta.lex`,
  `std.meta.enums`, `std.meta.flag`, `std.meta.build`, `std.cli`,
  `std.cli.cli`, `std.readline`, `std.readline.readline`, `std.datatypes`,
  `std.datatypes.bstree`, `std.datatypes.fsm`, `std.datatypes.quadtree`,
  `std.datatypes.heap`, `std.datatypes.bloom_filter`, `std.eventbus`,
  `std.eventbus.eventbus`, `std.pool`, and `std.pool.pool`.

A domain root such as `std.mem` re-exports members, but use the direct leaf
path for precise source imports unless the API page explicitly demonstrates a
supported qualified form.

### Resource and capability APIs that matter

- **Allocator:** `std.mem.alloc.Allocator` provides `alloc`, `alignedAlloc`,
  `free`, `alignedFree`, `rawAlloc`, `rawRealloc`, and `rawFree`. The shipped
  general-purpose implementation is `SmpAllocator`; `ArenaAllocator`,
  `FixedBufferAllocator`, `U64Pool`, `SafeAllocator`, and
  `SafeAllocatorShared` are also real APIs. Library code should take an
  explicit `*const dyn Allocator` rather than reach for hidden storage.
- **Bytes:** `std.mem.bytes.BytesBuilder` owns a growable `[]u8`, exposes
  `append*`, `asSlice`, and `toOwnedSlice`; `OwnedBytes` adds automatic drop.
- **Text:** `std.text.string.String`/`CString` are owned resources;
  `StringBuilder` is the incremental text builder; `std.text.str` is the
  byte-oriented helper module.
- **Collections:** `ArrayList(T)`, `HashMap`, `HashSet`, and related types
  have real `append`/`put`/`deinit` or drop-managed ownership APIs. Use the
  exact container page for whether an accessor copies, borrows, or transfers a
  removed element.
- **Host boundaries:** `std.io.io.Console`/`Reader`/`Writer`,
  `std.fs.fs.Fs`/`OsFs`, `std.os.process_spawn.ProcessSpawner`/
  `OsProcessSpawner`, `std.time.clock.Clock`, `std.crypto.random.Random`,
  and `std.os.environment.Environment` are capability interfaces. The
  [capability API](/docs/api) and [standard-library guide](/docs/guide/13-standard-library)
  own method-level detail.
- **Child processes:** use `runtime.process.Command` or
  `std.os.process_spawn.Child`; owned `output.bytes` is freed with the
  allocator that produced it.

### Hosted `process.App` and ambient `context`

The current hosted `runtime.process.App` has **nine public capability fields**:

1. `allocator`
2. `console`
3. `clock`
4. `random`
5. `environment`
6. `fs`
7. `spawner`
8. `io`
9. `logger`

The corresponding ambient accessors are `process.allocator()`,
`process.console()`, `process.clock()`, `process.random()`,
`process.environment()`, `process.fs()`, `process.spawner()`,
`process.io()`, and `process.logger()`. `process.current()` returns the whole
`*const App`. `App` also has concrete OS-backed implementation fields and a
private shutdown-hook table; those are not extra public capability fields.

A complete runnable capability tour is:

```ara
const process = @import("runtime.process");

fn main(app: *process.App) u8 {
    const now = app.clock.monotonicNanos();
    var bytes: [8]u8 = [0];
    app.random.fill(bytes[..]);
    var cwd: [256]u8 = [0];
    if (app.environment.getcwd(cwd[..]) == null) return 1;
    if (now == 0) return 2;
    app.console.print("capabilities ok\n");
    return 0;
}
```

Only the entry point or an equivalent runtime/test harness receives mutable
`*App`. Ordinary hosted functions inherit a hidden read-only `context`; the
accessors read that context, so capability lookup does not require threading
`App` through every signature. A task snapshots its executor/capability context
at spawn time. Reassigning a field from the root `main` changes what later
context reads observe, but does not silently hand arbitrary library code a
mutable root `App`. `process.App` is therefore startup authority, not a
general mutable global.

The hosted runtime is classified as preview by the registry, with
`test-native` and `test-e2e` named for the current host paths. Its complete
symbol list is [runtime/process](/docs/api/runtime/process), not this page.

## 14. Packages, build graphs, and the CLI

`araba.aon` is the only manifest. It is literal data parsed without evaluating
package code; it is not TOML and it has no `c_modules` table. A package may
also have `build.ara`, an ordinary Ara configure program. The current build
surface is typed graph construction (`Build`, modules, C modules, artifacts,
tests, typed paths, options, targets, and steps), followed by a separate make
phase. Configure/build graph nodes and edges retain declaration sites and
cache identity; a build step is never a hidden shell string.

A small build fragment is intentionally a fragment rather than an application:

```ara
const build_api = @import("std.meta.build");
const Build = build_api.Build;

pub fn build(b: *Build) anyerror!void {
    const root = try b.addModule(.{
        .name = "$root",
        .root = b.path("src/main.ara"),
    });
    _ = try b.addExecutable(.{
        .name = "app",
        .root_module = root,
    });
}
```

The binding is deliberately not named `build`; the configure wrapper defines
the `build` function, so use `build_api`/`Build` as above. A package without
`build.ara` uses the conventional typed graph: `src/lib.ara`, `src/main.ara`,
`tests/*.ara`, `examples/*/main.ara`, and `benches/*.ara` in deterministic
order. An explicit `build.ara` replaces conventional synthesis rather than
silently merging two artifact sets.

`araba.lock` is the versioned dependency-resolution record. Normal locked
builds verify the resolved state and never rewrite it; `araba pkg resolve` and
`araba pkg update` are the explicit mutation operations. `--locked` requires
a current lock, `--frozen` also forbids network and mutation, and `--offline`
uses only already-available immutable sources. Package/lock support remains a
registry-classified surface; consult its limitations and gates instead of
calling every package workflow complete.

The useful CLI map is:

- `araba <file.ara> <out>` — compile one source file.
- `araba check [file.ara]` — frontend-only typecheck, or package `check` when
  invoked without a file.
- `araba build [step]` — configure and run a package graph; accepts target,
  profile, `-Dname=value`, lock-mode, graph, and sandbox options.
- `araba test ...` — run in-file test blocks or a package test graph.
- `araba fmt [--check] <file.ara|file.aon>...` — format explicit files.
- `araba doc`, `araba pkg`, `araba cache`, `araba lint`, `araba fuzz`,
  `araba bench`, `araba emit-h`, `araba translate-c`, and `araba dap` — the
  corresponding developer/package/debug surfaces.

[Chapter 17: CLI Reference](/docs/guide/cli-reference) is the canonical,
complete command and global-flag reference. `araba-lsp` is a separate
language-server binary, not an `araba lsp` subcommand.

### `araba fmt` package behavior

`araba fmt` with explicit `.ara` or `.aon` paths formats only those files.
`.ara` uses the source formatter and `.aon` (including `araba.aon`) uses the
literal-data formatter; `--check` reports changed files and exits nonzero
without rewriting.

With no file and no `--check`, `araba fmt` forwards to package mode,
`araba build -C . fmt`. That package step walks the package and formats every
`.ara` and `.aon` file, skipping `.araba-cache` and `out` output directories.
`araba fmt --check` with no files is a usage error; use `araba fmt --check`
with explicit paths (or a package/CI step designed for checking). The
[developer-tools guide](/docs/guide/14-developer-tools#1-cli-commands) and the
`runFmt`/`runPackageFmtStep` implementation own the current behavior.

Package-root `build_graph.json` is a debug/oracle dump, not a manifest or a
build input. The retired package and workspace manifest formats have no
compatibility fallback.

## 15. Profiles, targets, and honest status

A build profile is a default bundle, not a language mode. The four names are
`debug`, `release-safe`, `release-fast`, and `release-small`; independent axes
cover optimization, checked arithmetic, bounds checks, assertions, debug
information, stripping, frame pointers, panic behavior, LTO, section policy,
and sanitizers. `release-safe` is the checked optimized profile;
`release-fast` removes the relevant safety defaults explicitly. The resolved
profile is visible through `@import("builtin")`, `--build-info`, and the
artifact profile record. The [profiles design note](/docs/design/profiles)
describes the current knobs; the registry and release gates remain the status
authority.

`--target=<triple>` selects the machine and ABI. `@import("builtin")` exposes
selected target facts to comptime, and `std.platform` chooses the supported
platform package path. Target-dependent C widths, layout, runtime, linker,
TLS, and platform packages are not inferred from the host.

Do not copy a second target matrix here. Read
[`target-capabilities.json`](../target-capabilities.json) and its generated
[`CAPABILITIES.md`](../CAPABILITIES.md) section for the current host/target
facts. The Windows cross-target boundary is worth calling out because it is
easy to overstate: **Windows x86_64 GNU is an experimental Tier-3 cross
target.** The registry advertises compile-only smoke coverage and pure-Ara/C
compile/link paths, but the hosted runtime is unvalidated and TLS is not
advertised. The hosted Windows app smoke remains parked behind the MinGW/std-fs
boundary; the target is not a claim of native Windows runtime support.

The hosted runtime, provenance, native strings, build, C++ interop, LSP, DAP,
and package surfaces have different registry statuses and named gates. Use
the [release-gate dashboard](/docs/design/release-gates) rather than turning
an example's existence into a stable-status claim.

## Where to go next

- For exact keywords and declaration attributes, use the mechanically checked
  [surface page](/docs/language-reference/surface), not this tour.
- For pointer diagnostics and false-positive repairs, use
  [exclusivity](/docs/language-reference/exclusivity), [memory behavior](/docs/guide/memory),
  and the generated [diagnostics reference](/docs/language-reference/diagnostics).
- For concrete standard-library symbols, use the [API index](/docs/api).
- For build, formatter, LSP, and package details, use
  [developer tools](/docs/guide/14-developer-tools) and
  [package/build design](/docs/design/release-gates#packages-and-build).
- For support claims, start with the registry and [release gates](/docs/design/release-gates).
