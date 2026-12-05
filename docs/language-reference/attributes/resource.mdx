---
title: "@(resource) / @(discardable)"
description: Make a type move-only without writing cleanup code, and allow its results to be ignored.
sidebar:
  label: "@(resource) · @(discardable)"
---

<RefHeader kind="Attribute · Struct, enum, union" status="language.provenance" />

## Syntax

```ara
@(resource)
const Ticket = struct { id: u64 };

@(resource, discardable)
const Hint = struct { code: u8 };
```

Attributes can be combined in one list, separated by commas. They go directly before the declaration.

## Rules

<Rules>
  <Rule n="R1">`@(resource)` makes a type *move-only*: it has exactly one owner and `var b = a;` is an error. It needs no `drop fn`.</Rule>
  <Rule n="R2">A type is already a resource when it declares a `drop fn`, or when it contains a field, element, or base that is a resource. `@(resource)` is for types that need one owner but no cleanup, such as a capability token or a ticket.</Rule>
  <Rule n="R3">Copying a resource is **A3022**. Write `move a` to transfer it, take a pointer to view it, or call a duplication method the type provides.</Rule>
  <Rule n="R4">A resource that reaches the end of its scope is dropped silently. Use [`linear`](/docs/language-reference/keywords/linear) when losing the value would be a bug.</Rule>
  <Rule n="R5">A resource result must be bound, moved, returned, or explicitly dropped. `@(discardable)` lets a result be ignored at statement level. It is an affine resource whose silent drop is safe.</Rule>
  <Rule n="R6">`@(discardable)` conflicts with `linear`, because a linear value may never be dropped silently.</Rule>
  <Rule n="R7">`@(c_handle(destructor))` implies `@(resource)`. See [`@(c_handle)`](/docs/language-reference/attributes/c-handle).</Rule>
</Rules>

## Example: a move-only ticket

<Program
  file="ticket.ara"
  code={`@(resource)
const Ticket = struct { id: u64 };

@(resource, discardable)
const Hint = struct { code: u8 };

fn issue() Ticket {
    return .{ .id = 42 };
}

fn hint() Hint {
    return .{ .code = 1 };
}

pub fn main() u8 {
    var a = issue();
    var b = move a;               // R1 + R3: ownership moves; a is now empty
    hint();                       // R5: a discardable result may be ignored
    if (b.id != 42) return 1;
    return 0;                     // R4: b is dropped silently here
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3022`](/docs/language-reference/diagnostics) | A resource would be copied implicitly | Write `move value` |
| [`A3023`](/docs/language-reference/diagnostics) | A resource result is ignored | Bind it, move it, return it, or drop it |
| [`A3021`](/docs/language-reference/diagnostics) | A moved-from value is used | Reinitialize it first |

<CompilerSays
  file="copy.ara"
  code={`@(resource)
const Ticket = struct { id: u64 };

pub fn main() u8 {
    var t: Ticket = .{ .id = 42 };
    var u = t;
    return 0;
}`}
  mark={6}
  error="A3022"
  message="resource value cannot be copied implicitly"
  help="write `move value` to transfer it, take a pointer to view it, or call a type-defined duplication method"
  at="copy.ara:6:13"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/values">Plain, resource, linear</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/linear">linear</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/move">move and mut</RelatedLink>
  <RelatedLink kind="Attribute" href="/docs/language-reference/attributes/c-handle">@(c_handle)</RelatedLink>
</Related>
