---
title: "break / continue"
description: Leave a loop or a labeled block early, skip to the next pass, and hand a value out of a labeled block.
sidebar:
  label: break · continue
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

## Syntax

```ara
break;
break value;
break :label;
break :label value;
continue;
continue :label;

label: while (c) { ... }
label: for (items) |item| { ... }
label: loop { ... }
label: { ... break :label value; }
```

## Rules

<Rules>
  <Rule n="R1">`break` leaves the innermost loop. `continue` skips to the next pass of the innermost loop (and runs a `while` continue expression first).</Rule>
  <Rule n="R2">A label is written before a loop or block: `outer: for (...) |x| { ... }`. `break :outer` and `continue :outer` then target that loop from inside a nested one.</Rule>
  <Rule n="R3">A labeled block, `name: { ... }`, is a value block. `break :name value;` leaves it and gives it that value.</Rule>
  <Rule n="R4">Every path that reaches the end of a value block must `break :name value;` or leave the function. Falling off the end of a block whose type is not `void` is a type error.</Rule>
  <Rule n="R5">`break value;` is only meaningful in a `loop`, the one loop that produces a value. See [`loop`](/docs/language-reference/keywords/loop).</Rule>
  <Rule n="R6">`break` and `continue` outside any loop are errors, and so is a label that is not in scope. Duplicate labels in nested loops are errors too, all under **A3010**.</Rule>
  <Rule n="R7">In a `select` arm, an unlabeled `break` or `continue` is ambiguous (it could leave the arm or the loop around it), so write the label.</Rule>
  <Rule n="R8">A `defer` registered inside the loop body or block runs when the pass or block is left by `break` or `continue`.</Rule>
</Rules>

## Example: labels and value blocks

<Program
  file="labels.ara"
  code={`fn cached() bool {
    return false;
}

pub fn main() u8 {
    // R2: \`continue :outer\` skips the rest of the inner loop.
    var count: u8 = 0;
    outer: for (0..5) |i| {
        for (0..5) |j| {
            if (j == 2) {
                continue :outer;
            }
            count = count + 1;
        }
    }
    if (count != 10) return 1;

    // R2: \`break :search\` leaves both loops.
    var found: usize = 0;
    search: for (0..10) |n| {
        for (0..10) |m| {
            if (n * m == 12) {
                found = n;
                break :search;
            }
        }
    }
    if (found != 2) return 2;

    // R3, R4: a labeled block that hands out a value.
    const result = compute: {
        if (cached()) break :compute 1;
        break :compute 42;
    };
    if (result != 42) return 3;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3010`](/docs/language-reference/diagnostics) | `break` or `continue` outside a loop, an unknown label, a duplicate label, or an ambiguous unlabeled `break` in a `select` arm | Move it inside a loop, or name an enclosing label |

<CompilerSays
  file="bad.ara"
  code={`pub fn main() u8 {
    break;
    return 0;
}`}
  mark={2}
  error="A3010"
  message="break/continue is only valid inside a loop"
  at="bad.ara:2:5"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/basics-control-flow">Control flow</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/loop">loop</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/while">while</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/for">for</RelatedLink>
</Related>
