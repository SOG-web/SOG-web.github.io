---
title: Pointers and views
description: "How Ara checks pointers and slices without lifetime annotations: a view is live until its last use, and while it is live the owner it points into cannot be moved, dropped, or changed behind its back."
sidebar:
  label: Pointers and views
---

<ChapterHeader part="Part II · Memory" minutes={14} status="language.provenance" needs="Moves, drops, parameters" needsHref="/docs/guide/memory/moves-and-drops" />

A *view* is anything that points into memory someone else owns: a pointer
like `*const T` or `*T`, or a slice like `[]const u8`. Views are how you look
at a value without copying it or taking it over. This page is about the one
promise Ara makes for every checked view: **it never points at memory that has
gone away or changed underneath it.**

<Objectives>
  <li>say exactly when a view starts and stops being *live*</li>
  <li>list what the owner may and may not do while a view is live</li>
  <li>tell a shared view (`*const T`) from an exclusive one (`*T`)</li>
  <li>read which argument a returned view points into from the signature</li>
  <li>fix A3031–A3037 by reordering code instead of adding annotations</li>
</Objectives>

## Owners and views

Every value has one *owner*: the variable (or field, or heap slot) that holds
it. Taking `&x` does not create a second owner. It creates a view that
*borrows* from `x`.

| You write | You get | Through it you can |
| --- | --- | --- |
| `&x` where `x` is `const`, or `const v: *const T = &x` | a **shared** view `*const T` | read |
| `&x` where `x` is `var` | an **exclusive** view `*T` | read and write |
| `items[a..b]`, `items[..]` | a slice view `[]T` / `[]const T` | read (and write, for `[]T`) |

A view is *live* from the line that creates it to the **last line that uses
it**. Not to the end of the block: to its last use. That one rule is what lets
Ara check views without any lifetime annotations.

## A view that ends early

<Trace
  title="a shared view, then a write"
  file="view_ok.ara"
  code={`const Point = struct { x: i32, y: i32 };

fn main() u8 {
    var p = Point { .x = 1, .y = 2 };
    const x: *const i32 = &p.x;
    const seen = x.*;        // last use of x
    p.x = 40;                // fine: x is no longer live
    const total = seen + p.x + p.y - 1;
    return @truncate(u8, total);
}`}
  lanes={[
    { id: "p", label: "p", note: "Point (owner)" },
    { id: "x", label: "x", note: "*const i32" },
  ]}
  steps={[
    { line: 4, title: "p owns the Point", note: "p is the only owner. Nothing points into it yet." },
    { line: 5, title: "A shared view begins", note: "x points into p.x. While x is live, p may be read but not changed.", tone: "teal" },
    { line: 6, title: "Last use of x", note: "This is the last line that mentions x, so x stops being live right here." },
    { line: 7, title: "The write is allowed", note: "No view into p is live any more, so p.x = 40 is accepted." },
    { line: 9, title: "Exit 42", note: "seen (1) + 40 + 2 - 1 = 42." },
  ]}
  segments={[
    { lane: "p", from: 0, to: 4, kind: "own" },
    { lane: "x", from: 1, to: 2, kind: "shared" },
  ]}
  links={[
    { from: "x", to: "p", at: 1, kind: "borrow", label: "&p.x" },
  ]}
  marks={[
    { lane: "p", at: 0, kind: "start" },
    { lane: "x", at: 1, kind: "start" },
    { lane: "x", at: 2, kind: "end", label: "last use" },
    { lane: "p", at: 3, kind: "check", label: "write ok" },
    { lane: "p", at: 4, kind: "check", label: "42" },
  ]}
/>

Swap lines 6 and 7, so the write happens *before* the last read, and the same
program is rejected:

<CompilerSays
  file="view_bad.ara"
  code={`const Point = struct { x: i32, y: i32 };

fn main() u8 {
    var p = Point { .x = 1, .y = 2 };
    const x: *const i32 = &p.x;
    p.x = 3;
    _ = x.*;
    return 0;
}`}
  mark={6}
  error="A3034"
  message="cannot access `p` mutably while `x` still points into it"
  help="end the shared view before mutating the place"
  at="view_bad.ara:6:5"
/>

The fix is almost always to **move the last use earlier**, or the write later.
You never annotate anything.

## What the owner cannot do while a view is live

<Rules>
  <Rule n="R1">While a **shared** view is live, the owner may be read, but not written (**A3034**).</Rule>
  <Rule n="R2">While an **exclusive** view is live, the owner may not be used at all, not even read, except through that view (**A3033**).</Rule>
  <Rule n="R3">While any view is live, the owner may not be moved (**A3031**) or dropped (**A3032**).</Rule>
  <Rule n="R4">While a view into a growable container is live, nothing that may reallocate it (like `append`) may be called (**A3037**).</Rule>
  <Rule n="R5">A view into a local may not outlive that local: it cannot be returned or stored somewhere that lives longer (**A3035**).</Rule>
</Rules>

Here is R3 as an animation. The view is still needed on line 12, but the owner
is dropped on line 11:

<Trace
  title="drop while a view is live"
  file="drop_live.ara"
  code={`const Holder = struct {
    const Self = @This();
    value: u8,
    drop fn(self: *Self) void {}
};

fn main() u8 {
    var file = Holder { .value = 1 };
    const view = &file;
    drop file;
    _ = view.value;
    return 0;
}`}
  lanes={[
    { id: "file", label: "file", note: "Holder (owner)" },
    { id: "view", label: "view", note: "*Holder" },
  ]}
  steps={[
    { line: 8, title: "file owns a Holder", note: "Holder has a drop fn, so dropping it runs cleanup." },
    { line: 9, title: "A view into file", note: "view is used again on line 11, so it is live through lines 9–11.", tone: "teal" },
    { line: 10, title: "Rejected: drop while live", note: "Dropping file here would leave view pointing at cleaned-up memory. A3032.", tone: "bad" },
    { line: 11, title: "The use that keeps view live", note: "Move this line above the drop, or delete it, and the program compiles." },
  ]}
  segments={[
    { lane: "file", from: 0, to: 2, kind: "own" },
    { lane: "view", from: 1, to: 3, kind: "view" },
  ]}
  links={[
    { from: "view", to: "file", at: 1, kind: "borrow", label: "&file" },
  ]}
  marks={[
    { lane: "file", at: 0, kind: "start" },
    { lane: "view", at: 1, kind: "start" },
    { lane: "file", at: 2, kind: "error", label: "A3032" },
    { lane: "view", at: 3, kind: "end", label: "last use" },
  ]}
/>

<CompilerSays
  file="drop_live.ara"
  code={`fn main() u8 {
    var file = Holder { .value = 1 };
    const view = &file;
    drop file;
    _ = view.value;
    return 0;
}`}
  mark={4}
  error="A3032"
  message="cannot drop `file` while `view` still points into it"
  help="end the view before dropping the owner (or stop using the view so last-use shortening can expire the loan)"
  at="drop_live.ara:10:5"
/>

Moving works the same way. `const b = move a;` while `item = &a` is still
needed is **A3031**: "cannot move `a` while `item` still points into it".

## Shared and exclusive

A `*T` view is *exclusive*: while it is live, it is the **only** way to reach
the value. That is what makes writing through it safe. The owner gets its
value back as soon as the view's last use is over:

<Program
  file="exclusive.ara"
  code={`fn main() u8 {
    var count: u8 = 40;
    const c: *u8 = &count;
    c.* = c.* + 2;   // read and write through the exclusive view
    return count;    // c is done, so count is usable again
}`}
  output=""
  exit={42}
/>

Touch the owner while the exclusive view is still needed, and you get
**A3033**:

<CompilerSays
  file="exclusive_bad.ara"
  code={`const Point = struct { x: i32 };

fn main() u8 {
    var p = Point { .x = 1 };
    const x = &p.x;
    p.x = 3;
    _ = x.*;
    return 0;
}`}
  mark={6}
  error="A3033"
  message="cannot access `p` while exclusive view `x` is live"
  help="end the other live view before taking an exclusive loan"
  at="exclusive_bad.ara:6:5"
/>

Prefer `*const T` whenever you only need to read. Shared views can overlap
each other freely; exclusive ones cannot.

## Views returned from functions

A function may return a view, as long as it points into something the
**caller** owns. Ara reads the signature to decide which argument the result
points into. Here the only view parameter is `items`, so the result points
into whatever the caller passed as `items`:

<Program
  file="largest.ara"
  code={`fn largest(items: []const u8) *const u8 {
    var best: usize = 0;
    var i: usize = 1;
    while (i < items.len) {
        if (items[i] > items[best]) { best = i; }
        i = i + 1;
    }
    return &items[best];
}

fn main() u8 {
    var scores: [4]u8 = [7, 42, 3, 19];
    const top = largest(scores[..]);
    const value = top.*;   // last use of top
    scores[1] = 0;         // fine: top is no longer live
    return value;
}`}
  output=""
  exit={42}
/>

The checker follows the view across the call. Write to `scores` while `top`
is still needed and it reports the same A3034 as before, naming the caller's
variable:

<CompilerSays
  file="largest_bad.ara"
  code={`fn main() u8 {
    var scores: [4]u8 = [7, 42, 3, 19];
    const top = largest(scores[..]);
    scores[1] = 0;
    return top.*;
}`}
  mark={4}
  error="A3034"
  message="cannot access `scores` mutably while `top` still points into it"
  help="end the shared view before mutating the place"
  at="largest_bad.ara:4:5"
/>

If a function returns a view and the compiler cannot tell which argument it
points into (for example, a public function that takes **two** view
parameters and may return a pointer into either), it reports **A3038**: the
return has no provenance summary. Make it unambiguous: return an index
instead of a pointer, or take only one view.

## Views must not outlive their owner

A local variable lives until its block ends. A view into it cannot be handed
to anyone who will use it later:

<CompilerSays
  file="escape.ara"
  code={`fn make() *const u8 {
    var x: u8 = 42;
    return &x;
}

fn main() u8 {
    return make().*;
}`}
  mark={3}
  error="A3035"
  message="pointer or slice into a local cannot escape the owner's scope"
  help="local view escapes its owner scope"
  at="escape.ara:3:12"
/>

The usual fixes: return the value itself (`fn make() u8`), let the caller own
the storage and pass a `*u8` in, or put the value on the heap and return the
owner (see [Heap memory](/docs/guide/memory/heap)).

## Growable containers

An `ArrayList` keeps its items in a heap buffer. When it runs out of room,
`append` moves everything to a bigger buffer, so any view into the old one
would dangle. Ara knows which calls may reallocate and rejects them while an
element view is live:

<CompilerSays
  file="grow.ara"
  code={`const alloc = @import("std.mem.alloc");
const collections = @import("std.collections");

fn ignoreAlloc() void {}

fn main() u8 {
    const allocator = alloc.SmpAllocator {};
    var list = collections.ArrayList(i32).new(&allocator);
    list.append(1) catch ignoreAlloc();
    const first = trust { &list.items[0] };
    list.append(2) catch ignoreAlloc();
    _ = first;
    return 0;
}`}
  mark={11}
  error="A3037"
  message="operation may reallocate while an element view is live"
  help="reallocation while an element view is live"
  at="grow.ara:11:5"
/>

Copy the element out (`const first = list.items[0];`) or keep its **index**
instead of a pointer. An index stays valid across a reallocation. A pointer
does not. Library authors mark such functions with
[`@(may_reallocate)`](/docs/language-reference/attributes/may-reallocate).

<ComingFrom
  rust="Same idea as Rust's borrow checker with non-lexical lifetimes, minus the annotations: Ara never asks for `'a`. When a signature is ambiguous it asks you to change the API (A3038) rather than to label lifetimes."
  zig="Zig trusts you not to keep a pointer into memory you freed or resized. Ara checks exactly those mistakes at compile time, for checked views, and leaves `[*]T` and `[*c]T` unchecked like Zig."
  c="A `const T *` that the compiler proves never dangles: it cannot outlive the object, and the object cannot be freed, moved or `realloc`'d while it is in use."
  cpp="Like a reference or `std::span` with iterator invalidation checked at compile time: `push_back` while holding `&v[0]` is an error, not undefined behaviour."
/>

<QuickCheck
  question="`const top = largest(scores[..]);` is followed by `scores[0] = 1;` and then `return top.*;`. What happens?"
  options={[
    "It compiles; top is a copy",
    "*A3034: scores is written while top, a shared view into it, is still needed",
    "A3035: top escapes its scope",
  ]}
  explain="top points into scores, and it is used after the write, so it is still live at the write. Move `return top.*` above the write (into a const), and it compiles."
  hint="Find the last use of top."
/>

<Recap>
- A view is live from its creation to its **last use**, not to the end of the block.
- Shared view live: the owner may be read, not written (A3034). Exclusive view live: the owner may not be touched (A3033).
- Any view live: no move (A3031), no drop (A3032), no reallocation (A3037).
- A view into a local cannot leave its scope (A3035).
- A returned view points into an argument; if the compiler can't tell which, it is A3038.
- Fixes are reorderings: use the view earlier, copy the value, or keep an index.
</Recap>

<NextUp prev="Moves, drops, parameters" prevHref="/docs/guide/memory/moves-and-drops" next="Heap memory" nextHref="/docs/guide/memory/heap" />
