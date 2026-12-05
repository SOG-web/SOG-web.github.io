---
title: Operators
description: Every operator, its precedence, and how it groups, from the parser's own table.
sidebar:
  label: Operators
---

<RefHeader kind="Reference · Operators" />

## Syntax

```ara
a.b   a[i]   f(x)   p.*   x?   x.?          // postfix
!a   -a   ~a   &place   try x   move x      // prefix
a * b   a / b   a % b   a *% b   a *| b
a + b   a - b   a +% b   a -% b   a +| b   a -| b
a << n   a >> n   x as T   x as? T
a & b   a ^ b   a | b
a == b   a != b   a < b   a <= b   a > b   a >= b   x is T
a and b   a or b
lo..hi   lo..=hi
opt orelse fallback   eu catch fallback
x = v;   x += v;   x +%= v;   x +|= v;   x <<= n;
```

## Precedence

Highest first. Operators on one row have the same precedence. Binary rows group left to right except where noted.

| Level | Operators | Notes |
| --- | --- | --- |
| 1 (tightest) | `a.b`, `a[i]`, `a[lo..hi]`, `f(x)`, `p.*`, `x?`, `x.?` | Postfix. They chain: `db.find(id)?.name()?` |
| 2 | `!x`, `-x`, `~x`, `&x`, `try x`, `move x` | Prefix. The operand is a postfix expression, so `!a == b` is `(!a) == b` |
| 3 | `*`, `/`, `%`, `*%`, `*|` | Multiplicative |
| 4 | `+`, `-`, `+%`, `-%`, `+|`, `-|` | Additive |
| 5 | `<<`, `>>`, `as`, `as?` | Shifts and casts, same level |
| 6 | `&` | Bitwise and |
| 7 | `^` | Bitwise xor |
| 8 | `\|` | Bitwise or |
| 9 | `==`, `!=`, `<`, `<=`, `>`, `>=`, `is` | Comparison |
| 10 | `and` | Logical and, short-circuits |
| 11 | `or` | Logical or, short-circuits |
| 12 | `..`, `..=` | Range |
| 13 (loosest) | `orelse`, `catch` | **Right**-associative |
| not an expression | `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `+%=`, `-%=`, `*%=`, `+\|=`, `-\|=`, `*\|=`, `&=`, `\|=`, `^=`, `<<=`, `>>=` | Statements. They have no value |

## Rules

<Rules>
  <Rule n="R1">Bitwise `&`, `^`, `|` bind tighter than comparisons. `x & mask == 0` means `(x & mask) == 0`.</Rule>
  <Rule n="R2">`and` binds tighter than `or`, and both bind looser than comparison. `a or b and c` means `a or (b and c)`.</Rule>
  <Rule n="R3">`*`, `/`, `%` bind tighter than `+`, `-`. Shifts bind looser than `+`: `1 << 2 + 1` means `1 << (2 + 1)`.</Rule>
  <Rule n="R4">`as` sits at the shift level. `a + b as T` casts the sum, `(a + b) as T`, not just `b`. Parenthesize the operand you mean to cast.</Rule>
  <Rule n="R5">`orelse` and `catch` are the loosest binary operators and group to the right. `a orelse b + 1` is `a orelse (b + 1)`, and `a orelse b orelse c` is `a orelse (b orelse c)`.</Rule>
  <Rule n="R6">`+%`, `-%`, `*%` always wrap. `+|`, `-|`, `*|` always saturate. Plain `+`, `-`, `*` trap on overflow in checked builds and wrap under `--fast`, `--no-checked`, or `release-fast`. `/` and `%` have no wrapping or saturating form.</Rule>
  <Rule n="R7">Every arithmetic, wrapping, saturating, bitwise, and shift operator has a compound form: `x op= v` means `x = x op v`, with `x` evaluated once. The target must be a `var`. `_ += v` is rejected.</Rule>
  <Rule n="R8">Assignment is a statement. `x = y = 0` and `if ((x = 1) == 1)` do not parse.</Rule>
  <Rule n="R9">`&place` takes an address and `p.*` follows one. `p.*` is postfix, so `p.* + 1` reads through `p` and then adds.</Rule>
  <Rule n="R10">`lo..hi` is a half-open range and `lo..=hi` includes `hi`. Ranges are used in slicing (`a[1..3]`) and `for (0..n) |i|`.</Rule>
  <Rule n="R11">`and` and `or` short-circuit. They take `bool` operands. Bitwise `&`, `^`, `|` take integers.</Rule>
  <Rule n="R12">Mixed signed and unsigned operands are **A3009**. A shift count at or past the bit width is **A3004** when constant, and a panic at run time in a checked build.</Rule>
  <Rule n="R13">`==` and `!=` compare numbers, `bool`, `str`, `null` against any optional, and a bound error against `error.Case`. Two optionals, or a whole error union, are not comparable.</Rule>
</Rules>

## Example: grouping, wrapping, and fallbacks

<Program
  file="operators.ara"
  code={`pub fn main() u8 {
    if (2 + 3 * 4 != 14) return 1;           // R3

    const shifted: u8 = 1 << 2 + 1;          // R3: 1 << 3
    if (shifted != 8) return 2;

    const mask: u8 = 0b1100;
    if (mask & 0b0100 != 4) return 3;        // R1: (mask & 4) != 4 is false

    const t = true;
    const f = false;
    if (!(t or f and f)) return 4;           // R2

    const none: ?u8 = null;
    const v = none orelse 5 + 1;             // R5: none orelse (5 + 1)
    if (v != 6) return 5;

    const wrapped: u8 = 250 +% 10;           // R6
    const capped: u8 = 250 +| 10;
    if (wrapped != 4 or capped != 255) return 6;

    var n: u8 = 10;
    n += 5;                                  // R7
    n *= 2;
    n >>= 1;
    if (n != 15) return 7;

    var x: u8 = 3;
    const p = &x;                            // R9
    p.* = p.* + 1;
    if (x != 4) return 8;

    var count: u32 = 0;
    for (0..4) |i| {                         // R10
        _ = i;
        count += 1;
    }
    if (count != 4) return 9;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | Operand types are not compatible with the operator | Make both sides the same type or convert one explicitly |
| [`A3004`](/docs/language-reference/diagnostics) | Constant arithmetic overflows, or a constant shift count is too large | Widen the type, use `+%`/`+|`, or mask the count |
| [`A3003`](/docs/language-reference/diagnostics) | A constant does not fit its destination type | Use a wider type |

<CompilerSays
  file="main.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn main() u8 {
    const r = parse_digit('x');
    if (r == error.BadDigit) {
        return 5;
    }
    return 0;
}`}
  mark={12}
  error="A3009"
  message="operator requires integers, floats, or bools"
  help="make both sides use the same type or apply an explicit conversion"
  at="main.ara:12:9"
/>

<Related>
  <RelatedLink kind="Type" href="/docs/language-reference/types/integers">Integers</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/orelse">orelse</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/and">and / or</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/as">as</RelatedLink>
</Related>
