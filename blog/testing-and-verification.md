---
title: "Verification Is Part of the Language"
description: "Ara treats tests, codegen proofs, fuzzing, and sanitizers as first-class gates — in-language test blocks, a differential optimizer harness, IR-shape assertions, hermetic end-to-end cases, coverage-guided fuzzing on the pinned toolchain, UBSan over Ara-generated code, dogfood applications in CI, and a release signing path that runs before it is needed."
date: 2026-09-18
type: blog
authors: ["The Ara Team"]
---

A compiler that optimizes must prove it did not change behavior. A language that claims “no hidden costs” must show it. Ara treats verification as a product feature, not an afterthought bolted onto CI. This post covers the in-language tests, the optimizer and backend gates, and the reliability work that makes the fuzzing, sanitizer, and provenance claims actually true on the toolchain we ship.

## Tests live in the language

Test blocks are part of the source and run through the same pipeline as ordinary code:

```ara
test "URL parse components" {
    const url = try Url.parse("https://example.com:8080/path");
    expect(url.scheme == "https");
    expect(url.port == 8080);
}
```

`araba test` discovers and runs them, so testing does not require a second toolchain or a separate dialect.

## The optimizer is gated by evidence

Every optimization can silently break a program or silently do nothing. Ara requires both directions of proof:

- **Semantic equivalence** — run the suite with the pass enabled and disabled, comparing exit codes, output, checked traps, and resource cleanup. If they differ, the pass is wrong.
- **Focused IR shape** — confirm the intended instruction actually disappears, and that a neighbouring case *without* the proof keeps it. This catches the optimizer that “passes” by changing nothing.

A change must demonstrate both the transformation and the refusal. That is how [provenance-aware optimization](/blog/compiler-architecture) stays trustworthy: the same facts that license a rewrite are the ones the tests check it against.

## Codegen facts at the machine level

Beyond IR shape, the suite checks what actually matters on the target:

- **Cross-target layout oracle** — the compiler’s `@sizeOf`/`@alignOf` must agree with the platform C ABI for every advertised target.
- **Code-size and IR baselines** — regressions in emitted size or shape fail the build rather than accumulating.
- **Section and dead-strip checks** — per-function sections and elimination are verified, not assumed.

## Fuzzing on a pinned toolchain

A compiler is a parser of hostile input. Headers, manifests, lockfiles, protocol frames, and malformed source are all attacker-shaped, and the cheapest way to find the crash is to let a machine write the input for us. So the interesting question is not “do we fuzz?” but “does the fuzzer we describe actually run on the toolchain we ship?”

For a while the honest answer was no, and we said so plainly. This is how that changed, and what else landed alongside it.

### The toolchain blocked coverage-guided mode

Zig’s in-process fuzzer compiles its test runner with `-ffuzz`. On the pinned Zig 0.16.0 the stock runner does not build: it hands an error return trace typed `*builtin.StackTrace` to `std.debug.writeStackTrace`, which takes `*const debug.StackTrace`. One argument, two types, no build.

It is an upstream defect, not ours, and the fix is a single call. But the toolchain is pinned and read-only, so we carry the fix ourselves: `tools/fuzz_runner/test_runner_shim.zig` is a verbatim copy of the installed runner with exactly that one call changed. A checker runs with the required fuzz gate and fails if the copy drifts from the local toolchain’s runner, so a Zig upgrade forces a deliberate re-copy instead of silently diverging. The shim is a labelled workaround, not a second test harness: the deterministic corpus replay and mutation campaign remain the gates every pull request must pass.

The C side needed one more adjustment. In `--fuzz` mode the LLVM backend’s C sources are instrumented with a sanitizer-coverage runtime whose callbacks the pinned libFuzzer does not export, and whose `__sancov` counter tables then disagree with the Zig tables and abort the fuzzer before it runs a single input. The C backend is not the fuzz target, so it opts out of fuzzer instrumentation. Nothing changes outside fuzz mode.

### Sixteen parsers, one command

Coverage-guided mode now drives the same hooks as the deterministic campaign, over sixteen targets in one driver: lexer and literal decoding, parser recovery, the `araba.aon` manifest, `araba.lock`, clang AST JSON, C macro dumps and constant expressions, C type spellings, clang record-layout dumps, diagnostic JSON/human rendering, DAP and LSP framing, hand-built malformed MIR and HIR fed to the verifiers, an arbitrary multi-module resolver graph, generic substitution and declaration clone, and package publication path selection.

The archive target is the extractor we already ship: the vendored libarchive shim behind `std.compress.archive` is the untrusted-input boundary, so `araba_archive_read_{tar,zip}_first` is now fed arbitrary archives — a truncated member, a bogus size, a crafted central directory, or a `../` member name. It links the vendored C library, so it lives in its own module and sibling driver (`araba-fuzz-archive`): the default build and `araba-fuzz` stay free of that compile, while the required `test-fuzz-targets` gate still runs its replay and mutation campaign. Seeds are real ustar/zip archives built from a package payload, plus traversal-shaped and truncated members.

The substitution target is the one that took the most rethinking, because it had previously been declared out of reach. Monomorphization sits behind an internal sema entry point with no parser in front of it, so arbitrary bytes cannot name it — and feeding the resolver graph was never the same thing as driving the body. The harness instead parses a fixed template file once, then uses the fuzz input as a program for the substitution map: which template declaration to clone, and a sequence of type, integer, boolean, float, string, enum-case, and compile-time-constant bindings. Two shapes are pinned rather than left to chance — a self-referential binder cycle where `T` names `U` and `U` names `T`, which clone must terminate on, and a deeply nested type template, which is where a size or depth bound would break. Function, struct, and type clones all get driven from the same input.

The scheduled job runs two hundred thousand coverage-guided iterations and uploads the grown corpus and any crash, so a regression has an artifact rather than a line in a log. The pull-request gate stays bounded and deterministic.

### The suite stopped being the bottleneck

A verification system you do not run is a claim, not a gate, and for a while the suite was the bottleneck on every change. The cost was structural: each of the hundreds of end-to-end cases and each test file was its own compiler invocation, and every one re-resolved the whole `std` graph and re-translated its C.

Two changes made it tractable without deleting coverage. `araba test <dir>` now emits one generated module containing every selected test block and compiles it once, so the native suite is three compiler invocations instead of thirty; per-test names, `--filter`, `--list`, and failure attribution (to the exact `file:line:column`) are unchanged. Behind that, a persistent content-addressed C-translation and object cache is reused across invocations with correct invalidation and a `--no-cache` escape, which is what turns a cold leaf test from minutes into seconds on the second run. `zig build test-compile-latency` records cold and warm timings and fails when the warm path stops reusing the cache — a ratio, so it is stable on shared runners — and the scheduled `perf-long` job runs it.

The remaining limitation is named rather than hidden. Module loading is already demand-driven: untaken `std` re-exports are never loaded. Until November, though, every *loaded* module still had every method body analysed and emitted, so a test pulling in `std.io` compiled networking and filesystem code it never called. Reachability-driven emission and by-name method demand cut hello world from 2,627 emitted functions to 29, and `test-compile-latency` now also fails if that count climbs past 100. A cold compile still pays for C header translation, and that is the next cost to remove.

### A vendored advisory, closed honestly

The vendored-dependency scan flagged three advisories against zlib 1.3.1. Reachability first: the `untgz` overflow is in `contrib/`, which was never vendored; `Compress::Raw::Zlib` is a Perl distribution, not the C library. But the `crc32_combine64` CPU-consumption issue *was* reachable — `crc32.c` is compiled and `zlib.h` exposes the function to Ara code — so the pin moved to the v1.3.2 boundary rather than the advisory being waved away. Re-vendoring preserved the one local `gzguts.h` patch (`#include <unistd.h>`) that makes the `gzFile` helpers compile, and the update note now records it. The offline scan and the online OSV lookup both come back clean, and the compression round-trips still pass.

### Provenance you can verify

The ZLS reference checkout used to adapt the language server was a `0.17.0-dev` tree with no `.git`, which made every per-file `@ 3e0d0820` header unverifiable. Materializing the pin exposed three stale ledger line counts, recorded from a different revision; they are corrected, and the strict review mode now proves the checkout on this machine. CI without a checkout stays green, and a reviewer who materializes the pin gets a hard gate.

None of this is a language feature. It is the difference between claiming a guarantee and enforcing it: the fuzzer runs, the corpus grows, the advisory is cleared by evidence, and the attribution ledger can be checked. Production readiness is mostly this — making the claims scriptable.

## Every decoder is an untrusted-input boundary

A decompressor is the arch attacker-shaped surface: it takes bytes from a disk, a socket, or an upload and is *expected* to survive whatever they contain. A decoder that traps on malformed input turns a corrupt archive into a denial of service, so the rule is that a shipped decoder returns a typed error or succeeds — it never panics, and it never quietly hands back a half-decoded buffer as if it were whole.

That covers every path we ship. The pure-Ara `compress.inflate` DEFLATE/zlib/gzip decoder, the C-backed one-shot zlib/gzip/zstd/brotli/lzma wrappers, the streaming inflater, and the tar and zip extractors all resolve to a small error set at the boundary:

```ara
const inflated = std.compress.inflate(arena, frame) catch |err| switch (err) {
    error.DecompressFailed => return Response.bad(.corrupt), // damaged, truncated, or forged
    error.BufferTooSmall => return Response.bad(.oversized), // the guard before a write, not after
    else => return err,
};
```

The gate that makes the claim real is a vector corpus rather than a round-trip test. `tests/vectors/compress_inflate.vec` holds 181 decode records — 111 of them malformed — and the one-shot decoders carry their own assertions. Each failure mode is seeded deliberately, not stumbled onto by a random byte flip: a stream truncated at the halfway mark and one truncated by a single byte, a zlib header whose `FCHECK` bits no longer sum, a gzip stream with a broken magic number, another with a corrupted CRC-32 trailer, a `.xz` stream with a doctored magic byte, and a `BufferTooSmall` guard checked *before* the decoder is allowed to touch the destination. Every one of those must come back as `DecompressFailed` or `BufferTooSmall`; a decoder that traps, loops, or returns success on any of them fails the vector gate. A small mutation-fuzz campaign seeds the corpus so new damage shapes surface as a red vector rather than a production crash.

The round-trip tests still pass, unchanged — a golden that says "this input decodes to this output" is exactly as load-bearing as one that says "this input is refused." The difference is that refusal is now a specified, checked result instead of undefined behavior we hoped nobody prodded.

## Sanitizers are required — and not yet enforced in CI

Alongside fuzzing, Ara maintains AddressSanitizer, UndefinedBehaviorSanitizer, and ThreadSanitizer coverage for the runtime and concurrency paths. The sanitizer jobs are wired as gates, not as an optional extra — the same principle as the optimizer’s differential harness: a claim about absence needs something that would fail if the absence were violated. What that wiring is currently worth is stated plainly at the end of this post, under “What the gates do not yet cover”, because a job that never executes is not a gate.

The interesting part is what "coverage" meant. `--sanitize=address` and `--sanitize=thread` instrument Ara-generated functions through LLVM’s new pass manager, but LLVM 20 has no `ubsan` IR pass — clang lowers `-fsanitize=undefined` in its *frontend*. So `--sanitize=undefined` instrumented Ara’s C dependencies while Ara’s own overflow and bounds checks came from the compiler’s `araba_checked_*` helpers. That was a documented split, not a silent hole, but it meant the sanitizer a user runs over their program reported on everything except the program.

The gap is closed without inventing a pass manager plugin. When `--sanitize=undefined` is selected, MIR→LLVM lowering emits clang-compatible `__ubsan_handle_*` descriptors and helpers for signed and unsigned integer overflow, division by zero and `INT_MIN / -1`, invalid shift exponents, and out-of-bounds indexing. The same link flags already used for C objects pull in the UBSan runtime, so a report looks like an ordinary UBSan report — with file and line where the middle-end retained a span. Checked profiles without the sanitizer keep the existing panic helpers, and a clean program under `--sanitize=undefined` still runs to completion with nothing printed. The sanitizer gate now runs Ara fixtures, not only a C dependency case. Misaligned loads and the rest of clang’s frontend set are still out of scope; that stays written down rather than implied.

## Applications are in the test suite

Breadth without application proof is a catalogue. Three dogfood programs are wired into CI: a CLI/filesystem walker, an HTTP + TLS + JSON loop, and a SQLite key-value store built on C interop.

- **CLI / filesystem** — recursive `walk` with an explicit symlink and cycle policy, cross-platform path separators (accept `/` and `\`, emit `/`), flag parsing, and `lastPlatformCode()` read after a deliberate failure.
- **HTTP + TLS + JSON** — bounded request parsing, route matching, strict JSON over native `str` and owned `String`, gate-driven shutdown, and a verified TLS loop using committed PEM trust anchors.
- **SQLite KV** — the audited FFI `trust` boundary, a `Mutex(u64)` shared across threads, a `Queue(u64)` transfer, a thread-affine `localAsync` window, and a foreign handle declared `Send` once at the binding instead of at every call site.

These exist because the contracts they exercise are the ones users ask about. Public surfaces document ownership, allocation, blocking, cancellation, and cross-task transfer or sharing properties, rather than carrying an undocumented "thread-safe" label. Paths stay byte slices; JSON exposes `asStr()` so text keeps its provenance and refuses silent integer loss. HTTP/2 framing and ZIP64 remain explicitly experimental, and the dogfood apps are the gate that keeps the shipped verticals runnable on tier 1 hosts.

## Release signing is exercised before it is needed

A signed release is only as trustworthy as the last time someone actually ran the signing path. Ara’s workflow pinned every action by commit SHA and shipped a `verify-release` command for downloaded artifacts, but the keyless sign → attest → verify loop itself only ran inside the protected `release` environment on a real tag. A broken cosign installer pin or a regressing attestation step would have waited until publish day to fail.

Dispatching the release workflow now defaults to a dry run: it builds the same tier 1 artifacts, keylessly signs each host `SHA256SUMS`, attests build provenance, and then verifies with `cosign verify-blob` plus `verify-release --require-signatures --require-attestation`. It does **not** enter the protected environment and does **not** create a GitHub Release. The publish path — protected environment, reviewers, immutable publication — is unchanged.

Permissions are part of what the gate checks, not just what it uses. Default is `contents: read`; the signing jobs take only `id-token: write` and `attestations: write` for OIDC cosign and provenance, and only the publish job gets `contents: write`. The structural contract is machine-enforced: reattach the release environment to the dry-run job, drop the verify step, or grant write access to a signing job, and the release-tooling check goes red. Keyless Sigstore remains the model, so there is still no long-lived signing key in the repository — the point is that the real tooling runs before a human approves a release, under permissions that cannot publish one.

## Hermetic and reproducible

End-to-end cases run hermetically by default, so a green build means the same thing on your machine and in CI. A separate network suite covers the few cases that genuinely need the public internet, and it runs on a schedule rather than gating every change. Combined with content-addressed builds and lockfiles, “it passed” is a reproducible statement.

## What the gates do not yet cover

Every claim in this post is a claim about a gate. A gate that is wired but never executed is a comment, so here is the current state of the ones that are not yet green, stated as what they are rather than as what they are intended to become.

**The CI signal is narrower than the gate list.** The workflow file wires the mandatory targets, and that wiring is real and checked — a structural test reads the workflow and fails if a mandatory step is removed. But the workflow's push and pull-request triggers fire on the default branch only, so the branch the compiler is actually developed on receives no CI signal at all, and a run that does start there currently fails within a couple of seconds having executed zero steps, on both hosted images. That is a runner and account condition rather than a repository defect, and it is not something a reader should have to infer. Until it is resolved, no claim on this page has a green hosted run behind it, and the release-gate table in the design docs carries that caveat on the row rather than leaving it to be believed. Two mandatory targets — the backend-parity check and the C++ interop check — are in no job's step list at all, so they have never run in CI by any path.

The honest reading: every "required gate" above describes a gate as specified and locally runnable. Whether any of it is currently enforcing anything upstream of this machine is a separate question, and it is currently answered "no".

**Malformed input is bounded, not crash-free.** The fuzz targets and the malformed-decoder vector corpus cover the surfaces a machine can reach by generating bytes. Two classes of hostile input are not covered, and both are known.

*Adversarial nesting depth.* Nothing in the lexer, the parser, the SIR builder, the checker, or the walkers bounds recursion depth, so a deeply nested input overflows the stack instead of returning a diagnostic. The command-line driver happens to survive it because compilation runs on a thread with a 512 MiB stack, which converts a crash into a very large allocation rather than into a correct answer; the language server has no such thread, so the same input takes the server with it. A depth limit carrying a real diagnostic is the fix, and it is not yet written.

*Arithmetic in type layout.* Size and alignment arithmetic for very large array and struct types is unchecked, so a hostile type can overflow the layout computation. Under a checked compiler build that surfaces as a compiler panic rather than as a diagnostic about the type. A maximum-object-size limit and checked layout arithmetic are the fix, and they are not yet written either.

The difference matters because the alternative is a compiler that a sufficiently determined input can take down, and the release-gate table records this row as in progress for exactly that reason. The decompressor guarantee earlier in this post — a shipped decoder returns a typed error or succeeds, never a panic, never a half-decoded buffer as if it were whole — is unaffected and still holds. That one is a statement about the decoders we ship, and the vector corpus that proves it is a real gate that runs locally.

**What is fully realized is the least glamorous part.** The runner really is built by the pinned toolchain, the drift checker really does fail if the carried runner patch stops matching it, and the deterministic corpus is committed, so a crash is reproducible without re-running the campaign. That much holds today, on this machine, regardless of what the hosted runners are doing.

**Two gates were not measuring anything at all.** Both were found by checking rather than by reading, and both are the same shape of problem, so they are worth stating as a rule rather than as two anecdotes.

The cross-backend parity gate compiles the same corpus through both backends and compares exit status, output and the profile identity. It reported 17 passed, 4 skipped, 5 failed — and all five failures were pre-existing, because five of its eighteen committed fixtures named source files that do not exist. A gate whose fixtures have drifted out of the tree does not fail loudly; it quietly measures less and then reports a pass rate. Nothing in the fast suite could see it, because the fixtures are only ever resolved when the gate runs.

The formatter gate is worse, and it is worth describing precisely because it is the more dangerous shape. It compares `araba fmt --check` byte-for-byte, which is the right design — until the formatter is wrong. `araba fmt` dropped the trailing comma from a one-element tuple, turning `(ip,)` into `(ip)`. That is not a style preference; it is a parse-level change from a tuple to a parenthesized grouping, and the result stopped compiling. So a file containing `(ip,)` could not be both correct and formatted: the gate did not merely fail to catch the bug, it pushed its authors toward producing it. Any agent told to run the formatter before committing would have complied and broken the build.

Both now have a loss guard, which is the part that actually prevents a recurrence rather than recording a fix. A candidate format that would delete a declaration attribute is one class of loss — the `@effects(...)` ceilings that make effect checking reject a forbidden `io` or `alloc` at the call site, whose silent erasure once converted an enforced guarantee into an unchecked one. A candidate that would turn a tuple into a grouping is the second. Both refuse to apply. And the guard's own tests run *as part of the gate*, because a loss check that quietly stops detecting its class is worse than no loss check at all: it looks like coverage.

It turned out to be one class wearing several costumes, and the reason it kept
appearing is the same every time: **a key that does not cover every input the
thing it identifies actually depends on.**

- The **object** cache rekeyed on the package's sources and the resolved profile, but not on the bytes of the files the manifest declared as embedded. Change an embedded data file, rebuild, and it printed `cache hit` and linked an object compiled from the *previous* bytes. `strings` on the binary settled it: the old payload was physically in there. This one is fixed — the declared inputs are mixed in as a named key component through the single existing encoder, and the gate cross-checks the warm answer against an uncached build on every run.
- The **configure** cache has the same hole one layer up, and is **still open**. A `build.ara` may read an embedded input — `@embedFile` in a build program resolves through the same manifest table as in any other module — and that input's bytes are not in the configure key. So a build program that picked its module root from a declared input gets a byte-identical key after the input changes, reuses the runner compiled for the old bytes, and builds the previous graph. No warning, no failed gate, and not even a `cache hit` line to notice.
- A **custom step's** result cache does not key on the compiled handler it is about to execute, only on the step's declared inputs. Also open.

We are publishing the second and third as open rather than quietly rounding the number up, and the reason is worth more than the fix would have been. An attempt to close them shared the first fix's encoder so that all the caches would read an input set the same way — three encoders is three chances to drift — and it passed its own gate in the state it was written. Re-run on the merged tree, three of six checks failed: the declared-input change still produced a byte-identical key, and, worse, **two different name-to-byte assignments over the same payload set collapsed to one key.** A digest that forgets which name goes with which bytes is worse than one that ignores the inputs entirely, because it looks correct to every test that only reorders a manifest. That attempt was reverted rather than shipped, and this paragraph is the record of why.

Two things about the diagnosis are reusable. The first instance was invisible to reading the key, because the key was perfectly stable — you find this class by making the build answer a different question twice and comparing what the two binaries *did*. And the remaining instances were found by going looking after the first, which is the argument for treating a defect class as something to sweep for rather than to fix one instance of.

There is a governance point here too, and it is the part we would keep if the rest were deleted. Both gates were written and both were left **unwired** — not in the build aggregate, not as a dependency of anything that runs routinely. A gate that nothing invokes is a script; a gate that runs is a gate. The failure was not that the tests were wrong, it was that no one was asking them, and the same is true of the fixture enumeration that let the fourth instance sit unnoticed until the one gate that builds the whole standard library came along.

And the corpus-wide lesson is about where the eyes are. A compiler's own test suite proves the compiler works on the programs it was pointed at. It does not notice that a program *in the repository* stopped compiling, because the suite compiles the compiler and the corpus is data to it — and a static sweep is bounded by the set it enumerated, so it is no substitute for the gate that compiles everything. A fourth instance, a C-interop call site a projection change had invalidated, sat in the TLS module the whole time and was caught by `test-native`, the gate that builds the entire standard library rather than the fixtures a sweep happened to list.

## A list of the broken things is not a gate

The failures above were all found by a person looking. That is the weak version
of verification, and it has a measurable failure rate: this repository's count of
broken registered end-to-end cases was written down by hand four separate times
and was wrong every time — seven, then eleven, then twelve, then a number the
machine disagreed with again. Every hand-built count was an undercount. Not one
of them caught a case that was already known, and the reason is the same in all
four: **a list assembled by a person is a check that cannot see what it covers.**

The list also had a second blind spot, and it is the more embarrassing one.
“Does it compile” is the wrong question for a case registered as a program that
is supposed to *run*, and every one of those inventories asked it. A registered
`positive_cases` entry has an expected exit code. Asking only whether it builds
cannot distinguish a working program from a program that returns the wrong
number, and the two are not remotely equivalent.

It took an actual miscompilation to make that concrete. A MIR pass folds a
branch whose condition it can prove, tracking each local's constant across a
block. It updated that table for a store to a local's own address, but not for a
store through a *computed* pointer — so a local written through a pointer kept
its old constant and the branch folded on a value the program had already
overwritten. The emitted IR was `icmp ne` followed by an unconditional `br`: the
comparison was computed and then ignored. A registered fixture that stores
through an `@alignCast` result, asserts the new value, and returns 42 returned
**2**, cleanly, with no diagnostic and no warning, because a folded branch is not
an error. It had been answering wrongly for as long as the pass existed, and
nothing in the repository could see it, because the one thing that builds those
fixtures is the end-to-end step, whose failure reads as a test result.

A store whose address is not a local address, plus every memory-writing form that
can reach an escaped address — bitfield stores, `memset`/`memcpy`/`memmove`,
the atomic read-modify-write and store, and the compare-exchange — now drops the
tracked table on the same terms a call already did. The fix carries a soundness
contract at the top of the file, three unit tests including a positive control
that a *direct* store still folds, and a registered fixture with eight pointer
and atomic shapes whose failures return 101–108 so a wrong answer is
identifiable rather than merely detectable.

The response is a gate rather than another list. It parses `build.zig` and
enumerates the case tables itself, so it carries no inventory of its own and a
case added to the build is covered automatically: 663 cases across 7 tables,
plus 33 hand-wired sources whose existence it checks. It **compiles and runs**
each one and reports four outcomes, because they mean different things — green,
a red case, a usage error, and an *integrity* error meaning the file it parsed is
not the file the build is running. A red case exits 1 and is called a repository
defect rather than a test result; an unreadable table exits 3. That distinction
is the gate's actual product. A step whose failure is indistinguishable from a
behavioural break trains everyone to read it as the latter.

It is required to demonstrate both failure shapes on demand, and the second
demonstration is the one that matters: a planted case that compiles cleanly and
answers wrongly — a green fixture with a wrong expected exit code — is reported
as an exit mismatch, with both numbers. Building the demonstration is the only
way to know the detector still fires, so its own self-test runs as a dependency
of the gate. A guard that has quietly stopped detecting its class is worse than
no guard, because it looks like coverage.

**The gate immediately earned its place by disagreeing with us.** Over the cases
the hand-built lists named, it reported four green and nine red — and five of
those nine carried the *same diagnostic at the same span*, `A3012` at
`std/src/net/http.ara:1364`. Five entries in a list had been five lines of work
that were one bug. The first fix for that class was a single unresolved method
call, and no amount of reading the file would have found it as quickly as
counting identical spans.

## A green build that prints an error is the worst of both

This one is worth telling as a correction rather than a victory, because the
thing we were looking for turned out to be the thing that was lying to us.

We had concluded that `zig build test-unit` reported success while its test
binary panicked, and we had a table to prove it: with four `std.debug.print`
calls in the tree the step printed `failed command:` into its log and exited 0;
with them removed it printed nothing and exited 0. The `failed command:` line was
the symptom. We removed the prints, and the symptom went away.

**The exit code was 0 in both rows.** The table never showed a failure. It was
equally consistent with two stories — the prints corrupting the build runner's
protocol, or **the prints writing to stderr and the runner echoing stderr back as
an error message** — and the second is what was happening. Zig's build runner
prints an error message for any step with non-empty stderr regardless of the
step's result, and its `result_failed_command` flag is set when a step is spawned
and never cleared when it succeeds. So the `failed command:` line was the prints'
own output, reflected. We removed the echo, not a failure.

The corroborating evidence was worse. A `panic: internal test runner failure:
EndOfStream` did appear — but only when the test binary was run **by hand** with
`--listen=-`, which turns it into a server for a protocol stream nobody was
providing. That is not what the build does. It was not evidence, and treating it
as evidence was the error.

So the hunt continued, and the real defect is one layer down. In Zig 0.16,
`addRunArtifact` calls `enableTestRunnerMode()` for a test-server host and adds
`expectExitCode(0)` **only on the other branch** — so on the server path the step
carried no exit-status check at all. That is now closed, by putting the check
where it was missing rather than wrapping the step in something that notices: a
run created with `Step.Run.create` plus `addArtifactArg` so `--listen=-` is never
passed, a completion marker matched on stderr, `expectExitCode(0)` as the actual
verdict, and `has_side_effects` so the run is never cached.

Two things about how it was found are the transferable part. **A planted
failure settles a premise.** The filed claim was that a failing unit test exits
0; planting a broken expectation in a suite the step runs and measuring the base
build refuted it in one command, and everything after that was building on real
ground. And **a measurement consistent with two hypotheses needs a second
experiment**, especially when one of them confirms what you already believed. We
had a table, it agreed with our story, and that is precisely why it deserved
scrutiny rather than satisfaction.

The gate now has its own regression test, demonstrated rather than asserted:
delete the single `run.expectExitCode(0)` line and an *unrelated* step fails,
naming the step that lost its termination check. The failing fixture is generated
from the build file, so a deliberately failing test is never committed,
inventoried, or collected.

And the two detection methods this repository had been using are both wrong, in
ways worth stating because they look right. `failed command:` does not mean red —
**the real signal is an `error:` line**, and a log with `failed command:`, no
`error:`, and no `Build Summary:` is a green build. And a log's line count does
not distinguish a step that ran from a step that was cached: green `check` and
green `test-pending` are both zero-line, and the only signal is
`--summary all`, which prints `cached` or `success <time>` or `failure` per step.
A third case is quieter than either: a test binary that writes to the *protocol*
stream hangs the build forever, with an empty log and no exit at all.

The `test-pending` finding is its own small lesson. That step **measures nothing
at all** — the pending table is empty, so the step has zero dependencies, exits
0, and reports itself cached. It has been quoted as a green gate. A gate whose
table is empty cannot fail, and the fix for that is to make the emptiness a
checked fact, exactly as the corpus inventory already treats an empty case table.

The four prints were still worth removing, and they are still gone. They were
redundant — a rejected dependency URL is already a named diagnostic carrying the
URL and the reason, and a failed fetch is already a named diagnostic naming the
dependency — and they narrated unconditionally from a library path, on a stream
that a caller may be parsing. That is a real defect on its own account, with no
gate involved. What was never true is the story about what they had broken.

## A case that can never pass is indistinguishable from a regression

The last shape is smaller and was sitting in plain sight. A registered end-to-end
case builds and installs a host program, generates a C header, and produces a
shared library — all of which work — and then asserts that the library is named
`libplugin.so`. On macOS the toolchain correctly writes `libplugin.dylib`. The
script contains no platform handling at all: a search for `darwin`, `uname`, or
`.dylib` in it returns zero matches. So the case is permanently red on macOS
while the thing it is checking works perfectly, and from outside it is
indistinguishable from a case that is red because of a real regression.

It was found only because a full end-to-end run was started and read to its
first failure rather than assumed. The fix is to assert on the name the
toolchain actually produced, and the wider sweep is to look for the same
hardcoding in every registered shell fixture — `.so` assumptions, `ldd`,
`readelf`, `/proc`, an assumed toolchain path. The rule that comes out of it is
the one worth keeping: an assertion about the *host* has to say so when it does
not apply, by name. A case that silently vanishes is as bad as one that is
permanently red, and both are worse than a case that reports “not applicable
here” and gets counted separately.

## Why this is a language feature

The usual split is that a language ships, and testing is a thing you figure out. Ara’s position is that the guarantees are only as real as the evidence behind them. If the compiler says a check is redundant, there is a test showing the trap is unreachable. If it says a function does not allocate, there is a check that would fail if it did. If it says it fuzzes on the pinned toolchain, the runner actually builds and the corpus actually grows. Verification is how “safe” and “fast” stop being claims.

**Further reading:**

- 🧰 [Developer Tools guide](/docs/guide/developer-tools)
- 📘 [Standard Library guide](/docs/guide/standard-library)
- 💻 [Contribute on GitHub](https://github.com/SOG-web/araba)
