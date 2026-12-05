---
title: while
description: Repeat a block while a condition holds, or while an iterator keeps producing values.
sidebar:
  label: while
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

## Syntax

```ara
while (condition) { statements }
while (condition) : (step) { statements }
while (optional) |value| { statements }
while (iter.next()) |item| : (step) { statements }
label: while (condition) { statements }
```

## Rules

<Rules>
  <Rule n="R1">The condition is tested before every pass. If it is false the first time, the body never runs. The condition must be a `bool`.</Rule>
  <Rule n="R2">`break` leaves the loop. `continue` jumps to the next test of the condition.</Rule>
  <Rule n="R3">A continue expression, `: (step)`, runs after every pass, including a pass that ended with `continue`. It is one statement, such as `i += 1`.</Rule>
  <Rule n="R4">`while (x) |v| { ... }` takes an optional or error union. While it holds a value, `v` is bound to it for the pass. The loop ends on `null`.</Rule>
  <Rule n="R5">`while (iter.next()) |item|` is the standard way to drain an iterator: `next` returns `?T`, and the loop ends when it returns `null`.</Rule>
  <Rule n="R6">A captured `while` may take `else |err|` for an error union, never a plain `else`.</Rule>
  <Rule n="R7">A loop can carry a label so that `break :label` and `continue :label` target it from a nested loop. See [`break`](/docs/language-reference/keywords/break).</Rule>
  <Rule n="R8">A `while` is a statement. It does not produce a value. Use [`loop`](/docs/language-reference/keywords/loop) for a loop that hands out a value with `break`.</Rule>
</Rules>

## Example: continue expression

<Program
  file="step.ara"
  code={`pub fn main() u8 {
    var i: u8 = 0;
    var total: u8 = 0;
    while (i < 10) : (i += 1) {   // R3: runs even when \`continue\` fires
        if (i == 5) {
            continue;             // R2
        }
        total += i;
    }
    if (total == 40) return 0;    // 0+1+2+3+4+6+7+8+9
    return 1;
}`}
  output=""
  exit={0}
/>

## Example: draining an iterator

<Program
  file="drain.ara"
  code={`const Countdown = struct {
    const Self = @This();

    left: u8,

    fn next(self: *Self) ?u8 {
        if (self.left == 0) return null;   // R5: null ends the loop
        const value = self.left;
        self.left = self.left - 1;
        return value;
    }
};

pub fn main() u8 {
    var it = Countdown { .left = 4 };
    var sum: u8 = 0;
    while (it.next()) |n| {                 // R4
        sum = sum + n;
    }
    if (sum == 10) return 0;
    return 1;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | The condition is not a `bool`, or a captured condition is not an optional or error union | Compare explicitly, or capture from a `?T` / `E!T` |
| [`A3010`](/docs/language-reference/diagnostics) | `break` or `continue` outside any loop, or an unknown label | Put it inside a loop, or fix the label name |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/iterators-and-loops">Loops and iterators</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/for">for</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/loop">loop</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/break">break / continue</RelatedLink>
</Related>
