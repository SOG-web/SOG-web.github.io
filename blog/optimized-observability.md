---
title: "Optimized Observability: Traces, Types, Ownership, and the Heap"
description: "Ara's crash traces symbolize optimized and stripped builds through embedded DWARF, the debug adapter steps the desugared forms and reads real composite types, ownership is recorded and read back from a versioned table, allocation sites and a bounded stack walk make a checking allocator possible — that checker now ships as std.mem.safe, and the large-object heap path is measurably 13× faster."
date: 2026-09-18
type: blog
authors: ["The Ara Team"]
---

A crash report is only useful if it names functions. A debugger stop is only useful if it lands on the code you wrote and shows the values you declared. An allocation bug is only diagnosable if the allocator knows where the allocation came from. And none of it stays useful if the hot path is slow enough that nobody runs the instrumented build. This dispatch covers four slices of the same concern — observing a real, optimized program — plus the heap work that keeps observation affordable.

## The trace used to end at the last dynamic symbol

A hosted panic always printed `file:line: message` and then a best-effort backtrace. The collector was portable, but the symbolizer was not: it called `backtrace_symbols_fd`, which resolves only the dynamic symbol table. In Debug that is fine. In `--release-fast`, or after `strip`, a build produced with `--emit-debug-info` still printed addresses — the debug information was there, but nothing consulted it.

The fix is a bounded DWARF reader in the runtime C shim. When a frame is not covered by the dynamic symbol table, the symbolizer:

- maps the artifact once (`__DWARF` sections on Mach-O, `.debug_info` on ELF) and walks the DIE list linearly for `DW_TAG_subprogram` and `DW_TAG_inlined_subroutine` ranges, preferring `DW_AT_name`;
- on Darwin, also opens the adjacent `<output>.dSYM` that `--emit-debug-info` already produces, shifting runtime addresses back through `_dyld_get_image_vmaddr_slide`;
- keeps `backtrace_symbols_fd` as the fallback, so a build with no debug data is unchanged.

The reader never allocates and never recurses. The DIE walk is a flat scan; `DW_FORM_indirect` is limited to one level, and abstract-origin name resolution is depth-bounded. It runs inside the same reentrancy guard as the collector, so a malformed or absent artifact degrades to addresses instead of recursing or panicking. The difference is visible. A `ReleaseSafe` panic whose executable was stripped:

```
0   prog   0x... prog + 63852
  #1  0x... report + 76
  #4  0x... sumTo + 57
  #5  0x... sumTo + 29
  #7  0x... main + 57
```

The `  #N` lines are DWARF-resolved; the others fall back to the image symbol. A coverage test asserts exactly this shape, and that a build with no debug data keeps the address-only fallback.

## Stepping the lowered program

`araba-dap` speaks to `gdb-mi` on Linux and `lldb-dap` elsewhere. Two things were missing for it to be useful on real code.

First, **the advertised capabilities had to become true**. The adapter advertised `supportsConditionalBreakpoints` only for LLDB, because the MI path did not forward conditions. It now emits `-break-insert -c <cond>` for conditions and `-break-insert [-c <cond>] <function>` for function breakpoints, and the DAP `setFunctionBreakpoints` request is forwarded to `lldb-dap`. The advertised capability tracks the selected backend rather than being a blanket claim.

Second, **coverage had to match the language**. Ara lowers to a lot of structure: exhaustive `switch` with payload destructuring, labeled value blocks, monomorphized generic calls, captureless closures, `dyn` overrides, `defer` and resource drop. A regression in debug-location emission for any of them would previously have gone unnoticed. There is now a per-construct transcript that asserts the stop line, the source frame, and the surviving local by value, plus a multithreaded case that checks every thread is reported and each thread's stack is stable across repeated requests. ReleaseSafe inlined frames stay covered by the optimized-code checks.

One honest limit: a closure's free parameter is erased through the closure environment, so it does not survive as a plain local. The test asserts the lowered function name and source frame, not the value — the alternative would be reporting a pointer as if it were the argument.

## Types the debugger can actually read

Stepping is only half of it: a stop is not useful if every local is opaque. Until this slice, monomorphized types and even ordinary named containers were described as pointer-shaped stand-ins. The DWARF now carries a composite type per declaration:

- a `const Name = struct` is a structure DIE with one member per field, sized and offset by the same layout code the program was compiled with, so a debugger expands the fields that actually exist;
- an `enum` is an enumeration DIE with one enumerator per case;
- a `union(enum)` is a structure DIE carrying its discriminant (an enumeration of the case names) plus a nested payload union, so the cases are inspectable instead of every one being flattened onto the union's offset zero;
- a by-reference aggregate parameter is a pointer to that composite, so the debugger can still expand the pointee.

Monomorphized and closure functions get a readable name — `identity$i32` is shown as `identity(i32)`, `Pair$i32` as `Pair(i32)` — while `linkageName` keeps the unique symbol the linker and the instantiation table use. Each composite also carries a spelling-independent identifier derived from its position in the resolved aggregate table, so renaming a declaration does not change the identity a tool keys on. The metadata is emitted only when the profile asks for debug info, and it grows only with the aggregates a program references — verified by comparing a debug and a non-debug build. The debugger flow stops on a program whose struct, enum, and union locals are live, asserts each type, and — on `lldb-dap` — expands the struct and reads its fields by value. The mapping is pinned by unit tests for one container, one enum, one `union(enum)`, one type factory, one generic instance, and one closure.

## Ownership you can inspect, without inventing it

The debugger's ownership scope used to be purely informational. The runtime emitted `__araba_runtime_meta` with a per-function resource-local **count**, and a count cannot tell you *which* local owns a resource, *where* it was moved, or *where* it dropped. The adapter could either invent those facts or say it did not have them. It said it did not have them. This slice closes the gap the only way that stays truthful: record the facts while compiling, emit them in a versioned table, and read that table back from the launched artifact.

Ownership is already modeled during analysis. Semantic analysis tracks each local's owner, whether it is address-stable, and every move and drop as an `ownership` event with the source span that caused it. The problem was plumbing: the mid-level representation kept resource locals, names, and spans, but not the move/drop events, and the emitted metadata carried only the count. Three changes close the distance between those phases:

1. **The events are retained when lowering.** Each function record gains `resource_events`: for each owned local that is moved or dropped, `{local, kind, span}`. The analyzer's ownership facts are the only place the site span survives (high-level expressions carry no general span), so lowering filters them to resource locals and stores them in source order. Nothing is synthesized; an event that was not observed is not recorded.
2. **Cleanup instructions carry a real location.** Most cleanup code — the `set_drop_flag` that marks a move and the calls that run a `drop fn` — was emitted with an empty `DebugLoc`, so a debugger had no line for it. Cleanup is now attributed to the nearest known statement span, which gives the line table something true instead of "unknown".
3. **The metadata is versioned.** `__araba_runtime_meta` is `v2`. It keeps the v1 header (`version`, `source_count`, `function_count`), the source-path offsets, and the eight-word per-function rows, then appends two tables: one row per resource local (its function row, local index, name, and declaration span) and one row per move/drop site (function row, local, kind, and site span). A v1 reader that branches on the version word still parses a v2 table; only the trailer is new.

The schema version shares one version identity with the toolchain, so it appears in `araba --build-info` and the release metadata and cannot silently drift from the emitter.

`araba --runtime-metadata` embeds the table as a global. The debug adapter now finds it in the linked image: it understands the two host object formats — Mach-O 64 on Darwin and ELF 64 on Linux — resolves the `__araba_runtime_meta` and `__araba_runtime_strings` symbols through the symbol table, maps the symbol to its section's file range, and parses the bounded table. A Darwin debug map lists an undefined stub for every object-file symbol next to the linked definition, so the reader skips stubs and keeps looking for the definition. The result is an **Ownership / Resources** scope on the selected frame:

```
(static metadata)  read from __araba_runtime_meta; not a live heap graph
keep               resource local declared at debug_ownership.ara:18
give               resource local declared at debug_ownership.ara:19
taken              resource local declared at debug_ownership.ara:20
move give          at debug_ownership.ara:20
drop keep          at debug_ownership.ara:22
```

The program behind that transcript has one owned local that is moved, one that is dropped, and one that receives the move. The scope reports exactly those three facts and their sites.

It is **not live state**. The GDB/MI and `lldb-dap` backends expose no running heap graph, so the ownership scope reports the artifact's static facts and labels them as such. That is the point: a user can see which locals are resources and where they leave their bindings without the adapter pretending to know the value of an ownership token at the current instruction. When an artifact has no table — built without `--runtime-metadata`, or with its symbol table removed entirely — the scope keeps its explicit informational entry and invents nothing. It also does not guess source lines: the reader resolves a site through the artifact's recorded source path and byte offset; if the file cannot be read, it reports the offset rather than a fabricated line. The transcript test asserts both the metadata-backed scope and the no-metadata fallback, and a compiler unit test pins the emitted v2 table for a function with an owned local that is moved and dropped. The scope will grow as more of ownership has a recorded representation — but only ever from what the compiler actually observed.

## Allocation sites, and a stack walk that knows its limits

A checking allocator earns its keep by telling you *where* a bad allocation came from. Zig's `SafeAllocator` threads a `return_address` through every allocator method and stores it per block, which is how it reports "this pointer was freed twice, it was allocated here" instead of "something is wrong." Ara's `Allocator` interface had no such parameter, and porting the checker without one would have silently dropped the diagnosis — so the interface capability came first, and it has now landed.

There were two ways to get a site to an allocator: add a `return_address` parameter to every reviewed method (an interface migration touching every call site), or carry it through an additive hook that existing allocators ignore. We took the second. `Allocator.rawAllocSite(size, alignment, site)` has a default body that throws `site` away and forwards to `rawAlloc`. Every allocator that already exists compiles unchanged and pays nothing. `allocSite` and `alignedAllocSite` read `@returnAddress()` and call the hook; a checking allocator overrides `rawAllocSite` to record the site. `@returnAddress()` itself is now a documented builtin lowering to `llvm.returnaddress(0)`, with `std.debug.allocSite` as the wrapper that keeps the builtin out of allocator code.

One implementation detail is worth recording because it is a language-shaped constraint, not a style preference. `allocSite` dispatches the hook through a `*const dyn Allocator`, not through `self`. Calling a body-bearing interface method from inside another default method resolves the receiver concretely, and a concrete override in a different module is correctly private — so the dynamic pointer is what forces the vtable dispatch a site hook needs. The first version of this code tried the direct call and it does not compile; that is the compiler being consistent, and the workaround is the honest one.

A site is one frame. For a real trace, `@frameAddress()` now lowers to `llvm.frameaddress(0)`, and `std.debug.captureStack` walks the frame chain from it. The walk is the naive frame-pointer one Zig itself describes as "very simple, but typically unreliable," so we treated reliability as the feature:

- it is bounded to `MAX_STACK_FRAMES`;
- it validates every link — pointer alignment, a monotonically increasing frame pointer, a non-null return address — *before* dereferencing it;
- it is gated at comptime on `builtin.has_frame_pointers` (a new field from the resolved profile), plus a 64-bit non-wasm target, so a release build that omits frame pointers gets an empty capture instead of a walk off the rails;
- and `formatStack` only ever writes whole `0x`-prefixed frames, so a short buffer truncates at a frame boundary rather than emitting half an address.

What it does not do is symbolize. `captureStack` reports raw return addresses, which is exactly as much as a frame-pointer walk can honestly claim. DWARF unwinding and symbolization are a separate capability, and we would rather ship addresses that are always real than symbol names that are sometimes wrong.

Allocation sites, a bounded trace, and the guard-page primitive (the `std.mem` page backend already exposes `mprotect`/`PROT_NONE`) are in place and tested. The consumer has now landed too: the checking allocator itself, in the next section. There is one checking allocator and it is named for what it does — no deprecated `DebugAllocator` alias appears anywhere. The allocator interface stays stable, the existing allocators stay untouched, and the stack walk stays honest about its limits.

## The checking allocator lands

`std.mem.safe.SafeAllocator` wraps any backing allocator and adds what Zig's `SafeAllocator` adds: a live-set hash table keyed by the user pointer, sized-free length and alignment checks, in-band header and footer canaries, freed-block poisoning (`0x55`, with fresh blocks filled `0xaa` and a retained-block rescan that catches writes after free), and leak reporting at `deinit()` that names each block's allocation site and bounded raw stack. The whole surface is one module and one opt-in — you wrap the allocator you already have.

Two design decisions carry the weight, and both are about not trusting your own bookkeeping.

The **side table is the source of truth**, never the in-band words. Zig packs the length into the footer next to the canary; here the footer carries two pure canary words and the table record carries size and alignment. A corrupted in-band word can therefore never validate itself or misdirect a free — which is what makes double-free versus invalid-free a classification rather than a coin flip: freeing an unknown address is invalid; freeing a known address a second time (with `retain_metadata`) is a double free, reported as such.

**Guard regions are all-or-nothing.** With the guard option on, each allocation is mapped flush against a trailing `PROT_NONE` page, so the first byte past the user range faults instead of corrupting the neighbor; with `never_unmap` the whole payload is frozen at free time, so a use-after-free write faults too. All bookkeeping for guarded blocks lives out of band, because freezing a page over the allocator's own header would be worse than the bug being hunted. And if the backend cannot actually revoke access — the freestanding static pool's `decommit` is a no-op — `init` fails with `error.GuardUnsupported` rather than installing advisory guards that quietly detect nothing. A checking allocator that silently stops checking detects nothing, and that is the failure mode this design refuses.

The divergences from the Zig reference are each recorded with their reason in the module header, and they are the honest edge of the port: it is single-threaded today (no thread-local story exists yet); sites arrive only through the additive `rawAllocSite` hook, so blocks allocated via plain `alloc` carry site `0`; free-time stacks are captured at the first free, because the interface has no per-free hook; and reports print hex addresses, not symbolized names. Violations print one line per event and exit non-zero, or — with `abort_on_violation = false` — are recorded and the offending operation skipped, which is what lets the focused in-process tests observe every detection class without killing the harness.

The evidence runs on real heap storage. The positive fixtures allocate through a real `SmpAllocator` heap block and assert clean runs, the double-free report, and footer-overflow detection (`zig build test-e2e`); the guard fixtures prove the fault path on real pages — a write one byte past the end and a write to freed-and-frozen memory each die in `SIGSEGV`/`SIGBUS` rather than being politely reported. On top of them, the allocator test suite passes 21/21 across the classification, poisoning, leak, and knob matrix.

## A bounded segment cache for the heap

Ara's default heap is a size-class ("slab") allocator over an OS page backend. It replaced a vendored C allocator as the process root, and its small-object path is fast: the small and medium phases of the allocator benchmark run in roughly a microsecond per operation. The large-object path was the outlier.

An object above the largest slab class was served by mapping whole pages and released by unmapping them. Every alloc/free pair was therefore two syscalls, and a workload that repeatedly allocated and freed a 64 KiB buffer paid the kernel each time. This was measured, not assumed.

A freed large object is now retained in a **bounded, size-bucketed segment cache** instead of being returned to the OS. The next same-size request reuses the mapping. The cache is deliberately small and explicit:

- power-of-two buckets over the page-rounded payload size;
- a **4 MiB** byte budget and a **32-segment** budget — whichever is hit first, the next free unmaps;
- a segment too large to bucket is released immediately;
- the cache is **invisible to the allocation counters**, so `alloc_calls == free_calls` still means "every caller-visible allocation was returned";
- `SlabAllocator.deinit` releases every cached segment; the process-wide singleton's cache lives until exit.

In Ara, that is `std.mem.large_cache` (pure Ara, no imports) shared by `std.mem.slab` and `std.mem.smp`, so the two heaps cannot drift:

```ara
pub const BYTES: usize = 4 * 1024 * 1024;
pub const MAX_SEGMENTS: usize = 32;

pub fn bucketFor(payload: usize) usize { ... }
```

A focused test drives a counting page backend and asserts the property directly: allocate 16 KiB, free it, allocate 16 KiB again — **one** page reservation, and the second allocation returns the same address.

The second half of the work is alignment. A request for a small object with a strict alignment used to take the page path, because the per-allocation class tag could only guarantee 16-byte payloads. A 32-byte, 64-byte-aligned allocation consumed a whole page mapping. The heap now folds alignment into the class choice (`classFor(@max(size, alignment))`) and gives each slot a tag region one class capacity wide, so every payload is **capacity-aligned**. A 64-byte-aligned 100-byte allocation, a 32-byte, 64-byte-aligned allocation, and a strict alignment up to `MAX_SLAB_ALIGNMENT` (8 KiB) are each one slab slot, and the free path still recovers the class from the 16-byte tag alone. A focused test covers alignments 32/64/128/4096 with a reserve counter: the first pass maps three slabs, the second maps none.

On macOS x86_64 with the bootstrap compiler, the benchmark's large phase (now 64 KiB, above the 32 KiB slab ceiling, so it genuinely reaches the page path), best of three runs, 20 000 iterations each:

| | `large` phase |
| --- | --- |
| segment cache disabled | ~16.6 µs/op |
| segment cache enabled | ~1.2 µs/op |

That is about **13×**, and it brings the large path in line with the slab phases. The maximum resident set size is unchanged — the cache reuses one mapping, it does not grow the heap. This is the *segment* cache, and it is still one process-wide structure behind a single test-and-set lock, shared by both heaps; what has since landed one level down is per-thread sharding of the small-allocation path in `std.mem.SmpAllocator` — a fixed array of thread metadata slots, each with its own lock and per-size-class free lists, indexed by a thread-local slot number that falls back to a rotating probe only under contention. The explicit `SlabAllocator` remains single-threaded. The interface is unchanged: `Allocator` still frees by pointer plus alignment, and every existing call site is untouched. The interface itself now lives in a C-free leaf module, so a freestanding program can name `AllocError`/`Allocator` without pulling a hosted C shim — the same direction as the rest of the platform work: keep the hot path native, and make the boundary explicit.

## Honest limits

Three things are deliberately not claimed here. Windows debugging is not supported yet: the adapter still selects `lldb-dap` on Windows when one is on `PATH`, but there is no native Windows debug test and no `cppvsdbg`/WinDbg integration — and a missing-engine diagnostic names a real install path (`C:\Program Files\LLVM\bin\lldb-dap.exe`, or the Visual Studio C++ tools) rather than implying broader support than exists. A DIE does not yet carry the compiler's final container, member, and instantiation identities, and a container DIE has no declaration line, because the flattened intermediate representations the backend receives carry neither; wiring identities through to debug info is planned follow-on work. And the conditional and function-breakpoint path described above is verified here on `lldb-dap`; the equivalent GDB transcript requires a host with `gdb`.

The theme across all of it is the same: report what the artifact actually contains, degrade to the address when it contains nothing, and name plainly the combinations that are not supported rather than leaving them ambiguous — while keeping the heap fast enough that the instrumented build is still the one people run.

## Further reading

- [Developer tools](/docs/guide/developer-tools)
- [Memory behavior](/docs/guide/memory)
- [Standard library](/docs/guide/standard-library)
- [Contribute on GitHub](https://github.com/SOG-web/araba)
