---
title: Language Surface
description: The committed Ara 1.0 lexical surface — keywords, declaration attributes, and the forms the parser accepts.
sidebar:
  label: Surface
  icon: code
  order: 1
---

# Language Surface

This page is the mechanically checked lexical surface of the committed Ara 1.0
language. The keyword set is derived from `compiler/lexer/tokens.zig` and the
attribute set from `compiler/parser/declarations.zig`, and every live spelling
is required to be listed here: adding a keyword or attribute without
documenting it fails the check, and keeping a removed spelling in these tables
also fails. Semantics live in
the [guide](/docs/guide); this page is the surface inventory.

## Syntax and containers

Every file is an implicit compile-time container with ordered members. The
surface forms are:

- `const Name = struct { ... };`, `enum`, `union`, `union(enum)`, `error`,
  `error(Base, ...) { Extra }`, `trait`, and `interface`.
- `open`/`extern`/`packed`/`linear` structs (`linear enum` and `linear union` too), `const Self = @This();` on concrete
  containers, and `impl`/`extend` declarations.
- Literal-only imports: `const m = @import("logical.module");` resolves through
  the package/workspace module map, `const h = @import("header.h");` dispatches
  to the C frontend. There is no `import name;` or `#import`.
- Container literals use `.{ ... }`.

## Syntax diagnostics and recovery

Syntax errors name the grammar expectation instead of reporting only
`unexpected token`. When a closer or separator such as `;`, `)`, `}`, `]`, `,`,
`:`, `=>`, or `=` is missing, the primary span is immediately after the previous
significant token. The token found there is a secondary span, and the diagnostic
carries an insertion fix. Recovery continues at declaration, member, and
statement boundaries; the language server publishes every retained parser
diagnostic in source order from both its fast syntax tier and full compiler tier.

The final syntax has dedicated diagnostics and replacement fixes for common
foreign spellings:

| Rejected spelling | Diagnostic | Accepted spelling |
| --- | --- | --- |
| `[_]i32{ 1, 2, 3 }` | `A2710` | `[1, 2, 3]` |
| `inline for (...)` | `A2711` | `comptime for (...)` |
| `0...9` in a `switch` pattern | `A2712` | `0..=9` |
| `fn(x: i32) i32 { ... }` as a value | `A2713` | `\|x: i32\| ...` |
| `errdefer x = 1;` | `A2714` | `errdefer { x = 1; };` |

These are hard-cutover diagnostics, not compatibility aliases. Scripts should
branch on the stable code in `--diagnostic-format=json`, not the rendered prose.

## Containers and bindings

`struct`, `enum`, `union`, `error`, `trait`, and `interface` bind named types
or contracts. Traits/interfaces declare methods; `impl` witnesses a contract for
a target type; `extend` adds inherent methods. `dyn` is always explicit at the
erasure site (`*const dyn Drawable`). Re-exports spell the binding `pub`.

A `const`/`var` declaration at statement position binds either one name or one
irrefutable `{ ... }` pattern (OLA-2796, the single destructuring syntax in
declaration, parameter, `switch`-arm, and loop-capture positions). Struct
entries are named, order-independent shorthand/rename/nested entries
(`const { x, y: height, .. } = pos;`); tuple and fixed-size-array entries are
positional with `_` to skip a position (`const { first, _, third } = value;`).
Omitting struct fields requires a trailing `..`. Mutability belongs to the
binding: `var { a, b }` binds both mutable, and a lone `var` entry binds just
that name. Function declarations are `fn name(params) Ret { body }`, with the
optional equivalent binding spelling `const name = (params) Ret { body }`;
`araba fmt` canonicalizes the binding spelling to `fn`. The pattern form is
statement-position only — an ordinary single-name binding is allowed at module
scope, a `{ ... }` pattern there is a parse error.

## Tuples and multi-value returns

Tuple types are the pack types of RFC 0023: `()` is the empty pack, `(T,)` the
one-element pack (`(T)` remains a grouping), `(T, U, …)` the multi-element pack,
and packs nest. A pack is a runtime value usable in parameter, return, binding,
and literal position, and it is indexed positionally (`value.0`, `value.1`).
`reflect.len`/`reflect.elem_type` remain the compile-time queries over a pack
type.

A function whose result type is a pack returns one tuple expression. Both
spellings are accepted and are the same semantics: `return (a, b);` and the
unpunctuated `return a, b;` (RFC 0028) each build one `tuple_literal`, so the
spelling is a source-level property only — no semantic phase reads it, and
`araba fmt` preserves what the author wrote. Pack arity is a compile-time fact: a
`return` list whose length or element types do not match the declared pack is
`A3009`, and a `{ ... }` binder pattern is rejected the same way when its
initializer is not a pack type or when its names do not match the pack's element
count.

The unpunctuated list is a statement-position form. A `return` appearing as a
sub-expression (the tail of `catch`, `orelse`, or an argument list) still ends at
the comma, because there the comma belongs to the enclosing construct.

## Generics and constraints

Static generics use inline binders (`T: Constraint`, `T: A + B`, `T: type`).
Generic types are `fn Name(comptime T: type, ...) type` factories applied as
`Name(args)`; arguments bind positionally and unbound compile-time parameters
are inferred. Constraint values are `type<A, B>` and angle-bracket generic
application stays rejected. Runtime erasure is never implied by a bound. The
first binder occurrence introduces the name; rebinding it in the same
declaration (`A3062`) or shadowing a visible type name (`A3063`) is an error.

## Control flow

One exhaustive `switch (value) { ... }` replaces `match`; loops use
`for (items) |item|` and `while (...) |capture|`; breaks/continues may carry a
label and value; value blocks are labeled `label: { ... break :label value; }`
and must not fall through when the block's result type is non-void. An `if`
may omit braces around a single-statement body (`if (c) x = t2 - t1;`), with
no `;` before `else`.
`defer`/`errdefer` run scope cleanup.
Exclusive slice ranges allow a start at the array length, producing an empty
view when the end equals that length (including `[0..]` on a zero-length array).
Inclusive end bounds must remain strictly below the array length.

## Compile-time evaluation

`comptime` selects compile-time evaluation; `comptime if` prunes the untaken
branch before name/import/type resolution (including when the condition is a
call to a trivial predicate whose body is a single comptime-known `return`);
`type` is a first-class constraint value. `comptime for` iterates a compile-time
iterable, including a comptime string and the reflection descriptor slices.
Only the iterable and iteration bindings are inherently compile-time known;
the unrolled body retains its enclosing evaluation context, so a runtime body
may call runtime functions and bind runtime values. Explicit `comptime` forms
within it still require compile-time evaluation.
`@import("builtin")` exposes the selected target and build policy. `comptime if`
is statement-position only — not a container-scope conditional declaration.

Reflection and value-to-tag forms: `@sizeOf`, `@alignOf`, `@offsetOf(T, "field")`,
`@typeName`, `@TypeOf(expr)`, `reflect.kind`/`name`/`signed`/
`bits`/`byte_slice`/`field_count`/`fields`/`enum_cases`/`union_cases`,
`reflect.implements(T, Contract)` (a foldable `bool` witness query),
`reflect.is_secret(T)` (a foldable `bool` query reporting whether `T`
is a `@(secret)` type), `reflect.len(T)` (a tuple type's element count,
foldable to `usize`; a comptime error `A3064` for any non-tuple type),
`reflect.elem_type(T, i)` (the concrete element `type` of a tuple type at a
compile-time known index `i`; `A3064` for a non-tuple type or out-of-range
index), `@activeTag`/`@tagName`/`@payload`, `@validateTemplate(tpl, Args)` for a
compile-time template/argument check, and `@renderStaticTemplate(tpl)` which folds a
dynamic-free (placeholder-less) template to a rodata `[]const u8` constant.
Each `reflect.fields(T)` descriptor exposes an `is_secret` `bool` member, so a field
declared `@(secret)` inside a struct redacts in place at the formatting boundary while
its siblings keep their default rendering. Tuple types carry no `reflect.fields`
descriptors — an element type is a comptime-only value and the descriptor slice is a
runtime object — so `reflect.len`/`reflect.elem_type` are the tuple counterparts of
`reflect.field_count`/`reflect.fields`, and both fold inside `comptime if` and
`comptime for (0..reflect.len(T))`.
The accepted `@builtin` inventory is documented in `compiler/builtins.md`
(`@prefetch`, the cache hint of RFC 0024 §4, is specified in
[builtins/prefetch](/docs/language-reference/builtins/prefetch); `@branchHint`,
RFC 0024 §5, in [builtins/branchhint](/docs/language-reference/builtins/branchhint);
`@volatileLoad`/`@volatileStore`, RFC 0024 §6, in
[builtins/volatile](/docs/language-reference/builtins/volatile);
`@comptimeBudget(.{ ... })`, the per-evaluation budget raise of the
RFC 0007 OLA-1744 amendment, in
[builtins/comptimebudget](/docs/language-reference/builtins/comptimebudget)).

## Keywords

Every reserved keyword the lexer accepts. The first column is the exact
spelling, compared with `compiler/lexer/tokens.zig`.

| Keyword | Category | Meaning |
| --- | --- | --- |
| `fn` | declaration | Function or type-factory declaration |
| `pub` | visibility | Public/re-exported binding |
| `as` | expression | `as` coercion between types |
| `struct` | declaration | Named struct / record type |
| `extern` | modifier | Externally laid-out struct |
| `switch` | control flow | Exhaustive selection over a value |
| `enum` | declaration | Enumerated type |
| `union` | declaration | Tagged (`union(enum)`) or raw union |
| `error` | declaration | Error-set declaration |
| `where` | declaration | Static contract / refinement predicate |
| `refine` | declaration | Named refinement container with a fallible validator (RFC 0029) |
| `return` | control flow | Return from a function |
| `const` | declaration | Immutable binding or constant |
| `var` | declaration | Mutable binding |
| `if` | control flow | Conditional (statement or expression) |
| `else` | control flow | Fallback branch |
| `guard` | control flow | Early-exit predicate |
| `select` | control flow | Select over ready operations |
| `while` | control flow | Conditional loop |
| `loop` | control flow | Unconditional loop |
| `break` | control flow | Exit a loop or labeled block |
| `continue` | control flow | Next loop iteration |
| `true` | expression | Boolean literal |
| `false` | expression | Boolean literal |
| `null` | expression | Optional/null literal |
| `orelse` | expression | Optional fallback |
| `and` | expression | Logical conjunction |
| `or` | expression | Logical disjunction |
| `try` | expression | Propagate an error union |
| `catch` | expression | Handle an error union |
| `defer` | cleanup | Run at scope exit |
| `errdefer` | cleanup | Run at scope exit on error |
| `move` | ownership | Move a value; the only owning parameter form |
| `mut` | ownership | Mutable borrow |
| `drop` | ownership | Drop a value |
| `forget` | ownership | Steal a value, suppressing drop |
| `asm` | expression | Inline assembly |
| `trait` | declaration | Static contract |
| `interface` | declaration | Dynamic contract |
| `impl` | declaration | Contract implementation |
| `for` | control flow | Iteration loop |
| `type` | declaration | Compile-time type value |
| `extend` | declaration | Inherent extension methods |
| `dyn` | modifier | Explicit dynamic erasure |
| `open` | modifier | Extensible struct |
| `linear` | modifier | Must-consume (linear) container: `linear struct`, `linear enum`, `linear union`; also implies `resource` |
| `packed` | modifier | Packed struct layout |
| `virtual` | modifier | Virtual method |
| `override` | modifier | Overriding method |
| `final` | modifier | Non-overridable method |
| `private` | visibility | Module-private binding |
| `trust` | capability | Trusted escape from checked rules |
| `unchecked` | capability | Unchecked low-level operation |
| `test` | declaration | In-file test block |
| `comptime` | modifier | Compile-time evaluation |

## Declaration attributes

`@(name)` attributes accepted on declarations. This table is compared with the
attribute parser. `@effects(...)` is a distinct spelling rather than a `@(name)`
attribute; it is accepted on function declarations and documented in the
[effects reference](effects).

| Attribute | Applies to | Meaning |
| --- | --- | --- |
| `@(resource)` | struct/enum/union | Affine resource; drop runs at scope exit |
| `@(discardable)` | struct/enum/union | Affine resource that may be dropped at statement level |
| `@(stable_address)` | struct/function | Declared storage stability; checked: a storage-less local does not become stable, and an undeclared relocating method of the type is `A3072` |
| `@(secret)` | struct/function/field | Type or field renders `[redacted]` at the formatting boundary |
| `@(sensitive)` | struct/function/field | Sensitive storage; treated as `@(secret)` and volatile-zeroed on drop |
| `@(max_stack)` | function | `@(max_stack(N))` enforces static call-graph stack depth upper bound of `N` bytes (`A3088`) |
| `@(retains(...))` | function | Declares which borrowed parameters a `trust fn` retains past the call (`A3085` / `A3086`) |
| `@(may_reallocate)` | function | Declared element-invalidation effect; the effect is inferred from the body and callers use it, the declaration is required only on `pub` functions of library modules (`A3071`) and across package interface boundaries, and declaring it with an empty inferred effect warns `A3073` |
| `@(resource_interior_escape)` | function | Explicitly opts a function out of the interior-resource escape warning (`A3030`) when its API contract documents and enforces receiver lifetime |
| `@(c_handle(...))` | struct | Resource with a C destructor shim |
| `@(plugin_export)` | interface binding | Emit the plugin descriptor MVP (`PluginApi` + `plugin_descriptor`); requires `version = N` |

## Export ABIs

`export(...)` before a function declaration names who else may call it:

| Form | Applies to | Meaning |
| --- | --- | --- |
| `export(.c)` / `export(.c, name = "sym")` | function, function type | C calling convention and an external symbol (`sym`, else the function name) |
| `export(.lua)` / `export(.lua, name = "g")` | top-level function | The function stays an Ara function and is a global `g` (else its name) in every Lua state `std.lua` creates; its parameters and result must have Lua values (integers, `f64`, `bool`, `[*c]const c_char`, or a `void` result), else **A5032** ([Embedded Lua](/docs/guide/lua#lua-calls-ara-exportlua)) |

## Embedded source blocks

| Form | Applies to | Meaning |
| --- | --- | --- |
| `lua { ... }` | container member (file scope) | Lua source, read with Lua's lexical rules up to the block's closing `}`. Lua's parser checks it at compile time (**A5031**, at the `.ara` line); its annotated functions are members of the file's `lua` namespace, which also re-exports `std.lua`'s `Value`, `LuaError`, `Lua`, `Call`, `c`, and `lastError` ([Embedded Lua](/docs/guide/lua#lua-in-an-ara-file-lua---)) |

`lua` is not a keyword: it starts a block only as `lua {` at file scope, and is an
ordinary name everywhere else.

## Parameter passing modes in function types

A `fn(...)` type carries the same per-parameter passing modes as a parameter
declaration. The mode spelling goes before the parameter type:

| Type position       | Parameter mode   | Callee receives      |
| ------------------- | ---------------- | -------------------- |
| `fn(A) void`        | read-only borrow | a view of the caller |
| `fn(mut A) void`    | exclusive borrow | a writable view      |
| `fn(move A) void`   | move             | ownership of `A`     |

An indirect call through a function value uses that type's modes: a `move`
argument to a `move` parameter is consumed and dropped by the callee's own
parameter scope, while a `move` argument to a borrowing parameter is `A3066`.
Modes participate in the function type's identity, so `fn(move A) void` and
`fn(A) void` are different types and neither silently substitutes for the
other. A C-callconv function type (`export(.c) fn(...)`) has no source modes —
its boundary is the C ABI — so modes are ignored in its identity and at call
sites.

## Names spelled like keywords

`@"name"` is a quoted identifier: the name `name`, even when it is spelled
like a keyword. It is accepted everywhere a name is (declarations, bindings,
fields, parameters, references, and members), and it denotes the same
declaration as the bare spelling would. Its content must be an identifier
(a letter or `_`, then letters, digits, or `_`), on one line.

```ara
const sel = @import("sys/select.h");

pub const Shape = struct {
    @"type": i32,
};

fn wait(fd: c_int, set: *sel.fd_set, timeout: *sel.timeval) c_int {
    return sel.select(fd + 1, set, null, null, timeout);
}
```

After `.`, a member name may also be written bare even when it is a keyword
(`sel.select(…)`, `shape.type`), because no Ara form puts a keyword there. This
is how C functions, globals, and fields whose names are Ara keywords are used:
the C frontend imports them under their C names, unchanged. `araba fmt` writes
a member after `.` bare and every other keyword-spelled name (a declaration,
binding, field, or parameter) in the quoted form.

## Removed surfaces

The pre-cutover named containers, `import name;`/`#import`, `match`, and the old
loop binders were removed by the Ara 1.0 hard cutover. They are not keywords,
are not accepted by the parser, and are not compatibility aliases; the check
fails if any of them reappears in the tables above.


## Ambient `context`

Hosted programs that include `runtime.process` expose an implicit read-only
`context: *const App` binding inside functions that reach for `context` (for
example `context.allocator`, `context.console`, `context.clock`, `context.io`)
or transitively call functions that do. `fn main(app: *process.App)` receives
the mutable startup bundle directly while also binding `context`. See
[Ambient Context](/docs/language-reference/ambient-context) for propagation,
`Io.async`/`Io.concurrent` snapshotting, and C/thread `A3051` restrictions.


## Test declaration roots

A `test` declaration belongs to the selected source container. Tests in imported
containers are not ordinary executable body roots. Their test-only private
namespace imports and nested imports do not widen production loading. An import
used by a production declaration remains required. Selecting a file with
`araba test`, or as a declared package test artifact, checks its test bodies.
Declaration headers and coherence resolution for loaded production modules
remain unchanged.

## Imported function bodies

Loaded modules retain declaration headers for resolution, type checking and
coherence. Imported ordinary free-function bodies are selected through resolved
declaration references and their transitive dependencies. Root-module functions,
methods, drops, C exports, generic instances and compile-time type builders are
conservative body roots, alongside backend runtime hooks. Function-local module
imports participate in the closure. Prerequisite generic expansion and
type/header validation remain conservative. Required bodies retain provenance
and effect checking.
An error solely inside an unreached imported ordinary function body is deferred
until that body is required; selecting its file as the root checks it.
