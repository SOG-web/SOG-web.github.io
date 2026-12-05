---
title: "@forget / @init"
description: Take a value out of cleanup tracking, and store into memory that holds no live value.
sidebar:
  label: "@forget · @init"
---

<RefHeader kind="Builtin · Memory" status="language.provenance" />

Both builtins are escape hatches for code that manages ownership by hand, such as containers. Use them inside `trust`.

## Syntax

```ara
trust { @forget(value) };
trust { @init(place, value) };
```

## Rules

<Rules>
  <Rule n="R1">`@forget(x)` steals `x`. Its `drop fn` never runs, and `x` counts as handled. The keyword page covers the full rules: [forget](/docs/language-reference/keywords/forget).</Rule>
  <Rule n="R2">`@forget` is only allowed inside `trust`. Outside one it is **A3028**.</Rule>
  <Rule n="R3">`@init(place, value)` writes `value` into `place` as a raw store. It does not drop whatever was there before, because the slot is assumed to hold no live value.</Rule>
  <Rule n="R4">Because nothing is dropped, `@init` is how a container fills a fresh or vacated slot (growing a buffer, shifting elements) without running a drop on garbage.</Rule>
  <Rule n="R5">To place an owned value, pass it with `move`: `@init(slot, move v)`. Without `move` the compiler reports **A3022**, even under `trust`.</Rule>
  <Rule n="R6">Every in-tree use of `@init` sits inside a `trust` block. Treat it as an unsafe store and keep it there.</Rule>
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

pub fn main() u8 {
    var result: u8 = 0;
    {
        var g = Guard { .result = &result, .amount = 1 };
        trust { @forget(g) };     // R1: g's drop fn never runs
    };
    if (result != 0) return 1;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3028`](/docs/language-reference/diagnostics) | `@forget` or `forget` outside `trust` | Wrap it: `trust { @forget(x) };` |
| [`A3022`](/docs/language-reference/diagnostics) | An owned value is placed or copied without `move` | Write `move value` |

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/forget">forget</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/trust">trust</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/move">move</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/drop">drop and drop fn</RelatedLink>
</Related>
