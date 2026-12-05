---
title: Moves, drops, parameters
description: "How ownership moves in Ara: the move keyword, when drop fn runs and in what order, partial moves, and the three parameter modes (borrow, mut, move) that decide who owns a value during a call."
sidebar:
  label: Moves, drops, parameters
---

<ChapterHeader part="Part II · Memory" minutes={15} status="language.provenance" needs="Plain, resource, linear" needsHref="/docs/guide/memory/values" />

A resource has exactly one owner, and its cleanup runs exactly once. This page
is about the moments ownership changes hands, and the moment it ends.

<Objectives>
  <li>predict the exact order in which `drop fn`s run</li>
  <li>move a single field out of a struct, and put it back</li>
  <li>choose between a borrow, a `mut` borrow and a `move` parameter</li>
  <li>read the drop count of any call from its signature alone</li>
</Objectives>

Every example on this page uses the same small resource. Its `drop fn` appends
its `id` to a running number, so the program's exit status spells out the order
in which things were dropped:

```ara
const Tag = struct {
    const Self = @This();

    id: u8,
    log: *u8,

    drop fn(self: *Self) void {
        self.log.* = self.log.* * 10 + self.id;
    }
};
```

## `move` hands over ownership

`move place` takes the value out of `place`. The destination becomes the owner
and inherits the duty to drop it; `place` is left uninitialized.

<CompilerSays
  file="after.ara"
  code={`fn main() u8 {
    var log: u8 = 0;
    var a: Tag = .{ .id = 1, .log = &log };
    var b = move a;
    _ = b.id;
    return a.id;
}`}
  mark={6}
  error="A3021"
  message="value was moved or dropped"
  help="reinitialize the binding before using it again"
  at="after.ara:6:12"
/>

A moved-from `var` is not dead forever. Assign a new value and it is an owner
again, with its own drop:

<Program
  file="reinit.ara"
  code={`fn main() u8 {
    var log: u8 = 0;
    {
        var a: Tag = .{ .id = 1, .log = &log };
        var b = move a;
        a = .{ .id = 4, .log = &log }; // a owns a new Tag
        _ = b.id;
    }; // b (id 1) drops, then a (id 4)
    return log;
}`}
  output=""
  exit={14}
  note="The Tag declaration is the one at the top of the page."
/>

## When drops run, and in what order

<Trace
  title="explicit drop, then reverse order"
  file="order.ara"
  code={`fn main() u8 {
    var log: u8 = 0;
    {
        var one: Tag = .{ .id = 1, .log = &log };
        var two: Tag = .{ .id = 2, .log = &log };
        var three: Tag = .{ .id = 3, .log = &log };
        drop two; // runs now
        _ = one.id;
        _ = three.id;
    }; // then three, then one
    return log;
}`}
  lanes={[
    { id: "one", label: "one", note: "Tag 1" },
    { id: "two", label: "two", note: "Tag 2" },
    { id: "three", label: "three", note: "Tag 3" },
    { id: "log", label: "log", note: "u8" },
  ]}
  steps={[
    { line: 4, title: "First owner", note: "one is declared first, so it will be dropped last." },
    { line: 5, title: "Second owner", note: "two now owns a Tag too." },
    { line: 6, title: "Third owner", note: "Three live resources in this block." },
    { line: 7, title: "drop runs cleanup now", note: "drop two runs its drop fn immediately (log = 2) and marks two as dropped, so the block end skips it.", tone: "drop" },
    { line: 10, title: "Block ends: newest first", note: "Scope-end drops run in reverse declaration order. three goes first: log = 23.", tone: "drop" },
    { line: 10, title: "…then one", note: "one was declared first, so it is dropped last: log = 231.", tone: "drop" },
    { line: 11, title: "The order, in the exit status", note: "231 reads as: two, three, one. Every Tag dropped exactly once." },
  ]}
  segments={[
    { lane: "one", from: 0, to: 5, kind: "own" },
    { lane: "two", from: 1, to: 3, kind: "own" },
    { lane: "three", from: 2, to: 4, kind: "own" },
    { lane: "log", from: 0, to: 6, kind: "own" },
  ]}
  links={[
    { from: "two", to: "log", at: 3, kind: "mut", label: "2" },
    { from: "three", to: "log", at: 4, kind: "mut", label: "23" },
    { from: "one", to: "log", at: 5, kind: "mut", label: "231" },
  ]}
  marks={[
    { lane: "one", at: 0, kind: "start" },
    { lane: "two", at: 1, kind: "start" },
    { lane: "three", at: 2, kind: "start" },
    { lane: "two", at: 3, kind: "drop", label: "drop two" },
    { lane: "three", at: 4, kind: "drop", label: "scope end" },
    { lane: "one", at: 5, kind: "drop", label: "scope end" },
    { lane: "log", at: 6, kind: "check", label: "231" },
  ]}
/>

<Program
  file="order.ara"
  code={`fn main() u8 {
    var log: u8 = 0;
    {
        var one: Tag = .{ .id = 1, .log = &log };
        var two: Tag = .{ .id = 2, .log = &log };
        var three: Tag = .{ .id = 3, .log = &log };
        drop two; // runs now
        _ = one.id;
        _ = three.id;
    }; // then three, then one
    return log;
}`}
  output=""
  exit={231}
/>

The rules:

| Event | What runs |
| --- | --- |
| `drop x;` | `x`'s cleanup, immediately. `x` is then treated as moved. |
| the end of a scope | cleanup for every resource still owned in that scope, newest first |
| `move x` into a binding, parameter or return | nothing now: the destination drops it later |
| a moved-from binding reaches scope end | nothing |
| `trust { @forget(x) };` | nothing, ever: cleanup is suppressed ([Trust and raw](/docs/guide/memory/trust-and-raw)) |
| a struct is dropped | its own `drop fn` (if any), then each resource field once |

### A move on only one path

When a value is moved on one branch and not the other, the compiler cannot know
at compile time whether to drop it at the end of the scope. It keeps a hidden
one-bit **drop flag** and checks it at run time. The value is still dropped
exactly once:

<Program
  file="cond.ara"
  code={`fn keep(t: move Tag) void {
    _ = t.id; // t drops here when keep returns
}

fn run(log: *u8, give: bool) void {
    var t: Tag = .{ .id = 7, .log = log };
    if (give) {
        keep(move t);
    }
} // t drops here only if it was not given away

fn main() u8 {
    var log: u8 = 0;
    run(&log, true);
    run(&log, false);
    return log;
}`}
  output=""
  exit={77}
  note="One 7 from each call: once inside keep, once at the end of run."
/>

A linear value gets no drop flag: being consumed on only one path is error
A3048, as shown in [Plain, resource, linear](/docs/guide/memory/values#what-the-compiler-checks).

## Partial moves

A resource struct without a `drop fn` of its own can give up one field at a
time. The moved field becomes uninitialized, its siblings stay usable, and the
end of the scope drops only what is still there:

<Program
  file="partial.ara"
  code={`const Pair = struct {
    left: Tag,
    right: Tag,
};

fn main() u8 {
    var log: u8 = 0;
    {
        var pair: Pair = .{
            .left = .{ .id = 1, .log = &log },
            .right = .{ .id = 2, .log = &log },
        };
        var left = move pair.left; // pair.right is still usable
        _ = pair.right.id;
        _ = left.id;
    }; // left drops (1), then pair drops only .right (2)
    return log;
}`}
  output=""
  exit={12}
/>

| You try | Result |
| --- | --- |
| read or borrow a sibling field (`pair.right.id`) | fine |
| read the moved field (`pair.left.id`) | A3021 |
| move or use the whole struct (`move pair`) | A3021 "cannot use aggregate after a field was moved" |
| assign the field again (`pair.left = …`) | fine: the whole struct is usable again |
| move a field out of a type that has its own `drop fn` | **A3060**: its `drop fn` expects a complete `Self` |
| move an array element by a runtime index (`move tags[i]`) | **A3061**: use a compile-time index or move the whole array |

Tuple elements and compile-time array indexes work the same way as fields. If
two branches leave different fields moved, repair the struct (assign the missing
fields) before using it whole or letting it go out of scope.

<CompilerSays
  file="partial_drop.ara"
  code={`const Pair = struct {
    const Self = @This();

    left: Tag,
    right: Tag,

    drop fn(self: *Self) void {}
};

fn main() u8 {
    var log: u8 = 0;
    var pair: Pair = .{
        .left = .{ .id = 1, .log = &log },
        .right = .{ .id = 2, .log = &log },
    };
    var left = move pair.left;
    _ = left.id;
    return 0;
}`}
  mark={16}
  at="partial_drop.ara:16:16"
  error="A3060"
  message="cannot move a field out of a type with a custom drop fn"
  help="move the whole value, destructure all fields, or add a type-defined extraction that leaves Self valid"
/>

## Parameters: who owns the value during a call

There is no "pass by value" for a parameter in Ara. A parameter is one of three
modes, and the call site has to say the same thing as the signature:

| Mode | Signature | Call | The callee may | Afterwards, the caller |
| --- | --- | --- | --- | --- |
| read-only borrow | `fn peek(t: Tag)` | `peek(t)` | read | still owns `t`, unchanged |
| exclusive borrow | `fn rename(t: mut Tag, …)` | `rename(mut t, …)` | read and write | still owns `t`, sees the writes |
| owning | `fn consume(t: move Tag)` | `consume(move t)` | do anything, including drop or pass on | has a moved-from `t` |

<Trace
  title="borrow, mut borrow, move"
  file="modes.ara"
  code={`fn main() u8 {
    var log: u8 = 0;
    var t: Tag = .{ .id = 1, .log = &log };
    _ = peek(t);       // read-only borrow
    rename(mut t, 4);  // exclusive borrow
    consume(move t);   // ownership moves
    return log;
}`}
  lanes={[
    { id: "t", label: "t", note: "main's Tag" },
    { id: "param", label: "param", note: "the callee's t" },
    { id: "log", label: "log", note: "u8" },
  ]}
  steps={[
    { line: 3, title: "main owns a Tag", note: "t is the only owner." },
    { line: 4, title: "peek borrows it", note: "An unmarked parameter is a read-only view of main's storage. No copy is made, and nothing is dropped when peek returns." },
    { line: 5, title: "rename borrows it exclusively", note: "mut t lends the value for writing. For the length of the call nobody else may touch t. The new id (4) is visible to main afterwards." },
    { line: 6, title: "consume takes ownership", note: "move t transfers the Tag. main's t is now moved-from; consume is the owner.", tone: "ok" },
    { line: 6, title: "The owner's scope ends inside consume", note: "consume returns, its parameter goes out of scope, and the drop fn runs: log = 4.", tone: "drop" },
    { line: 7, title: "One drop, in the callee", note: "main's t was moved-from, so main drops nothing.", tone: "drop" },
  ]}
  segments={[
    { lane: "t", from: 0, to: 3, kind: "own" },
    { lane: "t", from: 3, to: 5, kind: "moved" },
    { lane: "param", from: 0.75, to: 1.25, kind: "view" },
    { lane: "param", from: 1.75, to: 2.25, kind: "mut" },
    { lane: "param", from: 3, to: 4, kind: "own" },
    { lane: "log", from: 0, to: 5, kind: "own" },
  ]}
  links={[
    { from: "t", to: "param", at: 1, kind: "borrow", label: "borrow" },
    { from: "t", to: "param", at: 2, kind: "mut", label: "mut" },
    { from: "t", to: "param", at: 3, kind: "move", label: "move" },
  ]}
  marks={[
    { lane: "t", at: 0, kind: "start" },
    { lane: "param", at: 4, kind: "drop", label: "drop fn" },
    { lane: "log", at: 5, kind: "check", label: "4" },
  ]}
/>

<Program
  file="modes.ara"
  code={`fn peek(t: Tag) u8 {
    return t.id; // read-only borrow
}

fn rename(t: mut Tag, id: u8) void {
    t.id = id; // exclusive borrow: the caller sees this
}

fn consume(t: move Tag) void {
    _ = t.id; // owner: t drops when this function returns
}

fn main() u8 {
    var log: u8 = 0;
    var t: Tag = .{ .id = 1, .log = &log };
    _ = peek(t);       // t still owned here
    rename(mut t, 4);  // t.id is now 4
    consume(move t);   // drops inside consume: log = 4
    return log;
}`}
  output=""
  exit={4}
/>

An unmarked parameter of a resource type looks like it takes the value, but it
takes a *view* of your storage. Under the hood the callee receives a
`*const Tag`. That is why `peek(t)` is legal for a resource that cannot be copied.

### Reading drop counts off the signature

Because the mode is in the signature, you can tell where a value is dropped
without reading the callee's body:

| Call | Dropped during the call? | Who drops it |
| --- | --- | --- |
| `peek(t)`, `fn peek(t: Tag)` | no | the caller, at the end of its scope |
| `rename(mut t, 4)`, `fn rename(t: mut Tag, …)` | no | the caller |
| `consume(move t)`, `fn consume(t: move Tag)` | yes, when `consume` returns | `consume` |
| `forward(move t)`, which passes it on with `move` | yes, in the innermost owner | the last function it was moved into |
| `give(move t)`, `fn give(t: move Tag) Tag`, which returns it | no | whoever receives the returned value |

### Mode mistakes

The call site and the signature must agree. When they don't, the error names
the ownership fact rather than the spelling:

| You write | Signature | Error |
| --- | --- | --- |
| `consume(t)` | `t: move Tag` | **A3022**: the parameter owns, so a bare argument would be a copy |
| `peek(move t)` | `t: Tag` | **A3066**: a borrowing parameter cannot take ownership |
| `bump(p)` for a plain `Point` | `p: mut Point` | **A3009**: passing mode does not match (no ownership is at stake) |

<CompilerSays
  file="m3066.ara"
  code={`fn peek(t: Tag) u8 {
    return t.id;
}

fn main() u8 {
    var log: u8 = 0;
    var t: Tag = .{ .id = 1, .log = &log };
    return peek(move t);
}`}
  mark={8}
  error="A3066"
  message="a `move` argument cannot be transferred to a parameter that borrows; only a `move` parameter can own a drop-carrying value"
  help="declare the parameter `move` to take ownership of the value (the callee then drops it when its scope ends), or drop the `move` at the call site to pass a read-only borrow instead"
  at="m3066.ara:8:17"
/>

A `mut` borrow is exclusive for the length of the call: you cannot pass the same
value twice as `mut`, or as `mut` and a read borrow, in one call. Two read-only
borrows of the same value are fine: `distance(p, p)`.

### Modes are part of a function's type

A function value carries its parameter modes, so a callback or task can own what
it is given:

<Program
  file="fnmode.ara"
  code={`fn take(t: move Tag) void {
    _ = t.id;
}

fn give(t: move Tag) Tag {
    return move t; // ownership goes back to the caller
}

fn main() u8 {
    var log: u8 = 0;
    const sink: fn(move Tag) void = take;

    var a: Tag = .{ .id = 1, .log = &log };
    sink(move a); // dropped inside take: log = 1

    var b: Tag = .{ .id = 2, .log = &log };
    var back = give(move b); // returned, not dropped
    back.id = 3;
    return log; // still 1; back drops after this value is computed
}`}
  output=""
  exit={1}
/>

`fn(move Tag) void` and `fn(Tag) void` are different types. Assigning `take` to
a `fn(Tag) void` is A3009: a function that would drop its argument cannot stand
in for one that only borrows. Functions with the C calling convention
(`export(.c) fn(...)`) have no modes; their boundary is the C ABI.

<ComingFrom
  rust="Moves are explicit: there is no implicit move on `let b = a;` or on a call. An unmarked parameter is like `&T`, `mut` is like `&mut T`, and `move` is taking `T` by value, but you never write lifetimes and never write `&` at the call site."
  zig="Zig passes parameters by value and leaves aliasing to you. In Ara a parameter is always a borrow unless it says `move`, and a `mut` borrow is guaranteed exclusive for the call."
  c="Every parameter is effectively `const T *` unless marked `mut` (a non-aliased `T *`) or `move` (a transfer of the obligation to free). The call site repeats the mode, so ownership transfers are visible where they happen."
  cpp="An unmarked parameter is `const T&`, `mut` is `T&` with a no-alias guarantee, and `move` is `T&&` that actually moves: the source is not left valid, and its destructor does not run."
/>

<QuickCheck
  question="`fn log_it(e: Event) void` and `Event` has a `drop fn`. After `log_it(ev);` returns, how many times has `ev` been dropped?"
  options={[
    "Once, inside log_it",
    "*Zero: an unmarked parameter only borrows, so ev is still owned by the caller",
    "It does not compile: a resource cannot be passed without move",
  ]}
  explain="An unmarked parameter is a read-only view of the caller's value. Nothing changes hands, so nothing is dropped. ev drops once, at the end of the caller's scope."
  hint="Look at the signature: there is no `move`."
/>

<Recap>
- `move x` transfers ownership; using `x` afterwards is A3021 until you assign it again.
- `drop x;` cleans up now. Scope ends clean up newest-first. Each value drops exactly once.
- Partial moves are allowed for structs without their own `drop fn` (else A3060), and not by runtime index (A3061).
- Unmarked parameters borrow, `mut` borrows exclusively, `move` owns. The call site repeats the mode.
- A3022 copies into a `move` parameter; A3066 moves into a borrow.
</Recap>

<NextUp prev="Plain, resource, linear" prevHref="/docs/guide/memory/values" next="Pointers and views" nextHref="/docs/guide/memory/views" />
