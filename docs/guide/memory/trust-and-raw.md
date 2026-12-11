---
title: trust and raw pointers
description: "The unchecked side of Ara: raw pointer types, what the compiler stops checking for them, the few operations that need a trust block, and how to hand a raw pointer back to checked code with a trust fn claim."
sidebar:
  label: trust and raw pointers
---

<ChapterHeader part="Part II · Memory" minutes={12} status="language.provenance" needs="Shared mutable state" needsHref="/docs/guide/memory/interior-mutability" />

Everything so far has been *checked*: the compiler proves that a view never
outlives its owner. Low-level code sometimes needs to go further: talk to
hardware at a fixed address, walk a buffer C gave you, or build an allocator.
For that Ara has **raw pointers**, which the compiler does not track. The
rule is simple: you can do almost anything with a raw pointer, but turning it
back into a checked one is a claim you sign with `trust`.

<Objectives>
  <li>name the checked and the raw pointer types</li>
  <li>use pointer builtins without `trust` (and know why wrapping them is an error)</li>
  <li>list the operations that do need `trust`</li>
  <li>adopt a raw pointer as a checked one through a `trust fn`</li>
  <li>keep unchecked code small and easy to audit</li>
</Objectives>

## Two families of pointers

| Checked (tracked by the compiler) | Raw (not tracked) |
| --- | --- |
| `*T`, `*const T`: one value | `[*]T`: many values, no length |
| `[]T`, `[]const T`: slice with a length | `[*c]T`: a C pointer, may be null |
| `?*T`: optional pointer | `raw *T`, `raw []T`: explicitly unproven |

A checked pointer comes with a guarantee: it points at a live value, and the
view rules from [Pointers and views](/docs/guide/memory/views) apply. A raw
pointer carries no guarantee. The compiler will not stop you from reading
past its end or using it after the memory is freed. **That is the deal.**

## Raw pointers are ordinary code

Making, casting and indexing raw pointers needs no special block. The raw
*type* you write already says "unchecked":

<Program
  file="many.ara"
  code={`fn first(values: [*]u8) u8 {
    return values[0];        // no bounds check: [*]T has no length
}

fn main() u8 {
    var value: u8 = 42;
    const many: [*]u8 = &value;  // checked → raw is always allowed
    return first(many);
}`}
  output=""
  exit={42}
/>

The pointer builtins (`@ptrFromInt`, `@intFromPtr`, `@ptrCast`, `@alignCast`)
are ordinary too. Wrapping one in `trust` is not "extra safe": it is an error,
because the raw target type is where the claim belongs:

<CompilerSays
  file="retired.ara"
  code={`fn main() u8 {
    var value: u8 = 42;
    const many: [*]u8 = &value;
    const address = trust { @intFromPtr(many) };
    _ = address;
    return 0;
}`}
  mark={4}
  error="A3028"
  message="pointer manufacture/cast must not use trust"
  at="retired.ara:4:21"
/>

## What needs trust

<Rules>
  <Rule n="R1">Going from checked to raw is always allowed: `*T` → `[*]T`, `[*c]T` or `raw *T`.</Rule>
  <Rule n="R2">Going from raw to checked is never silent. A raw pointer passed where a checked one is expected is **A3036**.</Rule>
  <Rule n="R3">The only way back is a `trust fn` that takes the raw pointer and returns the checked one. Its body is your written claim that the pointer is valid.</Rule>
  <Rule n="R4">Calling a `trust fn` needs a `trust { ... }` block or expression at the call site (**A3028**), so every place that relies on the claim is visible.</Rule>
  <Rule n="R5">`forget(x)`, which skips a value's cleanup, needs `trust` (**A3028**). Inline `asm` needs it too: arbitrary machine code has no type spelling to mark it.</Rule>
</Rules>

R2 in action:

<CompilerSays
  file="raw_to_checked.ara"
  code={`fn takes_checked(p: *u8) void {
    _ = p;
}

fn main() u8 {
    const p: raw *u8 = @ptrFromInt(*u8, 1);
    takes_checked(p);
    return 0;
}`}
  mark={7}
  error="A3036"
  message="raw/unproved pointer cannot silently substitute for a checked pointer"
  at="raw_to_checked.ara:7:19"
/>

## Adopting a raw pointer

Here is the whole round trip: a checked pointer becomes an address, the
address becomes a raw pointer, and a `trust fn` adopts it back.

<Trace
  title="raw → trust fn → checked"
  file="adopt.ara"
  code={`const RawPtr = raw *u8;

trust fn adopt(p: RawPtr) *u8 {
    return p;   // the claim: p points at a live u8
}

fn main() u8 {
    var value: u8 = 41;
    const addr = @intFromPtr(&value);
    const p = @ptrFromInt(RawPtr, addr);
    const checked = trust { adopt(p) };
    checked.* = checked.* + 1;
    return value;
}`}
  lanes={[
    { id: "value", label: "value", note: "u8 (owner)" },
    { id: "addr", label: "addr", note: "usize" },
    { id: "p", label: "p", note: "raw *u8" },
    { id: "checked", label: "checked", note: "*u8" },
  ]}
  steps={[
    { line: 8, title: "An ordinary owner", note: "value lives on the stack." },
    { line: 9, title: "Just a number", note: "@intFromPtr gives the address as a usize. No trust needed: reading an address is harmless." },
    { line: 10, title: "A raw pointer", note: "@ptrFromInt makes a raw *u8. The compiler no longer knows where it points.", tone: "warn" },
    { line: 11, title: "The claim", note: "trust { adopt(p) } is the one audited step: you assert p is valid, and get a checked *u8 back.", tone: "gold" },
    { line: 12, title: "Checked again", note: "From here on, checked is an ordinary *u8." },
    { line: 13, title: "Exit 42", note: "The write went to value." },
  ]}
  segments={[
    { lane: "value", from: 0, to: 5, kind: "own" },
    { lane: "addr", from: 1, to: 2, kind: "own" },
    { lane: "p", from: 2, to: 3, kind: "raw" },
    { lane: "checked", from: 3, to: 4, kind: "mut" },
  ]}
  links={[
    { from: "addr", to: "value", at: 1, kind: "label", label: "address" },
    { from: "p", to: "addr", at: 2, kind: "copy", label: "@ptrFromInt" },
    { from: "checked", to: "p", at: 3, kind: "claim", label: "trust fn" },
    { from: "checked", to: "value", at: 4, kind: "mut", label: "+1" },
  ]}
  marks={[
    { lane: "value", at: 0, kind: "start" },
    { lane: "p", at: 2, kind: "start" },
    { lane: "checked", at: 3, kind: "start" },
    { lane: "value", at: 5, kind: "check", label: "42" },
  ]}
/>

Keep `trust fn`s tiny and give each one a comment saying *why* the pointer is
valid. When something goes wrong, they are the only places to look.

Calling one without `trust` is rejected:

<CompilerSays
  file="trust_call.ara"
  code={`trust fn raw_read(values: [*]u8) u8 {
    return values[0];
}

fn main() u8 {
    var value: u8 = 42;
    const many: [*]u8 = &value;
    return raw_read(many);
}`}
  mark={8}
  error="A3028"
  message="calling a trust fn requires a trust expression or block"
  at="trust_call.ara:8:12"
/>

## Skipping cleanup with forget

`forget(x)` ends `x`'s ownership **without** running its `drop fn`. That is
occasionally right (the memory was handed to C, which will free it) and
otherwise a leak, so it needs `trust`:

<Program
  file="forget.ara"
  code={`const Guard = struct {
    const Self = @This();
    result: *u8,

    drop fn(self: *Self) void {
        self.result.* = self.result.* + 1;
    }
};

fn main() u8 {
    var result: u8 = 0;
    var g = Guard { .result = &result };
    trust { forget(g) };   // drop fn never runs
    return result + 42;    // still 0 + 42
}`}
  output=""
  exit={42}
/>

Without the `trust` block this is **A3028** "forget requires trust".

## Keeping unchecked code honest

- Put raw-pointer code behind a small function with a checked signature.
  Callers then never see `[*]T`.
- Convert at the edge: take the C pointer, check the length, and build a
  slice once (`std.mem.cstr` has helpers like `fromNullTerminated`).
- Search for `trust` to find every claim in a code base. That list should
  stay short.

See [C interop](/docs/guide/c-interop) for the C side and the
[`trust` reference](/docs/language-reference/keywords/trust) for the exact
rules, including the `unchecked` modifier.

<ComingFrom
  rust="Raw pointers are like `*const T`/`*mut T`, but making and dereferencing them is not `unsafe`; only the claim that turns one back into a checked pointer (a `trust fn`, called inside `trust`) is. The audited surface is smaller than a typical `unsafe` block."
  zig="`[*]T` and `[*c]T` behave as in Zig. The new part is the other direction: a raw pointer cannot become a checked `*T` or slice without a `trust fn` claim."
  c="`[*c]T` is your `T *`. Everything you can do in C you can do with it. The checked types are extra: once you adopt a pointer through `trust`, the compiler tracks it for you."
  cpp="Raw pointers stay raw; references and spans are the checked types. Converting from raw to checked is an explicit, greppable `trust` call instead of an implicit `*p`."
/>

<QuickCheck
  question="Which of these needs a `trust` block?"
  options={[
    "`@ptrFromInt([*]u8, addr)`",
    "Indexing a `[*]u8`",
    "*Calling a `trust fn` that turns a `raw *u8` into a `*u8`",
  ]}
  explain="Making, casting and indexing raw pointers is ordinary. Only the claim that a raw pointer is valid, made by calling a trust fn, needs trust (and so does forget)."
  hint="trust marks claims, not raw operations."
/>

<Recap>
- Checked: `*T`, `*const T`, `[]T`, `?*T`. Raw: `[*]T`, `[*c]T`, `raw *T`, `raw []T`.
- Raw pointer operations and pointer builtins are ordinary; wrapping them in `trust` is A3028.
- Raw → checked needs a `trust fn` claim (else A3036), and calling it needs `trust` (else A3028).
- `forget` needs `trust`.
- Keep claims small, commented, and at the edge of your code.
</Recap>

<NextUp prev="Shared mutable state" prevHref="/docs/guide/memory/interior-mutability" next="Memory cookbook" nextHref="/docs/guide/memory/cookbook" />
