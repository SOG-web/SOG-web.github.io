---
title: "?T optionals"
description: A value that is either present or null, and the forms that unwrap it.
sidebar:
  label: "?T optionals"
---

<RefHeader kind="Type · Composite" />

## Syntax

```ara
?T                        // optional of T
?*T                       // optional pointer
const none: ?u8 = null;

value orelse fallback
if (opt) |v| { ... } else { ... }
while (iter.next()) |v| { ... }
opt == null
opt != null
opt.?                     // (payload, ok) tuple
```

## Rules

<Rules>
  <Rule n="R1">`?T` holds either a `T` or `null`. Use it when absence is an ordinary result. Use an error union when absence is a failure.</Rule>
  <Rule n="R2">A `T` converts to `?T` implicitly, and `null` converts to any `?T`.</Rule>
  <Rule n="R3">`opt orelse fallback` yields the payload, or `fallback` when `opt` is `null`. The fallback has the payload type, or it diverges (`return`, `break`, a `noreturn` call).</Rule>
  <Rule n="R4">`if (opt) |v| { ... }` runs the block with `v` bound to the payload when `opt` is not `null`. An `else` branch handles `null`.</Rule>
  <Rule n="R5">`while (opt_expr) |v| { ... }` repeats while the expression is not `null`, and ends on the first `null`.</Rule>
  <Rule n="R6">`== null` and `!= null` work on any optional type. Comparing two optionals with each other is not supported. Use `switch` on their payloads.</Rule>
  <Rule n="R7">`opt.?` does not trap. It yields a `(payload, ok)` tuple, where `ok` is `false` and the payload is zeroed when the value was `null`.</Rule>
  <Rule n="R8">`expr catch null`, where `expr` is an error union, discards the error and produces a `?T`.</Rule>
  <Rule n="R9">`orelse` is the loosest binary operator and groups to the right, so `a orelse b + 1` means `a orelse (b + 1)`.</Rule>
</Rules>

## Example: find with a fallback

<Program
  file="optional.ara"
  code={`fn find(items: []const u8, want: u8) ?usize {
    var i: usize = 0;
    while (i < items.len) {
        if (items[i] == want) {
            return i;                              // R2
        }
        i = i + 1;
    }
    return null;                                   // R2
}

pub fn main() u8 {
    const bytes: [3]u8 = [10, 20, 30];
    const hit = find(bytes[0..], 20) orelse 99;    // R3
    if (hit != 1) return 1;
    const miss = find(bytes[0..], 7) orelse 99;    // R3
    if (miss != 99) return 2;
    if (find(bytes[0..], 7) != null) return 3;     // R6

    var total: usize = 0;
    if (find(bytes[0..], 30)) |idx| {              // R4
        total = idx;
    }
    if (total != 2) return 4;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3009`](/docs/language-reference/diagnostics) | A fallback or comparison does not match the optional's payload type, or two optionals are compared | Give the fallback the payload type, compare against `null`, or use `switch` |

<Related>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/orelse">orelse</RelatedLink>
  <RelatedLink kind="Type" href="/docs/language-reference/types/error-unions">Error unions</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/errors-and-cleanup">Errors and cleanup</RelatedLink>
</Related>
