---
title: "void / noreturn / anyopaque"
description: The empty result type, the never-returns type, and the opaque pointee used for foreign handles.
sidebar:
  label: void · noreturn
---

<RefHeader kind="Type · Primitive" />

## Syntax

```ara
fn log(msg: str) void { }
fn spin() noreturn { loop {} }

const handle: *anyopaque = ...;
const maybe_handle: ?*anyopaque = null;
```

## Rules

<Rules>
  <Rule n="R1">`void` is the type of a function that returns no value. A `void` function may fall off the end of its body.</Rule>
  <Rule n="R2">`noreturn` is the type of a function that never returns normally: it loops forever, exits the process, or panics. Its body must not fall off the end.</Rule>
  <Rule n="R3">A call to a `noreturn` function has type `noreturn`, which converts to any expected type. That lets a branch end in such a call while the other branches produce a value.</Rule>
  <Rule n="R4">A path ends safely in `return`, `unreachable`, a `noreturn` call, or a `loop` nothing breaks out of. Any other path that reaches the end of a non-`void` function is an error.</Rule>
  <Rule n="R5">`main` returning `void` exits with status 0. `main` returning `noreturn` has no status.</Rule>
  <Rule n="R6">`anyopaque` is a pointee whose layout is deliberately unknown. It appears only behind a pointer: `*anyopaque` (non-null) or `?*anyopaque` (nullable). Use it for a foreign handle that is passed back to its owner and never dereferenced.</Rule>
</Rules>

## Example: noreturn in a branch

<Program
  file="noreturn.ara"
  code={`fn spin() noreturn {
    loop {}
}

fn noop() void {}              // R1

pub fn main() u8 {
    noop();
    const c: i32 = if (false) {
        spin()                 // R3: noreturn converts to i32
    } else {
        9
    };
    if (c != 9) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3001`](/docs/language-reference/diagnostics) | `main` has a return type outside the allowed set | Return an integer, `void`, `noreturn`, an optional, an error union, or an exit-status type |

<Related>
  <RelatedLink kind="Type" href="/docs/language-reference/types/pointers">Pointers</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/return">return</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/basics-functions">Functions</RelatedLink>
</Related>
