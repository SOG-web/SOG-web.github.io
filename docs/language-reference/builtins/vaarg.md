---
title: "@vaStart / @vaArg / @vaCopy / @vaEnd"
description: Read the extra arguments of a C variadic function.
sidebar:
  label: "@vaStart · @vaArg · @vaCopy · @vaEnd"
---

<RefHeader kind="Builtin · C interop" status="language.final-syntax" />

A *variadic* function takes a variable number of arguments after its fixed ones, like C's `printf`. These builtins mirror C's `va_start`, `va_arg`, `va_copy`, and `va_end`.

## Syntax

```ara
@vaStart(list, last_fixed_parameter)
@vaArg(list, T)           // -> T
@vaCopy(dst, src)
@vaEnd(list)
```

## Rules

<Rules>
  <Rule n="R1">The function is declared with `...` after its fixed parameters and exported for C: `export(.c, name = "...")`.</Rule>
  <Rule n="R2">`list` is a `c.va_list` local. Declare it with `var args: c.va_list = undefined;`.</Rule>
  <Rule n="R3">`@vaStart(list, last)` begins the walk. `last` is the final fixed parameter.</Rule>
  <Rule n="R4">`@vaArg(list, T)` reads the next argument as type `T` and advances. Ask for the type the caller actually passed. The compiler cannot check it.</Rule>
  <Rule n="R5">`@vaCopy(dst, src)` copies the walk position, so you can read ahead without losing your place.</Rule>
  <Rule n="R6">Every `@vaStart` or `@vaCopy` needs a matching `@vaEnd(list)`.</Rule>
</Rules>

## Example: a variadic sum for C

C is the caller here, so `main` only lets the file build on its own.

<Program
  file="sum.ara"
  code={`export(.c, name = "araba_sum")
fn sum(count: c_int, ...) c_int {
    var args: c.va_list = undefined;
    @vaStart(args, count);              // R3
    var total: c_int = 0;
    var i: c_int = 0;
    while (i < count) {
        total = total + @vaArg(args, c_int); // R4
        i = i + 1;
    }
    @vaEnd(args);                       // R6
    return total;
}

fn main() u8 {
    return 0;
}`}
  output=""
  exit={0}
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/c-interop-exporting">Exporting to C</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/c-interop">C interop</RelatedLink>
</Related>
