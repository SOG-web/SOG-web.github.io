---
title: Language Guide
description: A course in the Ara programming language, from your first program to memory, abstraction, concurrency, C interop, and tooling.
sidebar:
  label: Guide overview
  icon: book-open
  order: 1
---

This guide teaches Ara one idea at a time. Each chapter opens with what you will be able to
do, shows a small program you can run, explains it, and ends with a short check. If you are
new to systems programming, read in order. If you already know Rust, Zig, C, or Go, each
chapter has a short note on how Ara differs, and you can skip ahead.

:::note[How to read the examples]
A program with an exit badge is a complete `.ara` file. Save it, compile it with
`araba main.ara main`, and the exit status is the value `main` returns. A block marked
with a compiler message shows real diagnostic text. Short code blocks without a badge are
fragments: they isolate one declaration and leave out imports and `main`. The guide uses
only the final syntax.
:::

## Start here

<CardGroup cols={3}>
  <Card title="Install and first program" href="/docs/guide/quickstart" icon="play">
    Build the compiler, then save, compile, and run a minimal program.
  </Card>
  <Card title="Language overview" href="/docs/overview" icon="compass">
    A single-page tour of the language before you work chapter by chapter.
  </Card>
  <Card title="Build from source" href="https://github.com/SOG-web/araba#build-from-source" icon="hammer">
    Build the bootstrap compiler when you need a local toolchain.
  </Card>
</CardGroup>

## The learning path

The chapters are grouped into parts. Each part assumes the one before it.

### Part I. Basics

Values, functions, control flow, data, and failure.

<CardGroup cols={2}>
  <Card title="Values and types" href="/docs/guide/basics" icon="code">
    How a program starts and ends, `const` and `var`, numbers, text, and tuples.
  </Card>
  <Card title="Functions" href="/docs/guide/basics-functions" icon="function-square">
    Declaring, calling, and passing values to functions.
  </Card>
  <Card title="Control flow" href="/docs/guide/basics-control-flow" icon="git-fork">
    Conditions, loops, and labeled blocks.
  </Card>
  <Card title="Structs and methods" href="/docs/guide/structs-and-methods" icon="layers">
    Group data into a struct and give it methods.
  </Card>
  <Card title="Switch and patterns" href="/docs/guide/pattern-matching" icon="git-branch">
    Exhaustive `switch`, destructuring, tagged unions, and guards.
  </Card>
  <Card title="Loops and iterators" href="/docs/guide/iterators-and-loops" icon="repeat">
    `for` and `while` loops, ranges, and the iterator protocol.
  </Card>
  <Card title="Errors and cleanup" href="/docs/guide/errors-and-cleanup" icon="alert-triangle">
    Error unions, `try` and `catch`, optionals, and `defer` and `errdefer`.
  </Card>
</CardGroup>

### Part II. Memory

How Ara manages memory with no garbage collector and no lifetime annotations.

<CardGroup cols={2}>
  <Card title="Strings" href="/docs/guide/strings" icon="type">
    Borrowed `str`, owned `String`, and C strings.
  </Card>
  <Card title="Memory, the map" href="/docs/guide/memory" icon="map">
    One owner per value, cleanup exactly once, and how much checking you want.
  </Card>
</CardGroup>

### Part III. Abstraction

Write code that works for many types.

<CardGroup cols={2}>
  <Card title="Generics and inheritance" href="/docs/guide/generics-and-inheritance" icon="git-branch">
    Generic type factories, struct inheritance, and virtual dispatch.
  </Card>
  <Card title="Traits and interfaces" href="/docs/guide/interfaces" icon="plug">
    `trait`, `interface`, `dyn` dispatch, default methods, and bounds.
  </Card>
  <Card title="Closures and callables" href="/docs/guide/closures-and-callables" icon="function-square">
    Closures, capture lists, move captures, and boxed closures.
  </Card>
  <Card title="Type extensions" href="/docs/guide/extensions" icon="puzzle">
    Add methods with `extend`, including trait-bounded extensions.
  </Card>
</CardGroup>

### Part IV. Advanced

Compile-time work, tracked effects, checked contracts, and concurrency.

<CardGroup cols={2}>
  <Card title="Compile time" href="/docs/guide/comptime" icon="clock">
    Run code while compiling and build types from values.
  </Card>
  <Card title="Effects" href="/docs/guide/effects" icon="zap">
    Declare and check what a function is allowed to do.
  </Card>
  <Card title="Contracts and refinements" href="/docs/guide/contracts" icon="check-circle">
    Constrain values with checked contracts.
  </Card>
  <Card title="Concurrency" href="/docs/guide/concurrency" icon="workflow">
    Tasks, queues, `select`, cancellation, and `Send` and `Sync`.
  </Card>
</CardGroup>

### Part V. Systems

Talk to C and target other machines.

<CardGroup cols={2}>
  <Card title="Calling C" href="/docs/guide/c-interop" icon="link">
    Import headers, use inline C, and handle C types.
  </Card>
  <Card title="C types, layout and ABI" href="/docs/guide/c-interop-layout" icon="ruler">
    How Ara types map to C layouts and calling conventions.
  </Card>
  <Card title="Exporting to C" href="/docs/guide/c-interop-exporting" icon="upload">
    Export Ara functions and generate C headers.
  </Card>
  <Card title="C++ interop" href="/docs/guide/cpp-interop" icon="braces">
    Generated C ABI shims and the narrowly restricted `.hpp` import.
  </Card>
  <Card title="Embedded Lua" href="/docs/guide/lua" icon="file-code">
    Lua 5.4 built in: import `.lua` files as typed modules, or drive Lua with `std.lua`.
  </Card>
  <Card title="Targets and cross-compiling" href="/docs/guide/targets" icon="target">
    Choose a target triple and see what each tier supports.
  </Card>
</CardGroup>

### Part VI. Tooling

The standard library and the tools around the compiler.

<CardGroup cols={2}>
  <Card title="Standard library tour" href="/docs/guide/standard-library" icon="package">
    Allocators, text, collections, files, encodings, and where the API reference lives.
  </Card>
  <Card title="Developer tools" href="/docs/guide/developer-tools" icon="wrench">
    Packages, `build.ara`, tests, the build sandbox, the language server, and the debugger.
  </Card>
  <Card title="Editor setup" href="/docs/guide/editor-setup" icon="settings">
    Zed, VS Code, and Cursor, plus settings and Tree-sitter highlighting.
  </Card>
  <Card title="Native plugins" href="/docs/guide/native-plugins" icon="puzzle">
    Load shared libraries, build Ara plugins, and check ABI versions.
  </Card>
  <Card title="CLI reference" href="/docs/guide/cli-reference" icon="terminal">
    Every `araba` command and flag.
  </Card>
</CardGroup>

### Upgrading

<Card title="Upgrade and migration" href="/docs/guide/migration" icon="arrow-right-left">
  Hard cutovers, edition pins, changelog notes, and verifying a downloaded release.
</Card>

## Suggested routes

- **Your first program:** Install and first program, then Values and types, Functions, and Control flow.
- **Safe data flow:** Structs and methods, Errors and cleanup, then Part II.
- **Abstraction:** Part III, then Compile time.
- **Production Ara:** Concurrency, the Standard library tour, Developer tools, and Targets.
- **Native code:** Part V, then Native plugins.

## When building from source

These commands assume you finished the
[source build setup](https://github.com/SOG-web/araba#build-from-source).

1. **Build the bootstrap compiler**

    ```sh
    zig build
    ```

2. **Compile a source file**

    ```sh
    zig-out/bin/araba path/to/file.ara output
    ```

3. **Run the binary**

    ```sh
    ./output
    ```
