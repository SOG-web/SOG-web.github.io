---
title: test
description: Declare a named test next to the code it checks, and run it with araba test.
sidebar:
  label: test
---

<RefHeader kind="Keyword · Declaration" status="language.final-syntax" />

## Syntax

```ara
const testing = @import("std.testing");

test "name of the test" {
    testing.expect(condition);
    testing.expectEqual(T, expected, actual);
}
```

## Rules

<Rules>
  <Rule n="R1">`test "name" { ... }` is a declaration in a source container. The name is a string literal and identifies the test in reports and `--filter`.</Rule>
  <Rule n="R2">A test is not part of the normal program. A build with `main` ignores it, and `araba test` compiles and runs it.</Rule>
  <Rule n="R3">A test passes when its body finishes. A failed `std.testing` check, such as `expect`, `expectEqual`, `expectEqualSlices`, or `expectErr`, prints the call site and fails that test only.</Rule>
  <Rule n="R4">Each test runs in its own process, so one failing or panicking test does not stop the others.</Rule>
  <Rule n="R5">A test belongs to the container that declares it. Tests in imported containers do not run, and they do not widen what production code loads.</Rule>
  <Rule n="R6">Leak checking is opt-in. Wrap the allocator in `TrackingAllocator` and call `expectNoLeak` before the test returns.</Rule>
</Rules>

## Example: a small test file

This file has tests and no `main`. Run it with `araba test counter.ara`.

<Program
  file="counter.ara"
  code={`const testing = @import("std.testing");

fn add(a: i32, b: i32) i32 {
    return a + b;
}

test "add works" {
    testing.expectEqual(i32, 42, add(40, 2));
}

test "for sums a range" {
    var total: usize = 0;
    for (0..5) |i| {
        total = total + i;
    }
    testing.expectEqual(usize, 10, total);
}`}
  command="araba test counter.ara"
  output=""
  exit={0}
/>

Useful runner options:

| Command | Effect |
| --- | --- |
| `araba test file.ara` | Run every test in the file |
| `araba test --filter text file.ara` | Run tests whose name contains `text` |
| `araba test --list file.ara` | List tests without compiling |
| `araba test --format=json file.ara` | One JSON report |
| `araba test` | Discover tests under `src/` and `tests/` of the package |

## Diagnostics

A `test` body is ordinary code, so it gets the same diagnostics as any function. There is no code specific to `test`.

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/developer-tools">Developer tools: testing</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/defer">defer / errdefer</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/for">for</RelatedLink>
</Related>
