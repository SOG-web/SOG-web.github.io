---
title: "error"
description: Declare a named set of failure cases, and combine sets from other sets.
sidebar:
  label: error
---

<RefHeader kind="Keyword · Declaration" status="language.control-flow" />

## Syntax

```ara
const ParseError = error { Empty, BadDigit };

const CodecError = error(AllocError, DecodeError) {
    BadMagic,
};

fn parse(byte: u8) ParseError!u8 { ... }   // error union: a u8 or a ParseError
fn helper() !u8 { ... }                    // inferred set, private functions only

return error.BadDigit;
```

## Rules

<Rules>
  <Rule n="R1">`const Name = error { A, B };` declares an error set. Cases are bare names, used as `error.A`.</Rule>
  <Rule n="R2">`E!T` is an error union: the function returns a `T` or an error from `E`. Handle it with `catch`, or forward it with `try` or the postfix `?`.</Rule>
  <Rule n="R3">`error(Base1, Base2) { Extra }` composes sets. The effective set is the union of the bases and the extra cases. A name that appears in two bases is one case.</Rule>
  <Rule n="R4">A composite set must not name itself through its bases, and every base must itself be an error set.</Rule>
  <Rule n="R5">`try` accepts any error set that is a subset of the declared set of the function it appears in. `anyerror` is an explicit open set and is never the default.</Rule>
  <Rule n="R6">A `switch` over a captured error must cover every case in the effective set exactly once.</Rule>
  <Rule n="R7">A `pub` function must name its error set or use `anyerror!T`. An inferred `!T` is allowed only on private functions (**A3014**).</Rule>
  <Rule n="R8">Comparing a whole error union with `error.Case` is a type error. Compare the captured error: `catch |err| { if (err == error.Case) ... }`.</Rule>
</Rules>

## Example: composing sets

<Program
  file="codec.ara"
  code={`const AllocError = error { OutOfMemory };
const DecodeError = error { BadDigit, Empty };

const CodecError = error(AllocError, DecodeError) {   // R3
    BadMagic,
};

fn decode(bytes: []const u8) CodecError!u8 {
    if (bytes.len == 0) return error.Empty;
    if (bytes[0] != 0xA5) return error.BadMagic;
    if (bytes[0] < 48 or bytes[0] > 57) return error.BadDigit;
    return bytes[0] - '0';
}

pub fn main() u8 {
    const bytes = [0xA5];
    const code: u8 = decode(bytes[0..]) catch |err| switch (err) {   // R6
        error.OutOfMemory => 1,
        error.BadDigit => 3,
        error.Empty => 4,
        error.BadMagic => 5,
    };
    if (code != 3) return 1;   // 0xA5 passes the magic check, then fails as a digit
    return 0;
}`}
  output=""
  exit={0}
/>

## Example: try forwards, catch handles

<Program
  file="forward.ara"
  code={`const ParseError = error { Empty, BadDigit };

fn parse_digit(byte: u8) ParseError!u8 {
    if (byte < '0' or byte > '9') {
        return error.BadDigit;
    }
    return byte - '0';
}

fn read_value(byte: u8) ParseError!u8 {
    return try parse_digit(byte);          // R2: forward the error
}

pub fn main() u8 {
    const good = read_value('7') catch 0;
    if (good != 7) return 1;
    const bad = read_value('x') catch |err| {
        if (err == error.BadDigit) {       // R8: compare the captured error
            return 0;
        }
        return 2;
    };
    _ = bad;
    return 3;                              // not reached: the catch block returns
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3014`](/docs/language-reference/diagnostics) | `pub` function with an inferred error set | Name the error set or use `anyerror!T` |
| [`A3019`](/docs/language-reference/diagnostics) | `try` applied outside a compatible error-union function | Use `try` on an error union inside a function that returns a compatible one |
| [`A3016`](/docs/language-reference/diagnostics) | `switch` over errors misses a case | List every effective case |
| [`A3020`](/docs/language-reference/diagnostics) | Case is not in the error set | Use a case the set declares |

<CompilerSays
  file="main.ara"
  code={`pub fn risky() !u8 {
    return 1;
}`}
  mark={1}
  error="A3014"
  message="public functions must name an error set or use anyerror!T"
  at="main.ara:1:16"
/>

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/errors-and-cleanup">Errors and cleanup</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/try">try / catch</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/defer">defer / errdefer</RelatedLink>
</Related>
