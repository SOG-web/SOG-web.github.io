---
title: Contracts & refinements
description: Conditions on a parameter that the compiler checks at each call, fallible blocks that return an error instead of trapping, and named refinement types that carry their own validator.
sidebar:
  label: Contracts & refinements
---

<ChapterHeader part="Part IV · Advanced" minutes={12} status="language.refinements" needs="Effects" needsHref="/docs/guide/effects" />

A **contract** is a condition a value must meet before a function accepts it.
Ara has two kinds. A `where` condition on a parameter is a static rule. The
compiler checks it at every call where it can, and it is an error when the rule
is false. A **refinement** is a new type that a validator guards. Every value of
that type has passed the check, and the check can fail at run time with an
ordinary error value you handle.

<Objectives>
  <li>write a `where` condition on a parameter</li>
  <li>tell when the compiler checks a condition and when the program does</li>
  <li>declare a named refinement and construct it with `try`</li>
</Objectives>

## A condition on a parameter

Write the condition after the parameter's type, inside the parameter list. The
function body can rely on it, and each call is checked against it.

<Program
  file="contracts.ara"
  code={`fn requirePositive(x: i32 where x > 0) i32 {
    return x;
}

fn digit(x: u8 where 0..=9) u8 {
    return x;
}

fn main() u8 {
    const checked_value = requirePositive(7);
    const checked_digit = digit(3);
    return @truncate(u8, checked_value) +% checked_digit;
}`}
  exit={10}
  note="7 + 3 is 10. Both arguments satisfy their conditions, so the calls compile with no extra code."
/>

A call that breaks the rule is rejected while the program is built:

<CompilerSays
  code={`fn digit(value: u8 where 0..=9) u8 {
    return value;
}

fn main() u8 {
    return digit(12);
}`}
  mark={1}
  error="A4020"
  message="where clause is false at this call site"
  help="satisfy the `where` predicate at the call site, widen the contract, or use an `@(checked)` entry that traps at runtime"
  at="main.ara:1:26"
/>

## A fallible block returns an error

Some checks need more than one line. Write them as a block after `where`. The
block returns an error value when the check fails. The function's error set
must include that error, so the caller has to handle it.

<Program
  file="listen.ara"
  code={`const PortError = error { PortZero };

fn listenOn(port: u16 where {
    if (port == 0) return error.PortZero;
}) PortError!u16 {
    return port;
}

fn readPortSetting() u16 {
    return 0;
}

fn main() u8 {
    const port = listenOn(readPortSetting()) catch {
        return 7;
    };
    return @truncate(u8, port);
}`}
  exit={7}
  note="The setting is 0, so the block returns error.PortZero. catch turns that error into exit status 7."
/>

When the argument is a literal, the compiler runs the block while it builds the
program. A failing literal is rejected at once:

<CompilerSays
  code={`const PortError = error { PortZero };

fn listenOn(port: u16 where {
    if (port == 0) return error.PortZero;
}) PortError!u16 {
    return port;
}

fn main() u8 {
    const port = listenOn(0) catch {
        return 1;
    };
    return @truncate(u8, port);
}`}
  mark={3}
  error="A4025"
  message="fallible constraint fails at compile time with error.PortZero"
  help="use an argument that satisfies the constraint, or construct the refinement explicitly and handle its error"
  at="main.ara:3:29"
/>

## Named refinements

A named refinement gives a value its own type, with a validator that decides
which values belong to it. Declare it with `refine`. The base type stays the
same, so a refinement costs nothing at run time. A value of the refinement type
is made with `R.new(...)`, which runs the validator and returns an error union.

<Program
  file="digit.ara"
  code={`const DigitError = error { TooBig };

const Digit = refine u8 {
    @effects(pure)
    fn validate(value: u8) DigitError!void {
        if (value > 9) return error.TooBig;
    }
};

fn readDigit(raw: u8) DigitError!u8 {
    const digit = try Digit.new(raw);
    const base: u8 = digit;
    return base;
}

fn main() u8 {
    const value = readDigit(7) catch {
        return 1;
    };
    return value * 6;
}`}
  exit={42}
  note="Digit.new(7) passes the validator, so try gives back a Digit. Assigning it to a u8 is allowed, because a refinement widens to its base type."
/>

Going the other way needs a check. A plain `u8` does not become a `Digit`
without one, and the error must be handled:

<CompilerSays
  code={`const DigitError = error { TooBig };

const Digit = refine u8 {
    @effects(pure)
    fn validate(value: u8) DigitError!void {
        if (value > 9) return error.TooBig;
    }
};

fn main() u8 {
    const raw: u8 = 4;
    const d: Digit = raw;
    return 0;
}`}
  mark={12}
  error="A4024"
  message="inserted refinement validation can fail, but the enclosing function cannot return an error"
  help="handle the validation error with `try`/`catch`, or add the validator's error to the enclosing function's declared error set"
  at="main.ara:12:22"
/>

Fix it by constructing the value with `try` in a function that returns the
validator's error, as `readDigit` does above.

<QuickCheck
  question="Inside main, which returns u8, you write const d: Digit = raw; where raw is a u8 holding 12. What is the result?"
  options={[
    "Nothing. Digit is only an alias for u8, so it never fails",
    "*The build fails with A4024: the validation error must be handled or returned",
    "The value is clipped to 9 and the program continues",
  ]}
  explain="A refinement's validator can fail at run time. The compiler wants that error handled, so the build stops until you add try, catch, or an error set."
  hint="A named refinement is a new type, not an alias. Only the constructor can produce it, and the constructor can return an error."
/>

<Recap>
- A `where` condition on a parameter is checked at each call. A false literal is a build error (`A4020`).
- A fallible block returns an error value. A literal that fails it is `A4025`.
- `refine` declares a named type with a validator. `R.new(value)` runs it and returns an error union.
- Going from a base value to a refinement needs a checked construction, so its error must be handled.
</Recap>

<NextUp prev="Effects" prevHref="/docs/guide/effects" next="Concurrency" nextHref="/docs/guide/concurrency" />

## Reference

- [Contracts and refinements](/docs/language-reference/contracts-and-refinements)
- [Language reference: generics and constraints](/docs/language-reference/surface#generics-and-constraints)
- [Diagnostics](/docs/language-reference/diagnostics)
