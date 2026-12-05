---
title: "drop / drop fn"
description: Run a value's cleanup now with drop, or declare the cleanup a type runs with drop fn.
sidebar:
  label: drop · drop fn
---

<RefHeader kind="Keyword · Statement" status="language.provenance" />

## Syntax

```ara
drop value;                          // clean up now

const Tag = struct {
    const Self = @This();
    drop fn(self: *Self) void {      // the cleanup this type runs
        ...
    }
};
```

## Rules

<Rules>
  <Rule n="R1">A type with a `drop fn`, or with a field that is a resource, is a *resource*: it has one owner and its cleanup runs exactly once, for the current owner only.</Rule>
  <Rule n="R2">`drop x;` runs `x`'s cleanup immediately. `x` is then treated as moved, and using it is **A3021**.</Rule>
  <Rule n="R3">At the end of a scope, every resource still owned is dropped, newest first. A moved-from binding is skipped.</Rule>
  <Rule n="R4">A struct is dropped by running its own `drop fn` first, then each resource field once. For a derived struct, the derived `drop fn` runs first, then its fields in reverse order, then its bases in reverse inheritance order.</Rule>
  <Rule n="R5">A `drop fn` is declared as `drop fn(self: *Self) void`. The receiver must be named `self`, have type `*Self`, and the function must return `void`. Anything else is **A3023**.</Rule>
  <Rule n="R6">A `drop fn` cannot report an error. When cleanup can fail, give the type a consuming method (`fn close(self: move Self) !void`) and make the type [`linear`](/docs/language-reference/keywords/linear).</Rule>
  <Rule n="R7">A field cannot be moved out of a type that has its own `drop fn`, because the destructor expects a complete `Self` (**A3060**).</Rule>
  <Rule n="R8">A resource result must be bound, moved, returned, or explicitly dropped. Ignoring it at statement level is **A3023**, unless the type is `@(discardable)`.</Rule>
</Rules>

## Example: explicit drop, then reverse order

<Program
  file="order.ara"
  code={`const Tag = struct {
    const Self = @This();
    id: u8,
    log: *u8,

    drop fn(self: *Self) void {              // R5
        self.log.* = self.log.* * 10 + self.id;
    }
};

pub fn main() u8 {
    var log: u8 = 0;
    {
        var one: Tag = .{ .id = 1, .log = &log };
        var two: Tag = .{ .id = 2, .log = &log };
        var three: Tag = .{ .id = 3, .log = &log };
        drop two;                            // R2: runs now, log = 2
        _ = one.id;
        _ = three.id;
    };                                       // R3: then three, then one
    if (log != 231) return 1;               // two, three, one
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3023`](/docs/language-reference/diagnostics) | Invalid cleanup: wrong `drop fn` shape, or a resource result left unbound | Match the shape in R5, or bind/move/drop the result |
| [`A3021`](/docs/language-reference/diagnostics) | Value used after `drop` or `move` | Reinitialize it before use |
| [`A3060`](/docs/language-reference/diagnostics) | Field moved out of a type with a `drop fn` | Move the whole value |

<CompilerSays
  file="baddrop.ara"
  code={`const Tag = struct {
    const Self = @This();
    id: u8,

    drop fn(self: *Self) u8 {
        return self.id;
    }
};

pub fn main() u8 {
    return 0;
}`}
  mark={5}
  error="A3023"
  message="drop function must return void"
  help="invalid resource cleanup"
  at="baddrop.ara:5:26"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/moves-and-drops">Moves, drops, parameters</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/defer">defer / errdefer</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/forget">forget</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/resource">@(resource)</RelatedLink>
</Related>
