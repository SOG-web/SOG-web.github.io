---
title: Memory in Àrà
description: How Ara manages memory without a garbage collector or lifetime annotations — one owner per value, cleanup exactly once, views that cannot outlive what they look into — and how to choose how much checking you want.
sidebar:
  label: Memory, the map
---

<ChapterHeader part="Part II · Memory" minutes={10} status="language.provenance" needs="Structs" needsHref="/docs/guide/structs-and-methods" />

Ara has no garbage collector and no lifetime annotations. Instead the compiler
tracks three facts about every value: **who owns it**, **when it is cleaned up**,
and **which pointers are looking into it**. Get those right and the program
compiles. Get them wrong and you get an error with a code, not a crash at 3 a.m.

This part of the book teaches the whole model, from the default fully checked
code to the escape hatches you reach for in allocators, drivers and C bindings.

<Objectives>
  <li>name the three kinds of value: plain, resource, linear</li>
  <li>read an ownership timeline line by line</li>
  <li>pick the right level of checking for a piece of code</li>
</Objectives>

## Watch a value change hands

`Guard` has a `drop fn`, so it is a **resource**: it has exactly one owner, and
its `drop fn` runs exactly once when that owner goes away. Move the pointer
across the diagram below (or use the arrow keys) to step through the program.

<Trace
  title="move, then drop"
  file="guard.ara"
  code={`fn main() u8 {
    var drops: u8 = 0;
    {
        var g: Guard = .{ .count = &drops };
        var owned = move g;
        owned.count.* += 10;
    }; // owned drops here
    return drops; // 11
}`}
  lanes={[
    { id: "drops", label: "drops", note: "plain u8" },
    { id: "g", label: "g", note: "Guard" },
    { id: "owned", label: "owned", note: "Guard" },
  ]}
  steps={[
    { line: 2, title: "A plain value", note: "drops is a u8. Plain values copy freely and need no cleanup." },
    { line: 4, title: "g owns a Guard", note: "The Guard holds a pointer to drops: a checked view of a live local." },
    { line: 5, title: "move hands it over", note: "owned is now the only owner. g is moved-from; touching it again is error A3021.", tone: "ok" },
    { line: 6, title: "Use through the owner", note: "Writing through owned.count changes drops to 10. Ownership does not change." },
    { line: 7, title: "Scope ends → drop fn runs once", note: "owned goes out of scope, so Guard's drop fn adds 1. g was moved-from, so nothing runs for it.", tone: "drop" },
    { line: 8, title: "Return 11", note: "Exactly one drop happened. The program exits with status 11.", tone: "drop" },
  ]}
  segments={[
    { lane: "drops", from: 0, to: 5, kind: "own" },
    { lane: "g", from: 1, to: 2, kind: "own" },
    { lane: "g", from: 2, to: 4, kind: "moved" },
    { lane: "owned", from: 2, to: 4, kind: "own" },
    { lane: "g", from: 1, to: 2, kind: "view" },
  ]}
  links={[
    { from: "g", to: "owned", at: 2, kind: "move", label: "move" },
    { from: "owned", to: "drops", at: 3, kind: "mut", label: "write" },
  ]}
  marks={[
    { lane: "drops", at: 0, kind: "start" },
    { lane: "g", at: 1, kind: "start" },
    { lane: "owned", at: 4, kind: "drop", label: "drop fn" },
    { lane: "drops", at: 5, kind: "check", label: "11" },
  ]}
/>

Here is the same program in full. Run it and the exit status is the number of
`+= 1`s plus the `+= 10`:

<Program
  file="guard.ara"
  code={`const Guard = struct {
    const Self = @This();

    count: *u8,

    drop fn(self: *Self) void {
        self.count.* += 1;
    }
};

fn main() u8 {
    var drops: u8 = 0;
    {
        var g: Guard = .{ .count = &drops };
        var owned = move g;
        owned.count.* += 10;
    }; // owned drops here
    return drops;
}`}
  output=""
  exit={11}
  note="10 from the write, 1 from the single drop. Never 12: a moved-from value is not dropped."
/>

## Three kinds of value

Every type in Ara is one of three kinds. The kind decides what `=` does and what
must happen before a scope ends.

<Compare>
  <CompareCard title="Plain" tag="copies freely">
    Numbers, points, pointers, slices, plain structs. `const b = a;` copies, and both stay usable. Nothing to clean up.
  </CompareCard>
  <CompareCard title="Resource" tone="violet" tag="moves, drops itself">
    Has a `drop fn`, contains a field that does, or is marked `@(resource)`. Hand it over with `move`; cleanup runs once, when its last owner's scope ends.
  </CompareCard>
  <CompareCard title="Linear" tone="rust" tag="must be used up">
    A `linear struct`. Like a resource, but it may never be silently dropped: every path must consume it, or the build fails with A3047.
  </CompareCard>
</Compare>

The next page, [Plain, resource, linear](/docs/guide/memory/values), takes each in turn.

## Choose how much checking you want

Safety in Ara is not all-or-nothing. It is a dial you set per line, and every
step down the dial is spelled out in the source so a reviewer can find it.

<Compare>
  <CompareCard title="1 · Checked" tone="violet" tag="the default">
    Moves, drops, borrows and pointer provenance are proved at compile time. No runtime cost. This is what you write unless you have a reason not to.
  </CompareCard>
  <CompareCard title="2 · Runtime-checked" tone="teal" tag="when the pattern is dynamic">
    `Cell`, `RefCell` and `SyncRefCell` move one specific check, aliasing, to run time. Lifetimes stay statically checked.
  </CompareCard>
  <CompareCard title="3 · Asserted" tone="gold" tag="you take responsibility">
    Raw pointers (`raw *T`, `[*]T`, `[*c]T`), `trust` blocks, `trust fn` claims, `@forget`, inline `asm`, and C calls. The compiler records your claim instead of proving it.
  </CompareCard>
</Compare>

Two rules hold at every level:

- **`trust` never creates a second owner.** Inside a `trust` block a resource
  still cannot be copied. `trust` vouches for an *address*, not for ownership.
- **Escalation is visible.** Every asserted operation is either a raw type in a
  signature or the word `trust` at the call site. Search for `trust` and you have
  your audit list. Effects make it checkable too: `@effects(pure)` code cannot
  reach a `trust` at all.

<ComingFrom
  rust="Ownership and moves will feel familiar, but there are no lifetime parameters. The compiler infers which owner each view depends on (its provenance) and rejects the program when that owner moves, drops or reallocates while the view is live. `trust` plays the role of `unsafe`, but cannot copy a resource."
  zig="Allocation is just as explicit: you pick an allocator, call `alloc`, and `defer` the `free`. What is new is that the compiler also tracks who owns the result, runs `drop fn` for you, and rejects a pointer that outlives its owner."
  c="Same control over layout and allocation, but cleanup is attached to the type (`drop fn`) and runs exactly once. Use-after-free, double free and returning a pointer into a dead local are compile errors. You can still go raw: it just has to say so."
  cpp="`drop fn` is a destructor, and `move` is an explicit, destructive move: the source is left uninitialized, not in a valid-but-unspecified state, and is not destroyed a second time. There is no implicit copy constructor for resources."
/>

## The pages in this part

| Page | You learn |
| --- | --- |
| [Plain, resource, linear](/docs/guide/memory/values) | the three kinds, `drop fn`, `@(resource)`, `linear struct`, attributes |
| [Moves, drops, parameters](/docs/guide/memory/moves-and-drops) | `move`, `drop`, drop order, partial moves, borrow / `mut` / `move` parameters |
| [Pointers and views](/docs/guide/memory/views) | checked pointers and slices, provenance, loans, why a view cannot escape |
| [The heap and allocators](/docs/guide/memory/heap) | allocators, `defer`/`errdefer`, owning buffers, `@(may_reallocate)`, `@(stable_address)` |
| [Interior mutability](/docs/guide/memory/interior-mutability) | `Cell`, `RefCell`, `SyncRefCell` |
| [Trust and raw pointers](/docs/guide/memory/trust-and-raw) | raw types, `trust fn` claims, `@forget`, `asm`, C pointers, effects |
| [Cookbook](/docs/guide/memory/cookbook) | multi-file patterns: arenas, handles, transactions, C hand-offs |
| [Memory diagnostics](/docs/guide/memory/diagnostics) | every memory error code, what it means, how to fix it |

<QuickCheck
  question="A struct has a `drop fn`. You write `var b = a;`. What happens?"
  options={[
    "`b` gets a copy and both drop at scope end",
    "*Error A3022: a resource cannot be copied implicitly",
    "It compiles, and `a` is moved automatically",
  ]}
  explain="A resource has exactly one owner, so `=` will not duplicate it. Write `var b = move a;` to hand it over."
  hint="Copying would mean two owners, and the `drop fn` would run twice. Ara never moves implicitly either: the fix is to write `move a`."
/>

<Recap>
- Every value is plain, resource, or linear. Only plain values copy.
- A resource has one owner; its `drop fn` runs exactly once.
- Checking is a dial: checked (default), runtime-checked, asserted. Every step down is visible in the source.
</Recap>

<NextUp prev="Structs & methods" prevHref="/docs/guide/structs-and-methods" next="Plain, resource, linear" nextHref="/docs/guide/memory/values" />
