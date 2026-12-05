---
title: Targets & cross-compiling
description: Build the same Ara program for another CPU or operating system with --target, know which targets run what, and use freestanding and wasm builds for code with no hosted runtime.
sidebar:
  label: Targets & cross-compiling
---

<ChapterHeader part="Part V · Systems" minutes={9} status="target.linux-x86_64" />

Every Ara build has a target: the CPU, the operating system and the C library
that the program is built for. By default that is the machine you are on. This
page shows how to pick another target, which targets are supported, and the two
special builds for code with no operating system underneath: `--freestanding`
and `wasm32-wasi`.

<Objectives>
  <li>build for another target with `--target=<triple>`</li>
  <li>read a target's tier and status from the registry</li>
  <li>write a freestanding program with a C-ABI entry point</li>
  <li>use inline assembly inside a `trust` block</li>
</Objectives>

## Build for another target

A target is written as a triple, such as `x86_64-linux-gnu`. Pass it with
`--target`. The output runs on that target, not on your machine:

```sh
araba --target=aarch64-linux-gnu hello.ara hello
```

Cross-linking uses `zig cc`, so `zig` must be on your `PATH` when you cross
compile. A build with no `--target` needs nothing extra.

The program itself does not change. This one exits with status 42 when you run
it on the machine it was built for:

<Program
  file="hello.ara"
  code={`fn main() u8 {
    const values: [3]u8 = [1, 2, 42];
    return values[2];
}`}
  exit={42}
  note="The same source builds for every target below. Only the target flag changes."
/>

## Supported targets

Each target has a tier and a status. The tier says how thoroughly it is
exercised. The status comes from the capability registry, so this page does
not restate it in prose.

| Target | Triple | Tier | Status |
| --- | --- | --- | --- |
| Linux x86-64 | `x86_64-linux-gnu` | tier 1 | <Status id="target.linux-x86_64" /> |
| macOS arm64 | `aarch64-macos` | tier 1 | <Status id="target.macos-arm64" /> |
| macOS x86-64 | `x86_64-macos` | tier 2 | <Status id="target.macos-x86_64" /> |
| Linux aarch64 | `aarch64-linux-gnu` | tier 2 | <Status id="target.linux-aarch64" /> |
| WebAssembly (WASI) | `wasm32-wasi` | tier 2 | <Status id="target.wasm32-wasi" /> |
| Windows x86-64 (GNU) | `x86_64-windows-gnu` | tier 3 | <Status id="target.windows-x86_64-gnu" /> |

What each target can do depends on the operating system under it. Platform
packages, the hosted runtime and C headers are the three you will meet first:

| Target | Hosted runtime | C headers | Platform packages | How it runs |
| --- | --- | --- | --- | --- |
| Linux x86-64 | yes | yes | yes | natively |
| macOS arm64 | yes | yes | yes | natively |
| macOS x86-64 | yes | yes | yes | natively, on Intel hosts |
| Linux aarch64 | yes | yes | no | under QEMU user mode |
| WebAssembly (WASI) | no | no | no | under a WASI runtime such as wasmtime |
| Windows x86-64 (GNU) | no | yes | yes | compile only |

:::warning[Windows builds are compile-only here]
A Windows program builds with `--target=x86_64-windows-gnu`. This project's
test matrix builds it but does not run it on Windows. Run it under Wine
yourself if you want to check it.
:::

<ComingFrom
  rust="`rustc --target` and `cargo build --target` do the same job. Ara's tier table tells you which targets have been run, not only built."
  zig="`zig build -Dtarget` is the closest match. Ara uses zig cc for cross links, so a Zig toolchain is required."
  c="A C cross compiler is a separate install per target. In Ara the target is one flag, and the C library for it comes from the same toolchain."
/>

## WebAssembly: `wasm32-wasi`

The WebAssembly target builds a WASI module. Build it like any other target:

```sh
araba --target=wasm32-wasi hello.ara hello.wasm
```

Run it with a WASI runtime, such as wasmtime. The build uses the WASI C
library's startup code, which calls your `main`. Builds are single-threaded by
default, and the allocator grows memory with the WebAssembly `memory.grow`
instruction.

This target has no C boundary: C headers and C modules are not available, and
the hosted runtime is off. Full WASI I/O, threads and atomics, browser glue and
64-bit WebAssembly are not yet supported. Stick to pure Ara code, or code
marked freestanding, for this target.

## Freestanding builds

`--freestanding` builds a program that has no hosted entry point. Instead of
Ara's `main` trampoline, you export a C-ABI entry yourself, usually with
`export(.c, name = "main")`. The compiler then does not require a hosted
runtime.

<Program
  file="freestanding.ara"
  code={`export(.c, name = "main")
fn entry() c_int {
    return 42;
}`}
  command="araba --freestanding freestanding.ara freestanding"
  exit={42}
  note="Build it with --freestanding and run it. The exit status is the value that entry returns."
/>

Some modules need an operating system, and some do not. A freestanding program
should stick to the second group:

| Needs the hosted runtime | Works without it |
| --- | --- |
| `fs`, `net`, `process_spawn`, `environment`, `signal`, `syslog`, `timer`, `tty`, `io`, `clock`, `random`, `crypto.fill`, `testing`, `cstr` | `str`, `bytes`, `mem`, `math`, `hex`, `base64`, `hash`, `bitset`, `cmp`, `option`, `collections`, `fmt`, `unicode`, `json`, `regexp`, `url`, `csv`, `toml`, `tar`, `zip`, `flag`, `endian`, `semver`, `lex`, `debug`, `bench` |

The `bench` module needs a clock only when you time something. The
platform packages (`posix`, `linux`, `macos` and `win32`) are hosted-only, and
importing one into a freestanding program is not supported.

Allocators need care. `std.mem.alloc_api` declares the `AllocError` type and the
`Allocator` interface without any C code. A freestanding program that imports
only that module links no C module at all. The hosted allocators live in
`std.mem.alloc`.

:::note[Toolchain for each mode]
`--freestanding` skips the hosted `main` requirement. It does not remove the
link step, which still needs the system C startup objects. See
[Details](#details) for the full table of what each mode needs.
:::

## Inline assembly

Inline assembly is written as an `asm` expression. Put it inside a `trust`
block, because you are taking responsibility for what the instructions do. The
form is GCC-style: a template string, then the outputs, the inputs and the
clobbers, separated by colons.

```ara
fn main() u8 {
    var pid: usize = 0;
    trust { asm("syscall" : "=a"(pid) : "a"(39) : "rcx", "r11", "memory") };
    if (pid == 0) return 1;
    return 42;
}
```

<Program
  file="syscall.ara"
  code={`fn main() u8 {
    var pid: usize = 0;
    trust { asm("syscall" : "=a"(pid) : "a"(39) : "rcx", "r11", "memory") };
    if (pid == 0) return 1;
    return 42;
}`}
  command="araba --target=x86_64-linux-gnu syscall.ara syscall"
  note="Syscall 39 is getpid on Linux x86-64. The program compiles for that target. Run it there, where the result is never zero."
/>

Each operand is `"constraint"(expression)`. An output must be a mutable place,
and an input is a value. The clobber list names registers the instruction
changes, plus `"memory"` when it writes memory.

| Constraint | Register or kind |
| --- | --- |
| `"a"` | `rax` |
| `"D"` | `rdi` |
| `"S"` | `rsi` |
| `"d"` | `rdx` |
| `"r"` | any general register |

Raw Linux system calls are already wrapped for you. `packages/linux` provides
`syscall0` through `syscall6`, so reach for those before writing `asm`.

:::tip[Keep the asm small]
A `trust` block is a promise that the enclosed code is correct. Keep it to
the instruction you need, so a reviewer can check it at a glance.
:::

## Details

### What each mode needs

| Mode | Object emission | C header translation | C module compile and link |
| --- | --- | --- | --- |
| Hosted (default) | built into `araba` | bundled `clang` shim, which runs `zig cc` | bundled `zig cc` (clang, LLD and the C library start files) |
| `--freestanding` | built into `araba` | bundled `clang` shim, if any `.h` import is used | bundled `zig cc` for the final link; no hosted `main` |
| `--target=<foreign>` | built into `araba` | bundled `zig cc` | bundled `zig cc -target <triple>`, with that target's C library |

A program that emits only an object needs just the built-in LLVM backend and
the bundled frontend for any C headers. Every mode still needs the native C
library start objects for the final link. That means the Xcode command line
tools SDK on macOS, and glibc on Linux.

### The `asm fn` form

A second form, a whole function written in assembly, is planned but not yet
available. Use the operand form inside `trust` for now.

<QuickCheck
  question="You want a program that runs with no operating system and no hosted runtime. Which flag do you reach for?"
  options={[
    "`--target=wasm32-wasi`",
    "`--target=x86_64-linux-gnu`",
    "*`--freestanding`, with an exported C-ABI entry point",
  ]}
  explain={`\`--freestanding\` skips the hosted main trampoline and the hosted runtime. You supply the entry point with \`export(.c, name = "main")\`.`}
  hint="The freestanding flag is the one that changes the build mode. The target flag only picks the CPU and OS."
/>

<Recap>
- `--target=<triple>` builds for another target. `zig` must be on your `PATH` for cross links.
- Each target has a tier and a status. Read the registry for the current status.
- `--freestanding` builds without a hosted entry point, and you export a C-ABI `main`.
- Inline `asm` lives in a `trust` block, and the operands follow the GCC form.
</Recap>

<NextUp prev="C++ interop" prevHref="/docs/guide/cpp-interop" next="Standard library" nextHref="/docs/guide/standard-library" />
