---
title: Effects
description: What an effect is, how the compiler infers each function's effects, how an @effects(...) ceiling limits them, and how trust shows up as unsafe.
sidebar:
  label: Effects
---

<ChapterHeader part="Part IV · Advanced" minutes={10} needs="Compile time" needsHref="/docs/guide/comptime" />

An **effect** is something a function does that the caller can see: it may
allocate memory, print, trap, block, or step outside the checked language with
`trust`. The compiler works out the effects of every function for you. You can
also write an `@effects(...)` line that sets a limit, and the compiler checks
that the body stays inside it. This page shows both, and how to read the error
when a body goes past its limit.

<Objectives>
  <li>name the effect kinds a function can have</li>
  <li>add an `@effects(...)` ceiling and read the error when it is broken</li>
  <li>find every `trust` block as an `unsafe` effect</li>
</Objectives>

## Every function has effects

You do not write effects to get them. The compiler reads each body and records
what it does, including what the functions it calls do. A helper with no
effects is simply pure. Writing `@effects(pure)` on the caller turns that fact
into a promise the compiler checks.

<Program
  file="checksum.ara"
  code={`fn bump(value: u8) u8 {
    return value + 1;
}

@effects(pure)
fn checksum(value: u8) u8 {
    return bump(value) * 2;
}

fn main() u8 {
    return checksum(20);
}`}
  exit={42}
  note="bump does nothing observable, so checksum keeps the promise that it is pure. (20 + 1) * 2 is 42."
/>

## A ceiling is a promise the compiler checks

`@effects(pure)` says the function has no effects at all. A helper that can
trap with `unreachable` has the `panic` effect, so calling it breaks the
promise. The error points at the call that carries the effect:

<CompilerSays
  code={`fn fail_fast(value: u8) u8 {
    if (value > 100) {
        unreachable;
    }
    return value;
}

@effects(pure)
fn checksum(value: u8) u8 {
    return fail_fast(value) + 1;
}

fn main() u8 {
    return checksum(20);
}`}
  mark={10}
  error="A4010"
  message="`panic` is not allowed by the declared `@effects(...)`"
  help="remove the offending call, provide a buffer/allocator explicitly, or drop the `no_*` entry and document the effect"
  at="main.ara:10:12"
/>

The line that names the ceiling is shown as a note in the full error output. The
repair is to remove the effect from the body, or to drop the ceiling if the
function really needs it.

## The effect kinds

A function's effects are a set drawn from this list. `pure` is the empty set.

| Effect | Meaning |
| --- | --- |
| `alloc` | may allocate memory |
| `free` | may release memory |
| `io` | may do observable I/O, such as a console write |
| `panic` | may trap or abort, such as `unreachable` |
| `async` | may suspend or await |
| `block` | may block the thread |
| `atomic` | may perform atomic operations |
| `unsafe` | may step outside checked code, such as a `trust` block |
| `nondet` | may read nondeterministic state |

Write a ceiling with the names above, or with `no_` in front of a name to
promise that the effect is absent. `@effects(no_alloc, no_panic)` says the
function neither allocates nor traps. `@effects(pure)` is a shorthand for
forbidding every effect.

## trust shows up as unsafe

A `trust` block tells the compiler that you have checked something it cannot
check. That step is an `unsafe` effect, and it spreads to every caller. Any
function that calls it inherits `unsafe`, so a `no_unsafe` ceiling catches the
whole chain:

<Program
  file="peek.ara"
  code={`fn peek(value: *const u8) u8 {
    return trust { value.* };
}

fn main() u8 {
    var n: u8 = 9;
    return peek(&n);
}`}
  exit={9}
  note="peek has no ceiling, so its unsafe effect is allowed. The trust block only asserts that the pointer is valid."
/>

Now the same helper is called from a function that forbids `unsafe`:

<CompilerSays
  code={`fn peek(value: *const u8) u8 {
    return trust { value.* };
}

@effects(no_unsafe)
fn checksum(value: u8) u8 {
    var n = value;
    return peek(&n);
}

fn main() u8 {
    return checksum(20);
}`}
  mark={8}
  error="A4010"
  message="`unsafe` is not allowed by the declared `@effects(...)`"
  help="remove the offending call, provide a buffer/allocator explicitly, or drop the `no_*` entry and document the effect"
  at="main.ara:8:12"
/>

This makes `trust` easy to audit. Search for `trust` to find every place where
you vouch for something. A function marked `@effects(no_unsafe)` cannot reach
one of those places, so the compiler checks that claim for you.

Effects also cross indirect calls. A `dyn` interface method can declare an
`@effects(...)` line, and every call through it carries that line. Function
values carry the line of the function they refer to. The compiler checks both
at the call or the conversion, and reports them with the same error code.

<QuickCheck
  question="A function is marked @effects(pure). Its body calls a helper that can trap with unreachable. What happens?"
  options={[
    "It compiles, because trapping is not an effect",
    "*The build fails with A4010: panic is not allowed by the declared @effects(...)",
    "The trap is removed, and the function stays pure",
  ]}
  explain="A trap is the panic effect. A pure ceiling forbids every effect, so the call is an error at the call site."
  hint="The check is transitive: the helper's effects count, even when the helper itself is not marked."
/>

<Recap>
- The compiler infers the effects of every function. You do not have to write them.
- `@effects(...)` is a ceiling. The compiler checks the body against it and reports `A4010`.
- `pure` forbids every effect. `no_` in front of a name forbids just that effect.
- A `trust` block is an `unsafe` effect, and callers inherit it.
</Recap>

<NextUp prev="Compile time" prevHref="/docs/guide/comptime" next="Contracts & refinements" nextHref="/docs/guide/contracts" />

## Reference

- [Effects and capabilities](/docs/language-reference/effects)
- [Language reference: declaration attributes](/docs/language-reference/surface#declaration-attributes)
- [Diagnostics](/docs/language-reference/diagnostics)
