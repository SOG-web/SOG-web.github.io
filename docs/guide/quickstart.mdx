---
title: Install & first program
description: Build the araba compiler from source, compile and run one Ara program, then start a package with araba pkg init.
sidebar:
  label: Install & first program
---

<ChapterHeader part="Start" minutes={8} status="tooling.pkg-cli" />

This page builds the compiler, runs one small program, and starts a package.
You need about ten minutes once Zig and LLVM are installed.

<Objectives>
  <li>build `araba` from source and put it on your `PATH`</li>
  <li>compile a program and read its exit status</li>
  <li>create, check, and run a package</li>
</Objectives>

## Get the toolchain

Build the compiler from source. These tools must be available:

| Requirement | Notes |
| --- | --- |
| Zig 0.16 | The exact version is pinned in `build.zig.zon`. |
| LLVM 20 development libraries | `brew install llvm@20` on macOS, `llvm-20-dev` on Debian or Ubuntu. |
| `clang` on `PATH` | Compiles C modules and links native binaries. |
| Linux: a C++ compiler | `c++`, `g++`, or `clang++`. Set `CXX` to choose one. |

Clone the repository, then build:

```sh
git clone https://github.com/SOG-web/araba
cd araba
zig build -Doptimize=ReleaseSafe
export PATH="$PWD/zig-out/bin:$PATH"
araba --version
```

```text
araba 0.1.0 (edition 2026)
```

`-Doptimize=ReleaseSafe` builds a faster compiler, which is the one to use day to
day. Without it you get a debug build that compiles more slowly.

:::tip[Homebrew LLVM]
On macOS, point the build at Homebrew's LLVM with
`zig build -Dllvm-prefix=/opt/homebrew/opt/llvm@20`. Intel Macs use
`/usr/local/opt/llvm@20`. The default prefix on Linux is `/usr/lib/llvm-20`.
:::

The [Build from source](https://github.com/SOG-web/araba#build-from-source)
section of the repository lists the same steps with more detail.

## Your first program

Every program starts in `main`. Its return type is `u8`, and the number it
returns becomes the program's exit status, from 0 to 255.

<Program
  file="main.ara"
  code={`fn main() u8 {
    const answer: u8 = 6 * 7;
    return answer;
}`}
  exit={42}
  note="The exit status is the value main returned. Nothing was printed."
/>

`araba main.ara first` compiles the file and writes a native binary named
`first`. Run it, then print its exit status:

```sh
araba main.ara first && ./first; echo $?
```

To print text, import `runtime.process` and use the app handle that `main`
receives:

```ara
const process = @import("runtime.process");

fn main(app: *process.App) u8 {
    app.console.print("Hello, Ara!\n");
    return 0;
}
```

Running that program prints `Hello, Ara!`.

## Start a package

A single file is enough for a first try. For anything longer, scaffold a
package. It gives you a manifest, an entry point, and a `.gitignore`:

```sh
mkdir my-app
cd my-app
araba pkg init my-app --bin
```

```text
==> Initializing new Araba package 'my-app' (executable)...
==> Created araba.aon, src/main.ara, and .gitignore.
```

<FileTree
  tree={`my-app/
  araba.aon     # package manifest (literal data)
  src/main.ara  # entry point
  .gitignore`}
/>

`araba.aon` is the manifest. It is literal data, not code:

```aon
.{
    .manifest_version = 1,
    .package = .{
        .name = "my-app",
        .version = "0.1.0",
    },
}
```

Check the manifest, then build and run the program:

```sh
araba pkg check     # validate the manifest and resolve the graph
araba build run     # build the default executable and run it
```

The binary lands in `out/bin/my-app`. When `src/main.ara` exists, no
`build.ara` is needed: the build graph is synthesized for you. Use `--lib` for
a library and `--workspace` for a multi-package workspace.

<QuickCheck
  question="main returns 7, and you run ./first; echo $?. What prints?"
  options={[
    "*7",
    "0",
    "Nothing, because main printed nothing",
  ]}
  explain="The value main returns is the process exit status. Printing is a separate step."
  hint="A program only prints when it calls a print function. Returning a value does not print."
/>

## The commands you will use most

| Command | Purpose |
| --- | --- |
| `araba check` | Typecheck without linking. |
| `araba build [step]` | Build a package (`run`, `test`, `install`, `fmt`, `docs`, `bench`). |
| `araba test [file.ara\|dir]...` | Run `test "name" { }` blocks; with no path, discover package tests under `src/` and `tests/`. |
| `araba fmt --check <file...>` | Check formatting. |
| `araba doc` | Generate API documentation. |

[Chapter 17: CLI Reference](/docs/guide/cli-reference) documents every command
and global flag. [Chapter 14](/docs/guide/developer-tools) covers the package
and build workflow in depth.

## What to read next

- [A tour of Ara](/docs/start/tour) shows the whole language in one sitting.
- [Language basics](/docs/guide/basics) covers constants, imports, numeric types, control flow, and error sets.
- [Memory, the map](/docs/guide/memory) explains how Ara manages memory without a garbage collector or lifetime annotations.

<Recap>
- `main` returns a `u8`, and that value is the exit status.
- `araba <file.ara> <out>` builds a native binary. `araba pkg init <name> --bin` scaffolds a package.
- `araba pkg check` validates `araba.aon`; `araba build run` builds and runs the package.
</Recap>

<NextUp next="Language basics" nextHref="/docs/guide/basics" />
