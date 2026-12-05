---
title: "Testing with test blocks"
description: "Write test blocks beside your code, run one file or a whole package with araba test, pick tests with --filter and --list, and check that bad code fails to compile."
sidebar:
  label: Testing
---

<ChapterHeader part="Build" minutes={7} />

Ara tests are ordinary functions marked with the word `test`. You put them in
the same language as the rest of your code, with no separate framework to set
up. `araba test` finds them, runs each one in its own process, and reports the
results.

<Objectives>
  <li>write a `test "name" { }` block with assertions</li>
  <li>run one file, or every test in a package</li>
  <li>select tests with `--filter` and `--list`</li>
  <li>check that a piece of code is rejected by the compiler</li>
</Objectives>

## Write a test block

A test block is a file of its own, and it has no `main`. Put the function you want
to test, then one `test` block per behavior:

<Program
  kind="fragment"
  file="add.ara"
  command="araba test --list add.ara"
  output={`add works
add handles negatives
2 tests found
2 tests found across 1 suite`}
  code={`const testing = @import("std.testing.testing");

fn add(a: i32, b: i32) i32 {
    return a + b;
}

test "add works" {
    testing.expectEqual(i32, 42, add(40, 2));
}

test "add handles negatives" {
    testing.expectEqual(i32, -1, add(2, -3));
}`}
/>

`testing.expectEqual(i32, 42, add(40, 2))` asserts that the two values are equal.
The first argument is the type to compare as. Other assertions in `std.testing`
include `expect` and `expectEqualSlices`.

A file that has both a `main` and test blocks is rejected:

```text
error: 'app.ara' declares both `main` and test blocks; move tests into their own file
```

Put your tests in a file without `main`, next to the code they test.

## Run a file

Run `araba test` with a path. It runs every test in the file and prints the
summary:

```sh
araba test add.ara
```

Each test runs in a fresh process. A failing assertion or a panic stops only
that test, and the rest still run. The summary counts passed, failed, panicked
and not-run tests separately. A failed `expect` shows its message and the
`file:line:column` where it was called.

| Exit status | Meaning |
| --- | --- |
| `0` | All tests passed, or `--list` finished. |
| `1` | A test failed, panicked, or did not run. |
| `2` | A usage error, or a filter that matched nothing. |

Use `--quiet` to hide the output of passing tests. Failures always stay visible.
Use `--format=json` to get one JSON report on stderr instead of human output.

## Pick tests with --filter and --list

`--list` shows the tests without compiling or running them. `--filter` keeps only
the tests whose names contain the text you give:

```sh
araba test --filter negatives --list add.ara
```

```text
add handles negatives
1 test found
1 test found across 1 suite
```

If nothing matches, the command says so and exits with status `2`:

```sh
araba test --filter nothing add.ara
```

```text
no tests match filter 'nothing'
no test suites found in 'add.ara'
```

## Test a package

With no path, `araba test` finds the package from its `araba.aon` and looks for
test blocks in the `.ara` files under `src/` and `tests/`. Run it from anywhere
inside the package:

<FileTree tree={`my-app
  araba.aon
  src
    main.ara
  tests
    answer.ara     # test blocks, no main`} />

```sh
araba test --list
```

```text
./tests/answer.ara: answer is 42
1 test found across 1 suite
```

`araba build test` runs the same discovery as a build step. The build also runs
any test suites you declared yourself in [build.ara](/docs/build/build-scripts).

## Check that bad code does not compile

Some rules are enforced by the compiler, so the right test is a program that must
fail. Tag the file with `araba-test:` directives. The runner then passes when the
compiler rejects the program with the code, line and column you name:

```ara
// araba-test: compile-fail
// araba-test: expect-code=A3003
// araba-test: expect-line=7
// araba-test: expect-column=12

fn main() u8 {
    return 256;
}
```

```sh
araba test range.ara
```

```text
compile-fail ok: 'range.ara' → A3003

=== Test Summary ===
Suites: 1 passed, 0 failed, 1 total
Tests:  1 passed, 0 failed, 1 total
```

The directive `expect-code` is the diagnostic code the compiler prints, and
`expect-line` and `expect-column` point to where it reports the error. A compile-fail
file is never run, so the test checks only the diagnostic.

## Check for leaks

Leak checks are off by default. To turn one on for a test, wrap the allocator the
code uses in `TrackingAllocator` from `std.testing`, and call `expectNoLeak` before
the test returns. `TrackingAllocator` counts the allocations that are still open,
and `expectNoLeak` fails the test if any remain.

<Recap>
- A test is a `test "name" { }` block in a file without `main`.
- `araba test file.ara` runs one file. With no path, it runs every test in the package.
- Each test runs in its own process, so one failure never hides the others.
- `--list` shows tests, `--filter` picks them by name, and `--quiet` hides passing output.
- A compile-fail test passes when the compiler rejects the program with the code and position you expect.
</Recap>

<NextUp prev="build.ara" prevHref="/docs/build/build-scripts" next="Formatting" nextHref="/docs/build/formatting" />
