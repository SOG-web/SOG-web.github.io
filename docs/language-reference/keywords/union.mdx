---
title: "union"
description: Declare a type whose value is one of several cases, each with its own payload.
sidebar:
  label: union · union(enum)
---

<RefHeader kind="Keyword · Declaration" status="language.final-syntax" />

## Syntax

```ara
const Status = union(enum) {      // tagged: the compiler tracks the active case
    Connected: u32,
    Disconnected,                 // a case with no payload
    Reconnecting: u8,
};

const Bits = union {              // untagged: overlapping storage
    integer: i64,
    float: f64,
};

const v = Status { .Connected = 7 };
const w = Status { .Disconnected };

switch (v) {
    .Connected => |ip| ...,
    .Disconnected => ...,
    .Reconnecting => |attempt| ...,
}

const Shape = linear union(enum) { ... };   // see `linear`
```

## Rules

<Rules>
  <Rule n="R1">`union(enum)` is a tagged union. It stores one discriminant and one payload area, sized and aligned for the largest case. Only the active case is initialized.</Rule>
  <Rule n="R2">A case with a payload is `Name: Type`. A case without one is a bare name, and its literal is `Status { .Disconnected }`.</Rule>
  <Rule n="R3">`switch` on a tagged union binds the payload with `=> |name|`. The switch must cover every case or end with `_` (**A3016**).</Rule>
  <Rule n="R4">A plain `union { ... }` has no tag. It is overlapping storage for cases where an invariant outside the type decides which field is active. It is not a second spelling of a tagged sum type.</Rule>
  <Rule n="R5">The discriminant is the smallest integer that names every case: 8 bits up to 256 cases, 16 up to 65 536, 32 beyond. A union whose cases are all unit cases is just the discriminant.</Rule>
  <Rule n="R6">The layout of an ordinary union is compiler-private and not a stable ABI. Only the C raw-union form has a specified representation.</Rule>
  <Rule n="R7">`@activeTag`, `@tagName`, and `@payload` read the tag, the case name, and the payload of a tagged union.</Rule>
</Rules>

## Example: payloads and switch

<Program
  file="status.ara"
  code={`const Status = union(enum) {
    Connected: u32,
    Disconnected,
    Reconnecting: u8,
};

fn code(s: Status) u8 {
    return switch (s) {                              // R3
        .Connected => |ip| if (ip == 0x7F000001) 1 else 2,
        .Disconnected => 3,
        .Reconnecting => |attempt| attempt,
    };
}

pub fn main() u8 {
    const a = Status { .Connected = 0x7F000001 };
    const b = Status { .Disconnected };               // R2
    const c = Status { .Reconnecting = 37 };
    if (code(a) != 1) return 1;
    if (code(b) != 3) return 2;
    if (code(c) != 37) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3016`](/docs/language-reference/diagnostics) | `switch` does not cover every case | Add the missing arms or a `_` arm |
| [`A3020`](/docs/language-reference/diagnostics) | Case is not declared by the union | Use a case the union declares |

<CompilerSays
  file="missing.ara"
  code={`const Status = union(enum) {
    Up: u8,
    Down,
};

fn code(s: Status) u8 {
    return switch (s) {
        .Up => |n| n,
    };
}

pub fn main() u8 {
    return 0;
}`}
  mark={7}
  error="A3016"
  message="switch does not cover every case"
  help="add arms for every missing case or add a `_` fallback arm"
  at="missing.ara:7:12"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/pattern-matching">Pattern matching</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/enum">enum</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/linear">linear</RelatedLink>
</Related>
