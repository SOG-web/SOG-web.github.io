---
title: Control flow
description: Choose between paths with if, repeat work with while, loop, and for, and produce a value from a block with a label.
sidebar:
  label: Control flow
---

<ChapterHeader part="Part I · Basics" minutes={10} status="language.control-flow" needs="Functions" needsHref="/docs/guide/basics-functions" />

Control flow decides which code runs, and how many times. Ara has `if` to pick a path,
`while`, `loop`, and `for` to repeat, and `switch` to pick among many values (the
[next chapters](/docs/guide/pattern-matching) cover it in depth). This chapter shows the
everyday forms, and how a block can hand back a value.

<Objectives>
  <li>choose a path with `if` and `else`, and use `if` as a value</li>
  <li>repeat with `while`, `loop`, and `for`</li>
  <li>leave a loop early with `break`, or skip ahead with `continue`</li>
  <li>produce a value from a labeled block</li>
</Objectives>

## Choosing with `if`

An `if` runs one block when its condition is true, and an optional `else` block when it is
not. The condition is in parentheses and must be a `bool`. A number is not a condition:

<Program
  file="branch.ara"
  code={`fn describe(n: i32) u8 {
    if (n < 0) {
        return 1;
    } else if (n == 0) {
        return 2;
    } else {
        return 3;
    }
}

fn main() u8 {
    return describe(-5) * 10 + describe(0) * 10 + describe(9) * 4 - 6;
}`}
  exit={36}
  note="10 + 20 + 12 - 6. The first `if` that is true runs, and the rest are skipped."
/>

A single statement can omit the braces — `if (t2 > t1) elapsed = t2 - t1;` — with no `;` before an `else`. Use braces as soon as the body needs more than one statement.

The reference page is [`if`](/docs/language-reference/keywords/if).

When one path is known to be rare — the empty-order error branch, say — say so with `@branchHint(.cold)` as the first statement of that branch. `.likely`, `.unlikely`, `.cold`, and `.unpredictable` are also accepted at the head of switch arms and loop bodies, and `.cold` at the head of a function body marks the whole function cold. Hints change only code layout and branch weights, never what the program computes; a hint anywhere else is an error. See [`@branchHint`](/docs/language-reference/builtins/branchhint).

## Repeating with `while`

`while (condition) { ... }` runs its body again and again for as long as the condition holds.
`break` leaves the loop. `continue` jumps to the next round. A `while` may also carry a
**continue expression**, written `while (cond) : (step) { ... }`. It runs after every round,
including a round that ended with `continue`, so the counter always moves on. `loop { ... }` is a
loop with no condition. It runs until a `break`:

<Program
  file="control.ara"
  code={`fn main() u8 {
    var i = 0;
    var sum = 0;
    while (i < 5) : (i += 1) {
        sum += i;
    }

    var n = 0;
    var result = 0;
    loop {
        n += 1;
        if (n < 6) {
            continue;
        }
        result = 42;
        break;
    }
    return result;
}`}
  exit={42}
  note="The first loop sums 0 to 4. The second runs until `n` reaches 6."
/>

The keyword pages are [`while`](/docs/language-reference/keywords/while),
[`loop`](/docs/language-reference/keywords/loop), and
[`break`](/docs/language-reference/keywords/break).

## Repeating with `for`

`for (items) |item| { ... }` visits every element of a collection, or every number in a
**range**. A range is written `start..end` and stops before `end`. Add `=` to include it:
`start..=end`. The loop variable is a `usize`, an unsigned integer as wide as a pointer.
That is the type of an array index:

<Program
  file="sum.ara"
  code={`fn sum(n: usize) u8 {
    var total: usize = 0;
    for (0..n) |i| {
        total = total + i;
    }
    const values: [4]u8 = [10, 20, 30, 40];
    for (values[1..3]) |v| {
        total = total + (v as usize);
    }
    return @truncate(u8, total);
}

fn main() u8 {
    return sum(4);
}`}
  exit={56}
  note="0 + 1 + 2 + 3 from the range, then 20 + 30 from the slice."
/>

[Loops and iterators](/docs/guide/iterators-and-loops) shows custom iterators, adapters, and labels. The
keyword page is [`for`](/docs/language-reference/keywords/for).

<QuickCheck
  question="What numbers does `for (0..4) |i|` visit?"
  options={[
    "1, 2, 3, 4",
    "*0, 1, 2, 3",
    "0, 1, 2, 3, 4",
  ]}
  explain="A range stops before its end. Write `0..=4` to include 4."
/>

## A block that produces a value

A function body does not return its last expression, but three forms do produce a value you
can bind to a name:

```ara
const larger = if (left > right) left else right;

const total = compute: {
    const a = 3;
    const b = 4;
    break :compute a + b;
};

const ten = loop {
    break 10;
};
```

- An `if` used as a value needs an `else`, so every path has a value.
- A **labeled block**, `name: { ... }`, hands its value out with `break :name value;`. Every path that
  reaches the end must `break :name value` or leave the function. Falling off the end is a
  type error.
- A `loop` hands out the value of the `break` that ends it.

## Choosing among many values with `switch`

When a value can be one of many things, `switch` is clearer than a chain of `if`. It is
exhaustive, so the compiler rejects one that forgets a case. It is an expression, so it
produces a value:

```ara
fn kind(s: []const u8) u8 {
    return switch (s) {
        "ok" => 1,
        "err" => 2,
        _ => 3,
    };
}
```

Ara has no `match`. The patterns are in [Switch, patterns and destructuring](/docs/guide/pattern-matching),
and the keyword page is [`switch`](/docs/language-reference/keywords/switch).

<Recap>
- `if (cond) { ... } else { ... }` picks a path. The condition must be a `bool`.
- `while`, `loop`, and `for` repeat. `break` leaves and `continue` skips ahead.
- `0..n` stops before `n`. `0..=n` includes it. The loop variable is a `usize`.
- An `if` with an `else`, a labeled block, and a `loop` can each produce a value.
</Recap>

<NextUp prev="Functions" prevHref="/docs/guide/basics-functions" next="Structs & methods" nextHref="/docs/guide/structs-and-methods" />
