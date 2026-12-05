---
title: "@(may_reallocate)"
description: Declare that a function can invalidate live views into the storage it changes.
sidebar:
  label: "@(may_reallocate)"
---

<RefHeader kind="Attribute · Function" status="language.provenance" />

## Syntax

```ara
@(may_reallocate)
fn push(self: *Buffer, byte: u8) !void { ... }

pub const Buf = struct {
    @(may_reallocate)
    pub fn grow(self: *Self, size: usize) void { ... }
};
```

## Rules

<Rules>
  <Rule n="R1">A function that may replace or free the storage reachable from its parameters can invalidate element views and pointers into that storage.</Rule>
  <Rule n="R2">The compiler infers the effect from each visible body: a call to a reallocating function, a new slice or many-pointer assigned into storage reached through a parameter, or a `free` or `realloc` of that storage. Callers always use the inferred effect.</Rule>
  <Rule n="R3">Calling a reallocating function while an element view is live is **A3037**. Calls through `dyn` or a function value are treated as reallocating.</Rule>
  <Rule n="R4">The declaration is required only on a `pub` function or method of a library module. It is not required in the compilation root or in `build.ara`. A missing one there is **A3071**, because the effect is part of the public signature and crosses package boundaries.</Rule>
  <Rule n="R5">Declaring `@(may_reallocate)` on a function whose body has no inferred reallocation effect is allowed, but emits the warning **A3073**.</Rule>
  <Rule n="R6">An `extern` or C declaration is the source of truth for its own effect.</Rule>
</Rules>

## Example: declaring a growing buffer

<Program
  file="grow.ara"
  code={`const mem = @import("std.mem");

pub const Buf = struct {
    const Self = @This();
    heap: []u8,
    len: usize,

    @(may_reallocate)
    pub fn grow(self: *Self, size: usize) void {      // R1 + R2: replaces the heap slice
        const allocator = mem.SmpAllocator {};
        const old = self.heap;
        self.heap = allocator.alloc(u8, size) catch return;
        allocator.free(u8, old);
    }
};

pub fn main() u8 {
    const allocator = mem.SmpAllocator {};
    var buf = Buf { .heap = allocator.alloc(u8, 4) catch return 1, .len = 0 };
    buf.grow(64);                                     // no view is live across this call
    if (buf.heap.len != 64) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3037`](/docs/language-reference/diagnostics) | An operation may reallocate while an element view is live | End the view before the call, or copy the element |
| [`A3071`](/docs/language-reference/diagnostics) | A `pub` library function reallocates without declaring it | Add `@(may_reallocate)` |
| [`A3073`](/docs/language-reference/diagnostics) | Declared, but the body has no reallocation effect (warning) | Remove the declaration |

<CompilerSays
  file="view.ara"
  code={`const alloc = @import("std.mem.alloc");
const collections = @import("std.collections");

fn ignoreAlloc() void {}

pub fn main() u8 {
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
  at="view.ara:11:5"
/>

<Related>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/stable-address">@(stable_address)</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/memory/views">Memory behavior</RelatedLink>
</Related>
