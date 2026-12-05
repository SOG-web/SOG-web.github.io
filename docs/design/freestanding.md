---
title: "Freestanding and Wasm std profile"
description: "How to build Ara without a hosted OS, and which parts of std are available there."
---

Freestanding / Wasm std profile (OLA-137).

## Manual hello path

```sh
araba examples/freestanding_hello.ara out --freestanding && ./out
```

`--freestanding` skips the hosted `main` trampoline; supply a C ABI entry
(typically `export(.c, name = "main")`).

## Hosted-only modules (need libc / araba_runtime)

`fs`, `net`, `process_spawn`, `environment`, `signal`, `syslog`, `timer`,
`tty`, `io` (stdio), `clock`, `random` (OS seed), `crypto.fill`, `testing`
(puts), `cstr` (strlen helpers used by FFI).

## Freestanding-leaning modules

Pure algorithms that do not import libc/runtime today include (non-exhaustive):
`str`, `bytes`, `mem`, `math`, `hex`, `base64`, `hash` (except CRC via C),
`bitset`, `cmp`, `option`, `collections` (allocator-parameterized), `fmt`,
`unicode`, `json`, `regexp`, `url`, `csv`, `toml`, `tar`, `zip`, `flag`,
`endian`, `semver`, `lex`, `debug`, `bench` (needs clock if timed).

## OS packages

`packages/{posix,linux,macos,win32}` are hosted-only. Importing them into a
freestanding program is unsupported; prefer keeping freestanding crates free
of those path dependencies. A hard compiler error for OS imports under
`--freestanding` is a follow-up.

## Allocators

`std.mem.alloc_api` is the C-free leaf that declares `AllocError` and the
`Allocator` interface; `std.mem.alloc` re-exports them and keeps the hosted
implementations (`SmpAllocator`, arena, pool). A freestanding program that
imports only `std.mem.alloc_api` links **no C module** — this is the OLA-683
layering guarantee, exercised by `tests/bootstrap/freestanding_alloc_api.ara`.

`std.mem.page.PageAllocator` reaches the pure-Ara static page backend under
`--freestanding` (no syscall, no C allocator), but `std.mem.page` still
discovers its POSIX/Windows arms as nested imports. OLA-660 makes nested-
package C translation lazy for untaken branches; a residual freestanding graph
trim (header-only OS arms, OLA-680) is tracked in OLA-683.

## Wasm

`--target=wasm32-wasi` is a **preview** tier-2 target (OLA-1251). The LLVM
backend emits a wasm object, `zig cc -target wasm32-wasi` links with wasi-libc
crt1 (`_start` → `__main_void` / `__main_argc_argv`), and `zig build test-wasm`
runs the artifact under wasmtime. Builds default to single-threaded so
`std.mem.brk`'s `WasmAllocator` arm selects `@wasmMemoryGrow`.

The hosted App/libuv runtime and C-module boundaries stay off: pure-Ara and
`--freestanding` programs are the supported surface. Full WASI I/O,
threading/atomics, browser glue, and wasm64 remain deferred.

## Toolchain dependencies per mode (OLA-1518)

A self-contained release (`araba-<host>.tar.gz`) makes every row below resolve
inside the bundle; `araba --build-info` reports the resolved mode
(`toolchain.mode`) and the driver source (`bundled-zig` vs `system-clang`).

| Mode | Object emission | C-header translation | C-module compile + link |
| --- | --- | --- | --- |
| Hosted (default) | static LLVM in `araba` | bundled `clang` shim → `zig cc` | bundled `zig cc`/`c++` (clang + LLD + libc CRT) |
| `--freestanding` | static LLVM in `araba` | bundled `clang` shim → `zig cc` if any `.h` import | bundled `zig cc`/`c++` for the final link; no hosted `main` trampoline |
| `--target=<foreign>` | static LLVM in `araba` | bundled `zig cc` | bundled `zig cc -target <triple>` (Zig's libc/sysroot) |

`--freestanding` does not remove the link driver from the dependency set: it
only skips the hosted `main` entry-point requirement and the hosted runtime
modules. A program that emits an object (`-c`) needs only the in-binary LLVM
backend and the bundled frontend for any C headers. The remaining host
requirement in all modes is the native C library/startup objects used by the
final link (macOS Xcode CLT SDK; Linux glibc), which is part of every supported
Tier-1 host and is not LLVM/clang/Zig.

The dependency set is gated by the release workflow's clean-host smoke
(`clang`/`cc`/`ld`/`zig`/`llvm-config` replaced with refusing stubs) and by the
`otool -L`/`ldd` check that rejects a `libLLVM*`/`libclang*`/`liblld*` loader
dependency on the shipped `araba`.
