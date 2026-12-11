---
title: Heap memory
description: "When to put data on the heap, how Ara's allocators work (alloc, free, defer), arenas for freeing many things at once, and how the view rules keep heap memory from dangling."
sidebar:
  label: Heap memory
---

<ChapterHeader part="Part II · Memory" minutes={12} status="language.provenance" needs="Pointers and views" needsHref="/docs/guide/memory/views" />

Local variables live on the *stack*: they appear when their block starts and
vanish when it ends, automatically. That is fast and safe, but it has two
limits. The size must be known when you write the code, and the value cannot
outlive the block. When you need either of those, you put the data on the
*heap*: a big pool of memory you ask for explicitly and give back explicitly.

<Objectives>
  <li>allocate and free a buffer with an allocator</li>
  <li>use `defer` so the free can never be forgotten</li>
  <li>handle running out of memory with `catch`</li>
  <li>use an arena to free many allocations in one step</li>
  <li>explain why the view rules from the previous page also protect heap memory</li>
</Objectives>

## Allocators

Ara has no hidden global `malloc`. Code that needs heap memory takes an
*allocator*: a value with `alloc` and `free` methods. That way the caller
decides where memory comes from, and a test can swap in an allocator that
fails on purpose or counts leaks.

| Allocator | Module | Use it for |
| --- | --- | --- |
| `SmpAllocator` | `std.mem.alloc` | the default general-purpose, thread-safe allocator |
| `PageAllocator` | `std.mem.page` | large blocks straight from the operating system |
| `ArenaAllocator` | `std.mem.alloc` | many small allocations freed all at once |
| `FixedBufferAllocator` | `std.mem.alloc` | carving allocations out of a buffer you already own (no OS calls) |

Every allocator can be passed around as `*const dyn alloc.Allocator`, so a
function that needs memory does not care which one it gets.

For large, hot mappings, `std.mem.page` also offers `reserveHuge(length)`:
on Linux it requests huge-page backing (`MAP_HUGETLB`, falling back to a
normal reserve plus a `MADV_HUGEPAGE` hint) and reports truthfully in
`HugeRegion.huge` whether huge pages were actually granted — other hosts
always return a normal region with `huge = false`. `prefault(ptr, length)`
touches one byte per page up front so first-touch faults happen at setup
time, not on the hot path. Release huge regions with `releaseHuge`. For
individual cache lines on a hot path, `@prefetch(ptr, .{ .rw = .read, .locality = 3, .cache = .data })`
asks the hardware to fetch the line early — a hint only: it never faults,
never dereferences, and needs no `trust` on any pointer kind.

## Allocate, use, free

<Trace
  title="a heap buffer with defer"
  file="heap.ara"
  code={`const alloc = @import("std.mem.alloc");

fn main() u8 {
    const gpa = alloc.SmpAllocator {};
    const buf = gpa.alloc(u8, 3) catch return 1;
    defer gpa.free(u8, buf);
    buf[0] = 20;
    buf[1] = 20;
    buf[2] = 2;
    const total = buf[0] + buf[1] + buf[2];
    return total;
}`}
  lanes={[
    { id: "gpa", label: "gpa", note: "SmpAllocator" },
    { id: "buf", label: "buf", note: "[]u8 view" },
    { id: "heap", label: "heap", note: "3-byte block" },
  ]}
  steps={[
    { line: 4, title: "Pick an allocator", note: "SmpAllocator is a zero-size handle to the general-purpose heap." },
    { line: 5, title: "Ask for 3 bytes", note: "alloc(u8, 3) returns a []u8 slice into a fresh heap block, or an error if memory ran out.", tone: "teal" },
    { line: 6, title: "Schedule the free", note: "defer runs when main exits, by any path. Writing it right after alloc means it cannot be forgotten." },
    { line: 9, title: "Use it like any slice", note: "Indexing is bounds-checked: buf[3] would trap instead of writing past the block." },
    { line: 11, title: "Return, then free", note: "total (42) is computed first; then the deferred free gives the block back.", tone: "drop" },
  ]}
  segments={[
    { lane: "gpa", from: 0, to: 4, kind: "own" },
    { lane: "buf", from: 1, to: 4, kind: "view" },
    { lane: "heap", from: 1, to: 4, kind: "heap" },
  ]}
  links={[
    { from: "gpa", to: "heap", at: 1, kind: "alloc", label: "alloc(u8, 3)" },
    { from: "buf", to: "heap", at: 1, kind: "borrow", label: "slice" },
  ]}
  marks={[
    { lane: "gpa", at: 0, kind: "start" },
    { lane: "heap", at: 1, kind: "start" },
    { lane: "heap", at: 2, kind: "check", label: "defer free" },
    { lane: "heap", at: 4, kind: "free", label: "free" },
  ]}
/>

<Program
  file="heap.ara"
  code={`const alloc = @import("std.mem.alloc");

fn main() u8 {
    const gpa = alloc.SmpAllocator {};
    const buf = gpa.alloc(u8, 3) catch return 1;
    defer gpa.free(u8, buf);
    buf[0] = 20;
    buf[1] = 20;
    buf[2] = 2;
    const total = buf[0] + buf[1] + buf[2];
    return total;
}`}
  output=""
  exit={42}
/>

<Rules>
  <Rule n="R1">`alloc(T, n)` returns `AllocError![]T`. You must handle the error: `catch`, `try`, or `switch`.</Rule>
  <Rule n="R2">`free(T, items)` gives the block back. Free exactly what `alloc` returned, exactly once, with the same allocator.</Rule>
  <Rule n="R3">Write `defer allocator.free(T, items);` on the line after the `alloc`. On an error path that should keep the memory for the caller, use `errdefer` instead.</Rule>
  <Rule n="R4">The slice is a view into the heap block. Everything on [Pointers and views](/docs/guide/memory/views) applies to it.</Rule>
</Rules>

## Out of memory is an ordinary error

`alloc` can fail. Ara makes that visible in the type (`AllocError![]T`), so
you decide what happens instead of crashing:

```ara
const buf = gpa.alloc(u8, size) catch return 1;            // give up with an exit code
const buf = try gpa.alloc(u8, size);                       // pass the error to my caller
const buf = gpa.alloc(u8, size) catch |err| return err;    // the same, spelled out
```

Libraries almost always use `try`, so the program's top level decides.
Testing the failure path is easy: pass a `FailingAllocator`, which refuses
after a set number of allocations.

## Returning heap memory to the caller

A view into a *local* cannot leave its block (A3035). A heap block has no
such limit: it lives until someone frees it. So when a function needs to hand
back data whose size it decides, it allocates and returns the slice, and the
**caller** becomes responsible for freeing it:

```ara
const alloc = @import("std.mem.alloc");

fn repeat(a: *const dyn alloc.Allocator, byte: u8, n: usize) alloc.AllocError![]u8 {
    const out = try a.alloc(u8, n);
    var i: usize = 0;
    while (i < n) {
        out[i] = byte;
        i = i + 1;
    }
    return out;
}

fn main() u8 {
    var gpa = alloc.SmpAllocator {};
    const a: *const dyn alloc.Allocator = &gpa;
    const stars = repeat(a, 42, 5) catch return 1;
    defer a.free(u8, stars);   // the caller frees what it was given
    return stars[4];
}
```

Say so in the function's doc comment: "caller owns the returned slice". That
convention, plus the allocator parameter, makes ownership visible at every
call site.

## Arenas: free everything at once

Sometimes you make many small allocations that all die together, for
example while handling one request or parsing one file. Freeing each one is
tedious. An *arena* hands out memory from big chunks and frees all of it in
one `deinit`:

```ara
var gpa = alloc.SmpAllocator {};
const a: *const dyn alloc.Allocator = &gpa;

var arena = alloc.ArenaAllocator.init(a, 64) catch return 1;
defer arena.deinit();                       // frees every arena allocation
const scratch: *const dyn alloc.Allocator = arena.allocator();

const name = try scratch.alloc(u8, 16);     // no individual free needed
const path = try scratch.alloc(u8, 256);
```

`arena.reset(...)` empties it for reuse without giving the chunks back to the
system. The trade-off: nothing is freed until the arena is, so an arena that
lives for the whole program is a slow leak.

## Heap values with cleanup

Putting a resource (a type with a `drop fn`) on the heap does not change its
rules: it still has one owner and must be dropped exactly once. When a
heap-stored owner exposes a view (for example through a method that returns
a slice of its contents), dropping that owner while the view is live is the
same A3032 you met on the stack:

<CompilerSays
  file="heap_owner.ara"
  code={`@(stable_address)
pub const InlineBuf = struct {
    const Self = @This();
    items: [3]u32,
    drop fn(self: *Self) void {}
    pub fn view(self: *Self) []u32 {
        return self.items[..];
    }
};

fn main() u8 {
    const allocator = std.mem.SmpAllocator{};
    const slot = allocator.alloc(InlineBuf, 1) catch {
        return 1;
    };
    slot[0] = InlineBuf { .items = [10, 20, 12] };
    const values = slot[0].view();
    drop slot[0];
    if (values[2] != 12) {
        return 3;
    }
    return 42;
}`}
  mark={18}
  error="A3032"
  message="cannot drop `slot` while `values` still points into it"
  help="end the view before dropping the owner (or stop using the view so last-use shortening can expire the loan)"
  at="heap_owner.ara:18:5"
/>

[`@(stable_address)`](/docs/language-reference/attributes/stable-address)
tells the compiler the value's address does not change while it is alive, so
the checker can tie the view to the heap slot that owns it.

## Growable collections

`ArrayList`, `HashMap` and friends allocate for you and free in `deinit`. They
reallocate when they grow, which is why holding a pointer to an element across
`append` is rejected (A3037, see [Growable containers](/docs/guide/memory/views#growable-containers)).
Keep an index instead.

<ComingFrom
  rust="Like passing an `Allocator` explicitly instead of using the global one, and `defer free` is the manual version of `Drop` for raw buffers. `Box`-style ownership comes from types with a `drop fn`."
  zig="The same model as Zig: explicit allocators, `defer allocator.free(...)`, arenas. The difference is that views into the block are checked: freeing or growing while a view is live is a compile error."
  c="`malloc`/`free` with the allocator passed in, failure reported as an error instead of `NULL`, and `defer` so every exit path frees. Use-after-free through a checked view does not compile."
  cpp="An explicit allocator parameter instead of `operator new`, with `defer` playing the role of RAII for raw buffers. Resource types with a `drop fn` are your RAII classes."
/>

<QuickCheck
  question="A function returns a `[]u8` that it allocated with the allocator you passed in. Who frees it?"
  options={[
    "The function, before it returns",
    "*The caller, with the same allocator, usually via defer",
    "Nobody: Ara frees heap memory automatically",
  ]}
  explain="Freeing before returning would hand back a dangling slice. The caller owns the returned memory and frees it once, with the allocator it passed in."
  hint="Who still uses the slice after the call?"
/>

<Recap>
- Use the heap when the size is decided at run time or the data must outlive its block.
- `alloc(T, n)` returns `AllocError![]T`; handle it with `catch` or `try`.
- Put `defer allocator.free(T, items);` right after the `alloc`.
- Returning a heap slice transfers the duty to free it to the caller; document it.
- Arenas free many allocations in one `deinit`.
- Heap slices are views: free, drop, or grow while one is live and the compiler rejects it.
</Recap>

<NextUp prev="Pointers and views" prevHref="/docs/guide/memory/views" next="Shared mutable state" nextHref="/docs/guide/memory/interior-mutability" />
