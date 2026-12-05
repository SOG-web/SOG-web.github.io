---
title: "Tooling and Docs: Identity All the Way to the Editor"
description: "Stable diagnostic codes, identity-based navigation and completion on incomplete buffers, layered editor configuration with exact invalidation, one format template that selects its sink and is verified by the compiler before it runs, typed log records, secrets that stay redacted through every sink, a make executor that runs custom steps and promoted outputs, and a reference manual generated from typed HIR — one model, applied across the whole toolchain."
date: 2026-09-18
type: blog
authors: ["The Ara Team"]
---

A toolchain is only as precise as the identities it shares. Ara's compiler never keys a fact on a name or a path, and that decision pays out everywhere a program is touched rather than merely compiled: diagnostics that carry stable codes and spans, navigation that resolves to a `DefId` instead of matching spellings, completion that works while the buffer does not parse, configuration and invalidation that match the layer a change affects, formatting and logging built on one template engine, a make executor that runs the build graph the declaration language describes, and a reference manual generated from the compiler's own typed HIR.

This is the tooling half of that story — what you see in the editor, at the call site, on the command line, and in the docs.

## Diagnostics are an interface

A compiler error is the most-read documentation a language has. If it names only the symptom, every occurrence costs a search. If it names the contract and the repair, the language teaches itself. Ara treats diagnostics as a structured interface rather than a formatted string.

Every diagnostic has a stable code — `A3032`, `A4010`, and so on — that does not change when the prose does. That lets tools, tests, and documentation reference the same identity:

```
error[A3030]: returning or storing a pointer/slice into a resource through *Resource can dangle after the owner drops
  --> fs.ara:984:20
    |
984 |     return Entry { .name = name, .kind = entryKind(d_type as u32) };
    |                    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ Resource interior view escapes through API
    |
    = help: return/move the whole resource, or use the Steal API (`move` + `forget`) before returning an interior pointer
```

The code is what you branch on in a script; the spans are what you navigate to; the help is what you read when you want to fix it.

A useful error often involves two places: where a value escaped and where its owner was invalidated. Ara diagnostics carry a primary span plus secondary spans, so the "view origin" and the "owner invalidation" can both be shown. That is the difference between "this is wrong" and "here is the relationship you missed."

The editor also preserves which source owns each span. An error in an imported
Ara module appears at the importing root with a link to the dependency's actual
range, including on a warm cache hit. C translation failures carry the Ara
import and Clang's header location when available. Related information owns its
URI and label after the analysis snapshot is released. If graph analysis fails
because of an infrastructure error, the editor reports failed analysis instead
of publishing a reduced graph as clean. A function-local import preserves its
original frontend error when the branch is taken, while an untaken compile-time
branch remains non-fatal. Infrastructure errors also produce a standard error
notification for clients that do not support the experimental analysis status.

Editor analysis now captures open Ara files together before discovering imports.
An unsaved dependency change refreshes its open importers without saving; closing
that buffer restores the saved source. New unsaved modules participate in normal
package resolution, including file/directory ambiguity checks. Older analysis
cannot publish after a dependency revision changes. The loader uses the same
compiler source identities and leaves source files and dependency resolution
state on disk unchanged. The `workspace_overlay` protocol case and native
regressions gate this behavior; broader cancellation, memory and packaged-editor
acceptance remain open under the LSP preview status.

The same diagnostic is rendered three ways from one data structure:

- **human** — the annotated snippet above;
- **JSON** — structured fields for editors and scripts, with `code` and `primary_span`;
- **LSP** — delivered to the language server for inline squiggles and quick fixes.

Because the three share the data, a diagnostic added for the compiler automatically appears in the editor, and a tool that understands a code today keeps understanding it tomorrow.

Syntax errors follow the same rule. A missing `;` used to read `unexpected token` at the first token of the next line. The parser now says what it needed and where it was missing, with the token it found as a related location:

```
error[A2001]: expected `;`
 --> main.ara:2:16
  |
2 |     const a = 5
  |                ^ Unexpected syntax
  = note: found `return`
  = fix: insert `;`
```

Noise is part of the interface too. Warnings located in a dependency, including the standard library, are not something the person building their own package can act on, so they are hidden by default; `--show-dependency-warnings` brings them back, and checking that package directly still shows them.

A refusal should come with the smallest reasonable next step. When the compiler cannot prove an access, it says which contract is missing and how to satisfy it. That matters most for Ara's inference-based safety model: where a conservative rejection is possible, the repair should be *local* — a raw type here, a scoped borrow there — never a request to refactor the program.

Effects are where this shows up most clearly. A call that breaches a declared ceiling produces a message that names the effect, the offending call, and the fix:

```
error[A4010]: @effects(no_alloc) is violated
  --> handler.ara:12:9
   |
12 |     const buf = try allocator.alloc(u8, n);
   |         ^^^ `alloc` is not allowed here
   = help: pass a caller-provided buffer, or drop `no_alloc` from @effects and document the allocation
```

Stable codes are a promise: a script that fails a build on `A4010`, or a test that asserts a code and span, should not break when the wording improves. It is the same reason the language commits to semantic identities rather than source spelling internally — a stable name is what makes tooling possible, whether the name refers to a declaration or a diagnostic. The goal is that reading a compiler error is not a detour; it is the shortest path to understanding the rule. The full catalog lives in the generated [diagnostics reference](/docs/language-reference/diagnostics).

## Identity-based navigation

Rename a local named `value`, when two structs in the file also have a field named `value` and a third module imports a function by that name. A text-based language server has to guess which of those you meant. Ara does not guess: the compiler already proved which declaration every spelled reference denotes, and the language server now asks it.

**Use-site identity in the compiler.** Sema records a `ReferenceSite` for every resolved identifier, field access, and call callee: the reference's own source span plus the local, global, field, or function it resolves to. `query.useSiteAt(hir, offset)` answers "what does the thing at this byte offset denote?", and the language server's `Snapshot.useIdentityAt` exposes it over the graph it already holds — no second symbol table, no re-parse.

**Navigation reads identities.** Hover, inlay hints, completion, and receiver/return-type resolution read the recorded target directly. A local at a use site is `(function, local)`; two same-spelled locals in nested scopes are two different locals. A field is the aggregate plus the field ordinal, so two same-spelled fields in different structs never collide. A single-part call callee is the resolved function.

Binding hints now combine inferred type and transfer/share facts in one compact
label. Send is `→` or `↛`; Sync is `↔` or `↮`. The tooltip keeps the full type
and derivation. Generic instances show `Name(…)`, long types are shortened
without splitting UTF-8, and explicit move/drop syntax receives no duplicate
ownership reminder. Conditional moves and loan conflicts retain `?` and `⚠`
with tooltip detail. Independent category settings and packaged editor visual
review remain open in OLA-2532.

**References and rename are identity-based.** The cursor's symbol becomes an identity — a same-file local/field, or a module-scope key built from the declaring module's logical name plus the declaration's kind and name. Occurrences are then collected by walking the ordered-container AST and resolving each path, identifier, and field through the same query. Qualified member paths like `a.work()` resolve through the import bindings as a whole, so the member name is joined to its declaration rather than matched alone. The old byte-scan occurrence collectors are gone. And rename refuses rather than guesses: when the compiler cannot bind the symbol — an unresolved name, an incomplete buffer — rename returns nothing. A language server that edits the wrong symbol is worse than one that declines.

Navigation is only as precise as resolution. A selective-import member alias, `const work_alias = module.work;`, was resolving to the alias spelling instead of the source declaration, so the compiler rejected calls through it. That is fixed: an alias denotes `module.work`, and that identity flows through to the editor.

Concurrency transfer and sharing facts now come from the same place as the rest of hover: `Send`/`Sync` are read from the compiler's `concurrencyProperties` for the identity under the cursor, not re-derived from the spelling, and the quiet defaults — a derived `Send`+`Sync` value, an ordinary `*T` that is `!Sync` — stay silent rather than adding noise to every tooltip. Scoped-borrow traces are the remaining piece rendered from recovered syntax, and workspace re-resolution still consumes a single coarse invalidation hook. Both are named here because they are the places where the editor is not yet reading the compiler.

## The editor sees identity, even while you type

A language server spends most of its life looking at code that is *wrong*. Between two keystrokes, `var q = p.;` is not a program — it does not parse, it does not typecheck, and a conventional compiler pipeline simply stops. Ara's editor tooling used to stop there too, then fall back to matching names in the recovered syntax tree: find a binding spelled `p`, read the type it was annotated with, and find a container with that spelling. It worked, but it was exactly the shortcut the compiler itself refuses to take. The language server now closes that gap: incomplete buffers are lowered and analyzed so the identity query the rest of the editor uses — `DefId`, `TypeId`, use-site bindings, declaration spans — is available while you type.

The hard case is the buffer that does not parse. There is no module graph to resolve against, and sema never runs, so the tooling falls back to spelling on the full-server path only for imports it cannot load. The fix is not to special-case the editor's guesses — it is to run the same frontend on the recovered tree:

- The recovered AST is lowered to SIR.
- Every `@import` the buffer-only frontend cannot load is bound to an empty stub module, so resolution and sema still run on the rest of the file.
- The snapshot gets a single-module resolver graph, so `declarationIdentity` and `definitionLocation` resolve same-file declarations by identity.

`Point.|` now resolves its container through the graph and joins the identity-resolved declaration span to the open file's SIR. `p.|` resolves its receiver through HIR. The name-keyed container scan is gone; when there is no identity, completion offers nothing rather than a guess.

The "fill missing `switch` arms" quick fix got the same treatment. It has to answer two questions on an incomplete buffer: what type is the scrutinee, and which cases are already covered? It now reads the scrutinee's declared type through a binding, a `base.field` access, or a `callee(...)` call, so field-access and expression-position switches are covered. Coverage is guard-aware: a case reached only through `pattern if guard =>` is still offered, because the guard can fall through. Tuple payloads get one capture per element (`.pair => |value_0, value_1|`), while scalar and struct payloads keep a single capture and payload-less cases stay bare. Pattern fill is enum- and union-shaped today; for an open type whose arms cannot be enumerated from the declaration, the fix offers nothing.

Two long-standing testing gaps closed alongside. The Zig-native suite now builds a real multi-module fixture on disk and resolves imports through the same loader the server uses, covering cross-module definition, hover, and workspace symbols. It also drives the debounced `didOpen`/`didChange` → `publishDiagnostics` path, cancellation, and non-`utf-16` position negotiation deterministically, with no wall-clock sleeps. The Python JSON-RPC goldens remain the wire contract, unchanged where behavior was already correct, with new goldens for the rich-switch and member-binding paths.

The residual is stated plainly: a malformed use such as `p` in `p.|` still joins the compiler's scoped local table by name, because sema records no use-site identity for an expression that never resolves. That bridge is the last name-keyed lookup left on this path.

## Editors learn the workspace

A language server has two jobs it can quietly get wrong: honouring the user's intent, and reacting to the filesystem. If a setting is discoverable in one editor but not another, or a saved dependency does not refresh the open buffer, the editor feels broken even when the compiler is correct. Both halves land in `araba-lsp`: a single configuration model with a committed schema, and invalidation precise enough to only redo what changed.

Every option the server reacts to lives in one place, `tools/language_server/features/configuration.zig`, and is applied through one layered pipeline. Later layers win per key, and a key that is absent leaves the current value alone:

1. the global `ara.json` (`$ARABA_CONFIG_DIR/ara.json`, else `$XDG_CONFIG_HOME/araba/ara.json`, else `$HOME/.config/araba/ara.json`);
2. the workspace `ara.json` at each workspace root;
3. `initializationOptions` passed at launch;
4. the `workspace/didChangeConfiguration` push.

A partial push never silently disables a feature, because a missing key is not a `false`. A key with the wrong type is not coerced either: it is ignored and surfaced to the client as a `window/showMessage` error, so a typo in `"yes"` for a boolean fails loudly instead of leaving the editor quietly misconfigured. The same keys reach the server whether the editor pushes or pulls. VS Code forwards its `araba.*` section; Zed answers the server's `workspace/configuration` request, which the server sends during `initialized` when the client advertises support. The committed schema is documented in [Editor Support](/docs/editor-support), and both editor integrations expose the same names.

`workspace/didChangeWatchedFiles` used to drop every open document's snapshot and start over. It now classifies the change first:

- a package, lock, or build change (`araba.aon`, `araba.lock`, `build.ara`) re-resolves the workspace and drops every snapshot, because which files belong to the workspace can change;
- a C header change (`*.h`, `*.hpp`) clears the C-module translation cache. The cache key is the set of headers and defines, not their bytes, so a content-only header edit would otherwise serve stale translated declarations;
- an ordinary `.ara` change drops only the snapshots whose loaded module graph contains that path (`Snapshot.dependsOn`), then re-runs the debounced analysis for just those documents.

The watchers now cover headers too, so a C module's translated surface is observed at all. The workspace symbol index follows the same rule: a source change drops one URI's facts, while a package or build change clears the index. The result is not "a cache never goes stale" by assertion; it is that the exact layer a change can affect is the layer that is rebuilt. A deleted file cannot linger, and an unchanged file is not re-read.

The same discipline applies to the two features that read a lot at once. CodeLens inspectors are opt-in, read-only compiler views, and now have focused native coverage asserting that each one renders exactly what it claims — including that "Why trust?" says it does **not** invent justifications. `workspace/symbol` gained a word-initials signature next to its trigram index, so an acronym like `SCT` reaches `SalamanderCrabThing` without a per-query linear scan, and the workspace file list is walked once and invalidated by the watcher events instead of re-walked on every query.

Build-on-save ships as an opt-in (`buildOnSave`), and it depends on a driver fix in the same change: `araba --diagnostic-format=json <subcommand>` used to misroute to a `FileNotFound` internal error, so the server could not stream structured build diagnostics; the driver now accepts the flag before or after `check`/`build` and forwards it to the step it runs. Saving an `.ara` file inside a package spawns `araba build --diagnostic-format=json check` out of process and feeds the parsed schema-version-1 objects through the `.build` diagnostics tag, clearing them when a clean run no longer mentions the file. Process lifecycle is covered too: `exit` cancels and joins every in-flight job before teardown, so the debug allocator's leak check runs even when the editor quits mid-analysis.

## One template; the destination selects the sink

The same idea runs the formatting and logging surfaces: one engine, one grammar, and the call site chooses where the bytes go. Formatting and logging are the most-written parts of a systems program, and hand-built formatter values — a buffer or allocator or writer chosen at every call site, handed to a logger that could only accept bytes — gave tools nothing to inspect.

`std.text.template` is one engine. The entry point you call selects the destination: a writer, an allocator, a fixed buffer, or a log record.

```ara
const template = @import("std.text.template");

var args: [2]template.Arg = [
    template.named("method", template.string("GET")),
    template.named("status", template.uint(200)),
];
var buf: [32]u8 = [0];
_ = template.formatBuf(buf[0..], "{method} -> {status:>4}", args[0..]) orelse return;
// "GET ->  200"
```

The grammar is `{`, an optional name or index, an optional `:spec`, `}`; `{{` and `}}` are literal braces. Names bind to named arguments, `{}` binds positionally, `{N}` binds an explicit index, and the spec body is the same grammar the low-level engine always implemented: fill, alignment, sign, `#`, zero padding, width, precision, the type bytes `b c d e E f g o p s x X`, and dynamic `*`.

`std.text.render` renders a value without per-call boilerplate:

```ara
const render = @import("std.text.render");
var buf: [32]u8 = [0];
_ = render.renderBuf(buf[0..], 200);   // "200"
_ = render.renderBuf(buf[0..], -42);   // "-42"
_ = render.renderBuf(buf[0..], 3.25);  // "3.25"
```

Rendering is deterministic and never prints an address. A type overrides the default by implementing the `Format` interface. Scalar rendering is derived from the type through comptime reflection; aggregates render one level deep — structs as `Name { field: value, ... }`, enums by `@tagName`, tagged unions by `@activeTag` plus `@payload`, with `@TypeOf` supplying each field's type. A nested aggregate field renders as its declared type name, because generic instantiation precedes the `comptime for` unroll that would walk it.

## Logging is a record, not a string

`std.log` keeps its string API and adds typed records:

```ara
var fields: [3]std.log.Field = [
    std.log.str("method", "GET"),
    std.log.str("path", "/"),
    std.log.uint("status", 200),
];
logger.emitInfo("request", fields[0..]);
// [INFO] request method=GET path=/ status=200
```

Field order is declaration order. A `LogSink` decides how a record renders: `HumanSink` writes `[INFO] event field=value ...`, `JsonSink` writes one object per record with a deterministic key order, and `CaptureSink` captures the bytes for hermetic tests. Every sink escapes control characters — including newlines — in the event name and string values, so a value can never forge or split a record. There is no global logger and no hidden allocation: a record renders into a fixed stack buffer.

### Checked at the call site, planned out of the runtime

A typo in a template used to be a value you handled: malformed placeholders came
back as `template.Error` at run time, and a misspelled field name simply failed
to bind. Now the typed entry points are checked by the compiler, with the same
span precision as any other diagnostic:

```ara
template.validate("{method} {status}", Request);   // compiles
template.validate("{nope} {status}", Request);     // A3043, span on `nope`
```

Unknown fields, unused arguments, out-of-range positional indices, and arity
mistakes are rejected, and so is a *spec* that does not fit the argument's type:
`{method:d}` against a string field and `{1:f}` against an integer field are both
`A3043`, primary span on the placeholder. The same spec/type table applies to
named, positional, and indexed placeholders.

Checking the template is only half of it. The typed paths — `template.format`,
`formatAllocTyped`, `formatWriterTyped` — lower through a `@formatPlan(tpl)`
blob: a versioned bytecode plan in read-only data that literal runs and
pre-parsed specs are read from, so the runtime brace scanner is never called for
a template the compiler already parsed. The `Arg`-slice path keeps the scanner,
because there the template genuinely is dynamic; an IR-shape check pins exactly
that split, asserting the planned path makes zero scanner calls while the
dynamic path retains them. The C side is verified the same way rather than by
string matching: `printf`-family checks key on the resolved export and link
identity, `%n` is rejected, and static arguments are typed (`A3050`).

## Redaction is a property of the value

Secrets leak through formatting in every language that treats rendering as
"print whatever bytes you hand me." Ara makes the redaction part of the type, so
the boundary that prints is the boundary that refuses.

`std.text.secret.Secret(T)` is a move-only type factory. Instantiations such as
`Secret([]const u8)` and `Secret(u64)` carry an `impl Format` that always writes
`[redacted]`, discovered by the renderer through `reflect.implements` — so a
secret redacts both at the top level and nested inside any aggregate, with no
code in the enclosing type:

```ara
const secret = @import("std.text.secret");
const render = @import("std.text.render");

var token = secret.Secret([]const u8).wrap("super-secret-token");
var buf: [32]u8 = [0];
_ = render.renderBuf(buf[0..], token); // "[redacted]"
_ = token.raw();                       // only here; consumes the secret
```

The payload is readable only through that explicit, consuming `raw` unwrap. The
`@(secret)` declaration attribute carries the same fact on a type or a single
struct field, and `reflect.is_secret(T)` plus an `is_secret` member on field
descriptors let the renderer redact before it walks anything — so a password
field stays hidden while its siblings render normally. Structured logging has its
own constructor, `log.secret(name, &token)`, which never reads the payload, so
the human and JSON sinks both emit the marker; typed panic messages render first
and only then raise, so abort output never sees the raw value either.

The guarantee does not weaken under a spec. `Format.format` takes no format
specifier, so width and padding can only apply to the already-redacted marker,
and a hygienic interpolated template (`@captureTemplate`) routes captured secrets
through the same engine. What is still direction: an effect that says *cannot
log here*, which waits on effect rows.



## The executor runs the graph

Typed paths, generated outputs with exactly one producer, declared tools with argument arrays, deterministic globs, and custom steps that declare their inputs, outputs, and cacheability describe a build. None of it is a build system until the make executor runs it.

**Custom steps run during make.** A custom step is work that is not a process invocation. Its body is package code, declared in `build.ara` and captured as a function value when the configure program runs:

```ara
_ = try b.addCustomStep(.{
    .name = "assemble",
    .handler = assembleStep,
    .inputs = [generated],
    .outputs = [Path { .category = .generated_file, .root_relative = "generated/table.txt" }],
    .workdir = .output,
});

fn assembleStep(ctx: *StepContext) bool {
    fs.writeFile(ctx.outputs[0], "assembled\n") catch {
        ctx.fail("could not write the assembled output");
        return false;
    };
    return true;
}
```

The executor re-invokes the already-compiled, content-addressed configure runner in a make mode, hands the handler its absolute declared inputs, the staged destination of each output, and private temp/output directories, then validates and promotes the result. The handler holds no `*Build`, so it cannot mutate the finalized graph, and it never runs during configure. A failure names the step and its `build.ara` declaration site.

**A dependency's artifact runs as a tool.** A package can export an artifact; a dependent can *use* it:

```ara
const generator = try b.buildDependency("toolgen");
const gen_tool = try generator.exportArtifactTool(b, "gen-tool", "gen_tool");

_ = try b.addSystemCommand(.{
    .name = "generate",
    .tool = gen_tool,
    .args = ["generated/answer.txt", "forty-two"],
    .outputs = [Path { .category = .generated_file, .root_relative = "generated/answer.txt" }],
    .workdir = .output,
});
```

The executor builds the dependency's exported artifact for the host, then runs it with the declared argument array. Host and target stay distinct: a dependency artifact built for a different triple than the host is refused rather than executed silently, because running a foreign artifact requires an explicit runner. `tests/bootstrap/build_ara_tool/` is the conformance fixture — a real host build-dependency tool writes the generated file, and the consuming app returns 42.

**Workdirs, fingerprints, and default-deny permissions.**

- **Step-scoped working directories.** A command or custom step runs under `.package` (the package root, writing in place), `.temp`, or `.output` (private directories under `.araba-cache/steps/<name>/`). A `.temp`/`.output` step's declared outputs are written to the step directory, validated there, then renamed into the package tree, so a reader never sees a partial output.
- **Content-fingerprinted directories.** A deterministic glob carries a Merkle fingerprint over the matched files' relative paths and bytes, folded into the cache identity. Changing a matched file's content invalidates the step even though the matched path set is unchanged.
- **Sandbox permissions are checked, not ignored.** A step's declared `read_any`/`write_any`/`network`/`spawn` permissions are denied by default. A step that declares one is refused with its declaration site unless the invocation passes `--allow-sandbox`. `build.ara` cannot grant itself network or unrestricted filesystem authority. The enforcement is a grant check at the executor boundary; OS-level confinement of a running step is a separate layer.

**Workspace inheritance is consumed, not just parsed.** `ResolvedPackage` exposes `effectiveEdition`, `effectiveLicense`, `effectiveAraVersion`, and `effectiveRepository` over the already-frozen metadata, so the package CLI, the publisher, and the build runner read the same inherited values. `araba pkg check` prints them with their origin (`edition=2026 (inherited)`), the publisher emits an effective-metadata sidecar, and the build runner renders the effective edition from the shared accessor.

Two boundaries stay open and are worth knowing before you lean on them: cooperative custom-step cancellation plus the ambient clock are process-level until the make loop is signal-aware, and a workspace member that has not been published still has no registry-side consumer for its effective-metadata sidecar. Generated module roots, by contrast, are fully consumed: a declared module whose root is a `GeneratedFile` becomes a typed non-`.h` binding, and a generated header resolves through ordinary `.h` dispatch — see [Packages and Builds](/blog/packages-and-builds).

## Semantic checks stop at semantic verification

`araba check` and `araba build check` share the semantic stop boundary. They
resolve inputs, translate required C headers, analyze the program and verify HIR.
They finish before MIR, LLVM emission and linking, without creating or replacing
user executables, debug artifacts or dumps. Package configuration and declared
input generators still run when imports depend on their results; those programs
can require a compiler or linker themselves.

The selected program also controls imported body analysis. Imported `test`
bodies and their private test-only import chains stay outside executable analysis.
Selecting the file with `araba test` still checks and runs its tests. Ordinary
imported free functions retain their headers while body selection follows resolved
`DefId` references through calls, callbacks and their transitive dependencies.
Methods, drop bodies, generic instances, exports and compile-time type builders
and implicit backend runtime hooks remain conservative roots. Function-local
module imports participate in the closure. Prerequisite generic expansion and
type/header validation remain conservative. Required bodies still participate in provenance and
effect analysis, and loaded declaration headers still support coherence.

One leftover hashing test was still an ordinary `__araba_test_0` function.
Restoring its `test` declaration lets the loader exclude its testing/rendering/IO
imports from Redis without treating generated-looking names specially. In a serial
comparison of the original Redis fixture, warm HIR checks with loading traces fell
from a median 13.66 seconds to 1.80 seconds; analyzed bodies fell from 8,298 to 716,
and C modules from 30 to 3. The import-free control stayed around 0.16 seconds.
These are measurements of that fixture and command, including trace overhead;
they are not a general build-time guarantee.

This is a bounded selection policy, with conservative roots that can retain more
work than an executable ultimately needs. The check boundary and imported-body
regressions exercise the real compiler; they do not substitute a cached object
for a successful semantic check. See the [check and reachability audit](https://github.com/SOG-web/araba/blob/compiler-rewrite/audits/compiler/2026-10-10-check-and-reachability/README.md)
for binary identities, base comparisons and validation limits.

## C translation belongs to the compiler cache

Opening an Ara file that imports C can involve several Clang processes: the
syntax tree, macros, record layouts and transitive header list all contribute to
the translated view. The editor now reuses the compiler's verified artifacts
instead of independently repeating that work on every server restart. The
artifact format and ABI checks are the compiler's existing ones. Clang now
records transitive dependencies during the AST pass, and the three independent
AST/macro probes can run concurrently with translation-owned scratch files and
separate allocators. This removes a separate preprocessing pass without dropping system
headers from cache validation.

An in-memory hit still checks the live frontend identity, options and recorded
header contents. A changed transitive header replaces the affected view while
snapshots borrowing the previous view keep it alive until they finish. Different
C keys construct independently, and none of this work holds the Ara parse-cache
lock. A failed required translation produces `A5007` and is retried after repair;
it is never remembered as a successfully translated empty module. Function-local
imports preserve the compiler's rule that an untaken target-only branch need not
translate successfully. Their header discovery now follows the owning package's
source/build roots, including nested dependencies, instead of depending on the
server's working directory. Configured bindings keep their ownership and
ambiguity checks.

This is a focused integration fix. Bounded scheduling, cancellation, cache memory
budgets and sustained workspace performance remain separate open work; the
editor's preview status is unchanged.

### Document analysis shares the completed revision

Features and diagnostics now claim the same document analysis slot. A feature
request that completes a graph installs it for the matching revision, and later
requests and diagnostics acquire that snapshot. A busy request returns the
protocol's `ServerCancelled` response; imported-call hints do not silently
change because another request owns the slot.

Core graph construction, request workers/copied messages, and diagnostic
admission are bounded. Diagnostic edits queue in the existing document record,
coalesce to the newest revision, and yield a continuously edited file to other
queued files. EOF and transport errors run worker cancellation/join teardown.
Opt-in build-on-save now admits one external build at a time, coalesces queued
saves without copying every buffer, and discards obsolete saved revisions before
launch. Active builds retain the existing stale-publication checks.
Build-on-save also distinguishes a clean compiler exit from semantic failure
and incomplete output. A crash or malformed diagnostic stream shows a failure
message and cannot clear unproved errors. Output, diagnostic counts, source reads
and execution time have explicit bounds; related build spans carry their source
file rather than borrowing the root file's coordinates.

Active build-on-save work now watches its captured workspace revision too.
Edits, watched files, configuration changes and document closure cancel the
process runner, which reaps its direct child before the admission slot opens
for another save. EOF and ordinary exit join the same work. Transport failures
log to stderr and retain exit 1 after cleanup, without Debug stack-trace
symbolization delaying that path. Descendant accounting and transport budgets
remain open.

Stdio admission now checks body length before allocation and limits header
bytes/fields plus JSON nesting/items before the real parser. Oversized framing
closes the stream after ordinary worker teardown; bounded malformed JSON keeps
its recovery path. These are transport bounds, not a retained-workspace memory
budget or a production-readiness claim.

Request cancellation and document supersession now reach module loading and
semantic phase/expression/statement checks through the existing compiler query
context. Cancelled work cannot fall back to a smaller buffer graph. Worker token
storage remains owned by the worker, and snapshot/cache references release on
cancellation paths.
This is a scheduling checkpoint under OLA-2534: finer cancellation inside long
parser, generic/comptime, C translation and feature walks,
retained-cache budgets and sustained-load acceptance
remain open. The language server remains a preview.

Background editing now resolves dependencies through the same compiler workspace
model under an offline, read-only policy. Existing immutable dependencies must
verify against the lock; missing or altered bytes produce a diagnostic and an
explicit `araba pkg resolve` instruction. Editing does not acquire or repair
packages. Inline C headers use atomic publication and content-derived names,
so concurrent graphs no longer share a header named after a source ordinal.

Build-on-save is an execution permission separate from analysis: a project cannot
enable it through its own `ara.json`, and VS Code denies it in an untrusted
workspace. Global user settings or an explicit client opt-in authorize the action.
Declared C inputs still use the installed compiler frontend for analysis and
owned derived artifacts; the editor does not execute the resulting C code.

## Documentation that cannot drift

Every systems language has a documentation problem hiding behind its syntax. The compiler knows exactly what a function's signature is, which generic constraints apply, and which provenance effects a declaration carries. The reference manual knows none of it — a human copied it, once, and it has been slowly lying ever since. Ara's answer is to stop copying. `araba doc` renders the reference from **typed HIR**, and a **doc-sync gate** fails when a language-visible change lands without the docs to match it.

The old `araba doc` read the syntax tree and printed declaration names. That is a file listing, not a reference. The new generator runs each file through semantic analysis and renders from the result:

- **Resolved types** — fields, parameters, and return types come from HIR, not from source spelling. A by-value parameter is documented as `a: i32`, not as the ABI borrow pointer the compiler actually passes.
- **Generics and constraints** — uninstantiated generic templates, which HIR drops after monomorphization, are rendered from the committed source spans plus the declaration's binder list (`T: Ordered`).
- **Contracts** — `trait`/`interface` declarations and `impl Trait for Type` relations.
- **Effects and provenance** — `@(may_reallocate)`, `linear`, `@(stable_address)`, `@(discardable)`, `virtual`/`override`/`final`, and variadic/`export(.c)`.

The output is deterministic: same input, same bytes. That is what makes it checkable. Generation alone does not keep docs honest — a new keyword can still land in the lexer with nothing in the reference. So the gate treats the compiler as a **declaration ledger**:

| Check | Fails when |
| --- | --- |
| Capability map | a supported surface has no docs page/section |
| Contract map | a tracked language contract has no language-reference home |
| Declaration ledger | a lexer keyword or declaration attribute is not listed in the [surface inventory](/docs/language-reference/surface), or a listed spelling no longer exists |
| Diagnostics | the generated [diagnostics reference](/docs/language-reference/diagnostics) differs from the compiler's stable `Code` registry |

Add a keyword and the gate reds until you list it. Remove one and the stale table row reds. Rename a diagnostic code and the generated page must be regenerated. The gate has a `--self-test` that proves each failure mode without touching the tree, and it runs as `zig build test-doc-sync` on Linux and macOS.

The gate is mechanical, so it covers what is mechanically detectable: the lexical surface and the generated reference. Semantics — "this operator now short-circuits" — still need a reviewer. `araba doc` runs the single-file frontend, so a file whose imports cannot be resolved there falls back to a declaration-only view; the fallback is deterministic, and the HIR path covers standalone modules in full. Package-aware generation follows the same query-based core the language server already uses.

## The through-line

Diagnostics carry stable identities so tools can depend on them; navigation and rename resolve the same identities; incomplete-buffer completion runs the same frontend rather than guessing from text; configuration and invalidation are layered so the exact affected layer is the one rebuilt. One template engine picks its sink at the call site and is checked by the compiler before it runs, one record type carries a log line, one marker type keeps a secret out of every sink, one executor runs the graph a declaration describes, and the documentation is generated from the compiler's own facts and gated when it is not. Names are for humans, identities are for the compiler — and now for the editor, the formatter, the build, and the reference manual too.

### Further reading

- 📖 [Editor Support & Tooling](/docs/editor-support) · [Editor Setup — Zed & VS Code](/docs/guide/editor-setup) · [Developer Tools](/docs/guide/developer-tools)
- 📐 [Language surface inventory](/docs/language-reference/surface) · [Diagnostics reference](/docs/language-reference/diagnostics) · [Effects](/docs/language-reference/effects)
- 🧰 [Standard Library guide](/docs/guide/standard-library) · [Build configuration](/docs/guide/developer-tools)
- 💻 [Contribute on GitHub](https://github.com/SOG-web/araba)
