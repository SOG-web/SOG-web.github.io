---
title: "forget"
description: Take a value out of the compiler's cleanup tracking, so its drop never runs.
sidebar:
  label: forget
---

<RefHeader kind="Keyword · Expression" status="language.provenance" />

## Syntax

```ara
trust { @forget(value) };    // the form the standard library and tests use
trust { forget(value) };     // the keyword spelling; accepted the same way
```

## Rules

<Rules>
  <Rule n="R1">`forget(x)` steals `x`. Its `drop fn` never runs, and `x` counts as handled.</Rule>
  <Rule n="R2">`forget` is only allowed inside a `trust` block. Outside one it is **A3028**.</Rule>
  <Rule n="R3">`forget` is how a consuming method of a [`linear`](/docs/language-reference/keywords/linear) type says "I have taken care of this value". It satisfies the must-consume rule (**A3047**, **A3048**).</Rule>
  <Rule n="R4">`forget` is a claim, not a proof. If the value owns something that needs cleanup, you must release it yourself, or it leaks.</Rule>
  <Rule n="R5">The operand must be a local that needs cleanup. Forgetting a plain value has nothing to suppress.</Rule>
</Rules>

## Example: suppressing a drop

<Program
  file="forget.ara"
  code={`const Guard = struct {
    const Self = @This();
    result: *u8,
    amount: u8,

    drop fn(self: *Self) void {
        self.result.* = self.result.* + self.amount;
    }
};

const Token = linear struct {
    id: u64,

    pub fn finish(self: move Token) u64 {
        const id = self.id;
        trust { @forget(self) };           // R3: a linear value is consumed
        return id;
    }
};

pub fn main() u8 {
    var result: u8 = 0;
    {
        var g = Guard { .result = &result, .amount = 1 };
        trust { @forget(g) };              // R1: g's drop fn never runs
    };
    if (result != 0) return 1;

    const tok = Token { .id = 41 };
    if (tok.finish() != 41) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3028`](/docs/language-reference/diagnostics) | `forget` outside a `trust` block | Wrap it: `trust { @forget(x) };` |

<CompilerSays
  file="bad.ara"
  code={`const Guard = struct {
    const Self = @This();
    result: *u8,
    amount: u8,

    drop fn(self: *Self) void {
        self.result.* = self.result.* + self.amount;
    }
};

pub fn main() u8 {
    var result: u8 = 0;
    var g = Guard { .result = &result, .amount = 1 };
    forget(g);
    return 0;
}`}
  mark={14}
  error="A3028"
  message="forget requires trust"
  help="use `trust { forget(...) }` for Steal, or call a `trust fn` from a `trust { … }` expression to claim a checked result; pointer manufacture/cast uses a raw/`[*c]`/`[*]` target type instead of trust (OLA-932)"
  at="bad.ara:14:5"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/memory/values">Plain, resource, linear</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/linear">linear</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/drop">drop and drop fn</RelatedLink>
</Related>
