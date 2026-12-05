---
title: Loops & iterators
description: Loop over ranges, arrays, and slices with for, write your own iterator, and use while continue expressions and labeled break and continue.
sidebar:
  label: Loops & iterators
---

<ChapterHeader part="Part I · Basics" minutes={9} status="language.control-flow" needs="Switch & patterns" needsHref="/docs/guide/pattern-matching" />

Use `for` to visit every item in a range, an array, a slice, or any type that provides its
own iterator. `while` and `loop` cover repetition that does not walk a collection. An
**iterator** is a value that hands out items one at a time until it runs out. This chapter
shows each form and how to write your own iterator. The first look at loops is
[Control flow](/docs/guide/basics-control-flow). The complete rules are on the
[`for`](/docs/language-reference/keywords/for), [`while`](/docs/language-reference/keywords/while),
[`loop`](/docs/language-reference/keywords/loop), and [`break`](/docs/language-reference/keywords/break)
pages.

<Objectives>
  <li>loop over a range, an array, or a slice with `for`</li>
  <li>write a custom iterator with `next` and `into_iterator`</li>
  <li>use a `while` continue expression and labeled loops</li>
</Objectives>

## Range loops

Range loops bind the index as `usize`. Endpoints may be compile-time literals, or
runtime expressions such as variables, parameters, and fields. Each endpoint must be
an integer that converts to `usize`:

<Program
  file="range.ara"
  code={`fn main() u8 {
    var total: usize = 0;
    for (0..=10) |i| {
        total = total + i;
    }
    return @truncate(u8, total);
}`}
  exit={55}
  note="`0..=10` includes the end. The half-open `0..10` would stop at 9."
/>

| Form | Meaning |
| --- | --- |
| `for (0..10) \|i\| { ... }` | Half-open range. `i` runs from 0 to 9. |
| `for (0..=10) \|i\| { ... }` | Inclusive range. `i` runs from 0 to 10. |
| `for (0..limit) \|i\| { ... }` | Runtime upper bound. |
| `for (start..end) \|i\| { ... }` | Both endpoints are runtime values. |

```ara
fn count_to(limit: usize) void {
    for (0..limit) |i| {
        _ = i;
    }
}

fn span(start: usize, end: usize) void {
    for (start..end) |i| {
        _ = i;
    }
}
```

When you iterate a slice or an array and add its elements into a narrower integer,
remember the range index is `usize`. Widen the element with `as` before you add it.

## Arrays and slices

A `for` over an array or slice binds each element by value:

```ara
const numbers: [4]i32 = [10, 20, 30, 40];

for (numbers) |val| {
    // val is i32
}
```

## Custom iterators

Any type can work in a `for` loop, as long as it provides the methods of the
`Iterator` and `IntoIterator` protocol. A **`next`** method returns `?T`: the next
item, or `null` when the sequence is done. An **`into_iterator`** method returns the
iterator that `for` will drive.

```ara
const StepIterator = struct {
    const Self = @This();

    current: i32,
    limit: i32,
    step: i32,

    fn next(self: *Self) ?i32 {
        if (self.current >= self.limit) {
            return null;
        }
        const val = self.current;
        self.current = self.current + self.step;
        return val;
    }
};

const Stepper = struct {
    const Self = @This();

    start: i32,
    limit: i32,
    step: i32,

    fn into_iterator(self: *const Self) StepIterator {
        return StepIterator {
            .current = self.start,
            .limit = self.limit,
            .step = self.step,
        };
    }
};
```

Use it the same way as a range:

<Program
  file="stepper.ara"
  code={`const StepIterator = struct {
    const Self = @This();

    current: i32,
    limit: i32,
    step: i32,

    fn next(self: *Self) ?i32 {
        if (self.current >= self.limit) {
            return null;
        }
        const val = self.current;
        self.current = self.current + self.step;
        return val;
    }
};

const Stepper = struct {
    const Self = @This();

    start: i32,
    limit: i32,
    step: i32,

    fn into_iterator(self: *const Self) StepIterator {
        return .{
            .current = self.start,
            .limit = self.limit,
            .step = self.step,
        };
    }
};

fn main() u8 {
    const range: Stepper = .{ .start = 0, .limit = 20, .step = 5 };
    var total: i32 = 0;
    for (range) |num| {
        total = total + num;
    }
    return @truncate(u8, total);
}`}
  exit={30}
  note="The loop visits 0, 5, 10, and 15. Their sum is 30."
/>

The `for` loop calls `into_iterator` once, then calls `next` until it returns `null`.

<ComingFrom
  rust="Rust's `Iterator` trait returns `Option<T>` from `next`. Ara's `next` returns `?T`, which is the same idea with a different spelling for absence."
  zig="Zig's `for` also takes ranges and slices. Ara's `for` additionally calls `into_iterator` and `next` on your own types."
  c="C has no iterator protocol. A loop over a custom sequence is written out by hand with an index or a pointer."
/>

## Iterator adapters

`std.collections.iter` provides lazy adapters. An adapter wraps any type with a
`next` method, including `RangeIter` and `SliceIter`. Each adapter also implements
`IntoIterator`, so `for` works on it directly:

<Program
  file="adapters.ara"
  code={`const iter = @import("std.collections.iter");

fn double(x: usize) usize {
    return x * 2;
}

fn is_even(x: usize) bool {
    return x % 2 == 0;
}

fn main() u8 {
    var total: usize = 0;
    var r: iter.RangeIter = iter.range(0, 10);
    const mapped = iter.map(iter.RangeIter, usize, usize, r, double);
    for (mapped) |x| {
        total = total + x;
    }

    var r2: iter.RangeIter = iter.range(0, 10);
    const filtered = iter.filter(iter.RangeIter, usize, r2, is_even);
    for (filtered) |x| {
        total = total + x;
    }
    return @truncate(u8, total);
}`}
  exit={110}
  note="The mapped values sum to 90 (0, 2, … 18). The even values below 10 sum to 20."
/>

The other adapters are `enumerate`, `take`, `skip`, and `zip`. The consumers are
`count`, `fold`, `any`, `all`, and `find`.

Adapter constructors that cannot infer every type take the compile-time type
arguments as ordinary leading arguments, as `map(I, T, U, ...)` does above. The
transforms are function values of type `fn(T) U` or `fn(T) bool`. A closure literal
that captures nothing converts to that function type. A closure that captures
values is a separate callable struct. These parameters do not accept it.

## `while` continue expressions

A `while` loop may carry a continue expression, which runs on every `continue`. That
includes the implicit `continue` at the end of the body, just before the condition
is checked again. The clause is one statement: an assignment, plain or compound such
as `i += 1`, or an expression:

<Program
  file="continue.ara"
  code={`fn main() u8 {
    var i: u8 = 0;
    var total: u8 = 0;
    while (i < 10) : (i += 1) {
        if (i == 5) {
            continue;
        }
        total += i;
    }
    return total;
}`}
  exit={40}
  note="The loop sums 0 through 9, skipping 5. The continue expression still runs for 5, so the loop always ends."
/>

The clause combines with captures, as in `while (iter.next()) |item| : (count += 1) { ... }`.

For index iteration, `for (0..n) |i|` is usually clearer. Use the continue
expression when the update is tightly coupled to the loop, or when you port Zig code.

## Labeled loops

A loop can carry a label. `break :label` and `continue :label` then target that
loop from inside a nested loop:

<Program
  file="labels.ara"
  code={`fn main() u8 {
    var found: u8 = 0;
    outer: for (0..10) |x| {
        for (0..10) |y| {
            if (x * y > 25) {
                found = @truncate(u8, x);
                break :outer;
            }
            if (x == y) {
                continue :outer;
            }
        }
    }
    return found;
}`}
  exit={6}
  note="`continue :outer` skips the rest of the inner loop when x equals y. The first x with x * y > 25 is 6, at y = 5."
/>

## A common mistake: a signed range bound

A range loop needs an endpoint that converts to `usize`. A signed `i32` does not
convert implicitly, so the compiler reports `A3009`:

<CompilerSays
  code={`fn count(n: i32) u8 {
    var total: u8 = 0;
    for (0..n) |i| {
        total += 1;
    }
    return total;
}

fn main() u8 {
    return count(3);
}`}
  mark={3}
  error="A3009"
  message="signedness mismatch; cast with `as` when lossless, or `@intCast`/`@truncate`/`@saturate` when narrowing"
  help="make both sides use the same type or apply an explicit conversion"
  at="main.ara:3:13"
/>

Change the parameter to `usize`, or convert the value once with `@intCast`, which
returns `?usize`. Converting at the boundary keeps the loop body free of casts.

<QuickCheck
  question="A `while` loop has a continue expression `: (i += 1)`, and the body runs `continue` on every iteration. How many times does `i` increase?"
  options={[
    "Never. `continue` skips the update.",
    "*Once per iteration, including iterations that continue.",
    "Only once, at the end of the loop.",
  ]}
  explain="The continue expression runs on every `continue`, and at the end of every normal iteration."
/>

<Recap>
- `for` loops over ranges and collections. Range indices are `usize`.
- A custom iterator returns `?T` from `next`. `for` calls `into_iterator` once.
- `while` can have a continue expression, and loops can carry labels for `break` and `continue`.
</Recap>

<NextUp prev="switch & patterns" prevHref="/docs/guide/pattern-matching" next="Errors & cleanup" nextHref="/docs/guide/errors-and-cleanup" />
