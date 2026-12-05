---
title: "Debugging programs"
description: "Build a program with debug info, start the araba-dap debug adapter from your editor or a DAP client, pick the debugger engine for your host, and know what the debugger can and cannot show."
sidebar:
  label: Debugging
---

<ChapterHeader part="Build" minutes={8} status="tooling.dap" />

Ara programs debug with the same tools you use for C. `araba` writes DWARF debug
information, and `araba dap` runs a **Debug Adapter Protocol** server. An editor
or any DAP client starts that server and talks to it, and the server drives the
platform debugger underneath.

<Objectives>
  <li>build a program that carries debug information</li>
  <li>start the adapter and read which engine it selected</li>
  <li>send a launch request with the right arguments</li>
  <li>recognize what the debugger can and cannot show you</li>
</Objectives>

## Build with debug info

Pass `--emit-debug-info` to compile a program with debug information. The
debugger needs it to show your source lines and variable names:

```sh
araba --emit-debug-info main.ara app
```

On macOS the build also writes `app.dSYM` next to the binary, because the
linker stores debug data there. Keep it with the binary.

Add `--runtime-metadata` when you want the debugger to show which values own
resources and where they are moved or dropped:

```sh
araba --emit-debug-info --runtime-metadata main.ara app
```

A package build uses the debug profile, which already keeps the debug data. The
binary lands in `out/bin/` inside the package.

## Start the adapter

`araba dap` runs the adapter. It reads requests from standard input and writes
responses to standard output, so your editor starts it as a child process. You
do not run it by hand.

The first reply to `initialize` says which engine the adapter will use. On a Mac
with the Command Line Tools installed, it looks like this (trimmed):

```json
{
  "command": "initialize",
  "success": true,
  "body": {
    "supportsConditionalBreakpoints": true,
    "supportsFunctionBreakpoints": true,
    "supportsSetVariable": false,
    "__araba": { "selected": "lldb-dap", "gdb": false, "lldb_dap": true }
  }
}
```

The `__araba` field tells you which backend is active. The other fields list
what this backend supports, so a client only offers features that work.

## Pick the engine for your host

The adapter chooses an engine for your operating system. You can override the
choice, and the adapter refuses to fall back silently.

| Host | Engine | Notes |
| --- | --- | --- |
| Linux | GDB, through its machine interface | Used when `gdb` is on your `PATH`. |
| macOS | `lldb-dap` | Ships with Xcode and the Command Line Tools. |
| Windows | `lldb-dap` when installed | Debugging on Windows is **not supported**. Without a usable `lldb-dap`, a launch fails with a diagnostic. |

To force an engine, set the environment variable before the adapter starts, or
pass the engine in the launch request:

```sh
ARABA_DEBUGGER=lldb-dap   # or gdb, or auto
```

If the engine you ask for is missing, the launch fails and tells you how to fix
it. It never starts a session that does nothing. Setting `ARABA_DEBUGGER=gdb` on
a Mac without GDB gives this response:

```text
requested debugger `gdb` is not installed (install GDB, or launch with debugger "lldb-dap")
```

## Launch a program

The editor sends a `launch` request with the path to the built program. These are
the arguments the adapter reads:

```json
{
  "program": "/absolute/path/to/out/bin/app",
  "debugger": "lldb-dap",
  "stopOnEntry": true
}
```

| Argument | Meaning |
| --- | --- |
| `program` | Required. The built executable. If the path does not exist, the launch fails with `program path not found`. |
| `debugger` | Optional. `gdb` or `lldb-dap`. Overrides the engine choice for this launch. |
| `stopOnEntry` | Optional. Stop at the program's entry point before it runs. |

The bundled VS Code extension does not register a debugger yet. To debug from VS
Code, use a DAP-capable debugging extension that lets you name the adapter
command, and set that command to `araba dap`. Then pass the arguments above in
its launch configuration.

## Know what the debugger shows

Breakpoints, stepping and variable inspection use the usual DAP requests. Conditional
and function breakpoints work too. A few Ara-specific views are added on top:

- **Structs, enums and `union(enum)` values** appear as named fields and cases, not as
  raw bytes.
- **Generic instances** show their arguments, so `identity` instantiated with
  `i32` appears as `identity(i32)`.
- **Ownership and resources.** With `--runtime-metadata`, the selected frame gets an
  extra scope. It lists the resource variables, and the points where each is moved
  or dropped. Every entry is labelled `(static metadata)`.

## Know the limits

These limits follow from how the debugger works. They are not bugs to report.

| Limit | What it means for you |
| --- | --- |
| No variable editing | `setVariable` is not offered, so you cannot change a value from the debugger. |
| Ownership is a fixed record | The ownership scope shows what the compiler recorded at build time. It is not a live view of the heap. |
| Optimized builds | In a release build, the debugger keeps line numbers, but some variables may be missing. A variable it does show has its real value. |
| Baseline backend | `--backend=baseline` emits no debug info yet. Breakpoints and stepping work on the default LLVM backend only. |
| Windows | Debugging is unsupported. Use a Linux or macOS host. |

In a debug build (`-O0`), every local variable is kept and every line maps
exactly. Use a debug build for stepping through code you are unsure about.

<Recap>
- Build with `--emit-debug-info`. On macOS, keep the `.dSYM` next to the binary.
- `araba dap` runs the adapter over stdio. Its `initialize` reply names the engine it selected.
- Choose the engine per host, or force it with `ARABA_DEBUGGER` or the `debugger` launch argument. A missing engine fails the launch.
- The launch needs an existing `program`. The debugger shows named types, generic instances and static ownership facts.
- Debugging on Windows is not supported, and release builds can hide some variables.
</Recap>

<NextUp prev="Formatting" prevHref="/docs/build/formatting" next="Editor Setup" nextHref="/docs/guide/editor-setup" />
