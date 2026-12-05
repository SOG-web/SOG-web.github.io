---
title: "@(resource_interior_escape)"
description: Silence the interior-view warning on a function whose API deliberately hands out a view tied to its resource.
sidebar:
  label: "@(resource_interior_escape)"
---

<RefHeader kind="Attribute · Function" status="language.provenance" />

## Syntax

```ara
@(resource_interior_escape)
fn first_byte(self: *Owned) *u8 { ... }
```

## Rules

<Rules>
  <Rule n="R1">A function that takes a resource through a pointer and returns or stores a pointer or slice into it can leave a dangling view when the owner drops. The compiler warns with **A3030**.</Rule>
  <Rule n="R2">`@(resource_interior_escape)` turns that warning off for one function. It is for an API that documents and enforces the receiver-lifetime requirement itself.</Rule>
  <Rule n="R3">The attribute applies only to functions. On anything else it is a parse error (**A2001**).</Rule>
  <Rule n="R4">A3030 is a warning so that library authors can keep a deliberate API. The safer choices are to borrow the resource for a shorter scope, return or move the whole resource, or copy the data out.</Rule>
  <Rule n="R5">This is separate from the hard rule **A3029**: a view derived from a resource that the function still owns locally cannot be returned or stored at all.</Rule>
</Rules>

## Example: a documented accessor

<Program
  file="accessor.ara"
  code={`const mem = @import("std.mem");

const Owned = struct {
    const Self = @This();
    items: []u8,

    drop fn(self: *Self) void {
        const allocator = mem.SmpAllocator {};
        allocator.free(u8, self.items);
    }
};

/// The returned pointer is valid only while the Owned it came from is alive.
@(resource_interior_escape)
fn first_byte(self: *Owned) *u8 {                 // R2: no A3030 warning here
    return &self.items[0];
}

pub fn main() u8 {
    const allocator = mem.SmpAllocator {};
    var owned = Owned { .items = allocator.alloc(u8, 4) catch return 1 };
    const p = first_byte(&owned);
    p.* = 42;
    if (owned.items[0] != 42) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3030`](/docs/language-reference/diagnostics) | Warning: a view into a resource escapes through `*Resource` | Borrow for a shorter scope, return the whole resource, copy the data, or add this attribute |
| [`A3029`](/docs/language-reference/diagnostics) | A view derived from a locally owned resource would escape | Return or move the whole resource, or copy the data |
| [`A2001`](/docs/language-reference/diagnostics) | The attribute is placed on something that is not a function | Move it onto a function |

<CompilerSays
  file="warn.ara"
  code={`const Owned = struct {
    const Self = @This();
    ptr: [*]u8,

    drop fn(self: *Self) void {}
};

fn as_slice(self: *Owned) [*]u8 {
    return self.ptr;
}

pub fn main() u8 {
    return 0;
}`}
  mark={9}
  error="A3030"
  message="returning or storing a pointer/slice into a resource through *Resource can dangle after the owner drops"
  help="use `@(resource_interior_escape)` only when the API documents and enforces the receiver lifetime"
  at="warn.ara:9:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/diagnostics">Memory behavior</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/stable-address">@(stable_address)</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/forget">forget</RelatedLink>
</Related>
