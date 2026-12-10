---
title: Functions
description: Declare and call functions, return a value on every path, use default arguments, and write small closures that capture what they need.
sidebar:
  label: Functions
---

<ChapterHeader part="Part I · Basics" minutes={12} status="language.final-syntax" needs="Values and types" needsHref="/docs/guide/basics" />

A **function** is a named piece of code that takes some values, called *parameters*, and gives
one back. You have already written one: `main`. This chapter covers how to declare
functions that return values, how the compiler checks that they do, how to let callers
omit arguments, and how to write a small unnamed function, a *closure*.

<Objectives>
  <li>declare a function with typed parameters and a return type</li>
  <li>return a value on every path, and fix the error when you forget one</li>
  <li>give trailing parameters defaults</li>
  <li>write a closure and say exactly what it captures</li>
</Objectives>

## Declaring a function

```ara
fn factorial(n: u16) u16 {
    if (n <= 1) {
        return 1;
    } else {
        return n * factorial(n - 1);
    }
}

fn observe() void {
    return; // a `void` function can still `return;` early
}
```

A declaration reads `fn name(parameters) return_type { body }`. Parameter types and the
return type are required, so a reader can see what a function takes and gives without
reading its body. A function may call itself, and every call is checked while compiling.
The reference page for the keyword is [`fn`](/docs/language-reference/keywords/fn).

The same declaration may optionally be written as a binding,
`const name = (parameters) return_type { body }`, with `pub` and attributes on the
left of `const` — at module scope, as a method, and on contract signatures. Both
spellings are the same declaration; `araba fmt` prints the `fn` spelling.

Unmarked parameters are **read-only borrows**, not copies. In `factorial(n)` the callee
reads `n` for the length of the call, and the caller keeps it. `mut` lends a parameter
for writing, and `move` hands ownership over. [Moves, drops, parameters](/docs/guide/memory/moves-and-drops)
teaches both.

A parameter may destructure its argument with the unified `{ ... }` pattern (OLA-2796):
`fn area({ x, y, .. }: Point) i32 { return x * y; }`. The parameter mode still governs
ownership — borrow by default, `move` to consume the fields, `mut` to borrow for
writing — and a `var` entry such as `{ var x, .. }: mut Point` binds a mutable local.
See [Pattern matching](/docs/guide/pattern-matching).

## Return a value on every path

A function whose return type is not `void` must return a value on every path through its
body. If the end of the body can be reached, the compiler stops:

<CompilerSays
  code={`fn sign(x: i32) i32 {
    if (x > 0) {
        return 1;
    }
}

fn main() u8 {
    return 0;
}`}
  mark={1}
  error="A3068"
  message="function can reach the end of its body without returning a value"
  help="return a value on every path that reaches the end of the body, or end that path with `unreachable` (or a `noreturn` call) if it cannot happen"
  at="main.ara:1:4"
/>

Add the missing `return`, or end an impossible path with `unreachable`. A path ends
safely in `return`, `unreachable`, a call to a `noreturn` function, or a `while (true)`
loop that nothing `break`s out of. A `void` function, a `noreturn` function, and an error
union or optional with a `void` payload (`E!void`, `?void`) may fall off the end.

A function body does not return its last expression on its own. Write `return`.

<QuickCheck
  question="A function returns `i32`. Its body is `if (x > 0) { return 1; }` and nothing else. What happens when `x` is 0?"
  options={[
    "It returns 0",
    "*The program does not compile: the end of the body is reachable without a return",
    "It returns whatever was in memory",
  ]}
  explain="Ara refuses to build a function that can fall off the end without a value. The compiler reports A3068."
/>

## Default arguments

Trailing parameters may have defaults. A caller may leave out only the final defaulted
arguments, never one in the middle:

<Program
  file="defaults.ara"
  code={`fn scale(value: i32, factor: i32 = 2, offset: i32 = 1) i32 {
    return value * factor + offset;
}

fn main() u8 {
    const a = scale(3);
    const b = scale(3, 4);
    const c = scale(3, 4, 5);
    return @truncate(u8, a + b + c);
}`}
  exit={37}
  note="7 + 13 + 17. Each call leaves out a different number of trailing arguments."
/>

Defaults also work through `dyn` interface dispatch. The default declared on the interface
method applies, whichever `impl` sits behind the value:

```ara
const Scaler = interface {
    fn scale(self: *const Self, factor: i32 = 2, offset: i32 = 1) i32;
};

const Base = struct { value: i32 };

impl Scaler for Base {
    fn scale(self: *const Base, factor: i32 = 2, offset: i32 = 1) i32 {
        return self.value * factor + offset;
    }
}

fn callDefault(value: *const dyn Scaler) i32 {
    return value.scale(); // the interface's own defaults apply
}
```

Defaults do **not** travel with a function value. The type `fn(i32, i32) i32` records only
parameter and return types. It does not remember which declaration it came from, and the
binding can be pointed at another function later:

```ara
fn scale(value: i32, factor: i32 = 2) i32 {
    return value * factor;
}

const f: fn(i32, i32) i32 = scale;
const r = f(3); // error: wrong number of function arguments
```

A call through a function value, or through a field that holds one, must pass every argument.
If defaults were baked in, they would apply to the wrong function the moment the field was
reassigned to another one.

<ComingFrom
  rust="Rust has no default arguments. Ara's are trailing-only and come from the declaration you call."
  zig="Zig has no default parameters, so the trailing `= value` form is new. The function-value rule follows from the type system: a `fn(...)` type holds only parameter and return types."
  c="C has no default arguments. Every call supplies every parameter."
  cpp="C++ also loses default arguments through a function pointer. Ara states the rule up front and checks every call."
/>

## Closures

A **closure** is a small function written inline, without a name. Its form is
`|captures; parameters| body`. When it captures nothing, the `;` and the capture list go away:

<Program
  file="closures.ara"
  code={`fn main() u8 {
    const add = |x: i32, y: i32| x + y;
    const n: i32 = 10;
    const add_n = |n; x: i32| x + n;
    var total: i32 = 0;
    const add_to_total = |total_ptr: *i32, x: i32| { total_ptr.* = total_ptr.* + x; };
    add_to_total(&total, 5);
    return @truncate(u8, add(n, 0) + add_n(20) + total + 7);
}`}
  exit={52}
  note="10 + 30 + 5 + 7. The closure `add_n` copied `n` when it was created."
/>

A captured name is a **copy** of the value at the moment the closure is made. Nothing is
captured implicitly: a name the body uses that is neither a parameter nor in the capture
list is a compile error. To change a variable that belongs to the caller, capture or pass a
pointer to it, as `add_to_total` does.

A value whose type needs cleanup, a `drop fn`, can be captured only with `move`:

```ara
const consume = |move buffer;| drop(buffer);
```

A closure that captures nothing converts to a plain `fn(...)` value. A closure that
captures values is a separate callable object, and it does not.
[Closures & callables](/docs/guide/closures-and-callables) goes further.

<Recap>
- `fn name(p: T) R { ... }` declares a function. Parameter and return types are required.
- A non-`void` function must return on every path, or the compiler reports `A3068`.
- Trailing parameters can have defaults. They do not survive a function value.
- A closure is `|captures; params| body`. It captures copies, and only what you list.
</Recap>

<NextUp prev="Values and types" prevHref="/docs/guide/basics" next="Control flow" nextHref="/docs/guide/basics-control-flow" />
