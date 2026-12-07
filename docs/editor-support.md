---
title: Editor Support & Tooling
description: Inventory of features provided by araba-lsp, tree-sitter-araba, araba-dap, and CLI tools.
sidebar:
  label: Tooling & Editor Support
  icon: wrench
  order: 12
---

Ara ships a bootstrap editor stack: `araba-lsp`, `araba fmt`, tree-sitter highlighting,
and VS Code / Zed extensions. Binaries keep the `araba*` names; the public language
name is **Ara**. This page inventories what is landed. The committed Ara 1.0 container-syntax conversion has landed: formatter, Tree-sitter, LSP, DAP, actions, snapshots, and editor fixtures all target the final syntax, and the parser rejects the superseded surface directly. The product surface remains **preview**: semantic resolution consumes compiler use-site identity for hover/inlay/completion — including incomplete buffers and DefId-based references/rename — while concurrency transfer/share surfaces consume compiler `concurrencyProperties`.

Build everything with `zig build` (`zig-out/bin/araba`, `araba-lsp`, `araba-dap`) or
`zig build lsp` for the language server alone.

---

## Tooling Inventory

| Path                         | Component              | Description                                                          |
| ---------------------------- | ---------------------- | -------------------------------------------------------------------- |
| `tools/language_server/`     | `araba-lsp`            | Language server (Zig) reusing the compiler frontend                  |
| `tools/formatter/`           | Formatter              | Deterministic AST pretty-printer (`araba fmt`)                       |
| `tools/dap/`                 | `araba-dap`            | Debug Adapter Protocol (GDB/MI live inferior + DWARF locals) |
| `editors/tree-sitter-araba/` | Tree-sitter            | Syntax grammar and query files                                       |
| `editors/vscode/`            | VS Code / Cursor       | TextMate grammar + LSP client                                        |
| `editors/zed/`               | Zed language extension | `.ara` registration + Tree-sitter                                    |
| `editors/zed-lsp/`           | Zed LSP extension      | Launches `araba-lsp`                                                 |

---

## Language Server Features (`araba-lsp`) — landed surface, product preview

Capabilities advertised from `tools/language_server/main.zig` `initialize` (all golden via `tests/lsp_protocol/`):

| Feature                                                                                                                                   | Status                                               | Notes                                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Diagnostics + help + `relatedInformation` + `tags`                                                                                        | Landed                                               | Stable codes and grammar-specific parser expectations; missing-token insertion spans and replacement fixes; every recovered parser diagnostic is published in source order by both the fast `.syntax` tier and full `.compiler` pass; secondary spans across files; `Unnecessary` for dead/unused; tag-separated producers with version-gated publish bookkeeping |
| Hover                                                                                                                                     | Landed                                               | Full type + generic subs + dispatch/error-set + `///` docs + ownership label; imported-module members joined by `DefId` -> `name_span`, including final-syntax member bindings (`pub const X = m.Y;`) resolved through the module's lowered imports |
| Completion                                                                                                                                | Landed                                               | HIR/sema identity (receiver type by binding span, members by `Type` index), final-syntax snippets, HIR locals; incomplete buffers lower the recovered AST with import stubs so `p.` / `Point.` resolve through compiler identity; triggers `.` / `:` / `/`; `insertTextFormat`, `resolve` |
| Signature help                                                                                                                            | Landed                                               | Generics/overloads, active param; triggers `(` / `,`                                                                                                                  |
| Goto definition / type / implementation / declaration                                                                                     | Landed                                               | `HIR`-indexed, std + `araba://c/` virtual doc URIs                                                                                                                    |
| Find references                                                                                                                           | Landed                                               | **Identity-based**: cursor -> `DefId`/local/field identity, AST-resolved occurrences across open buffers + workspace; no spelling scan                            |
| Document symbols                                                                                                                          | Landed                                               | `HIR`-indexed with children (field/method)                                                                                                                            |
| Workspace symbols                                                                                                                         | Landed                                               | Persistent trigram + word-initials index over compiler-derived facts; exact/prefix/camel/trigram ranking; watched-file invalidation; cached workspace file list |
| Rename + prepareRename                                                                                                                    | Landed                                               | **Identity-based**; refuses when the compiler cannot bind the symbol rather than renaming by spelling                                                        |
| Linked editing                                                                                                                            | Landed                                               |                                                                                                                                                                       |
| Formatting                                                                                                                                | Landed                                               | `textDocument/formatting` + `rangeFormatting` + `onTypeFormatting` (`}`, `;`)                                                                                         |
| Organize imports                                                                                                                          | Landed for bootstrap syntax                          | Must organize both non-`.h` Ara/package and `.h` C `const m = @import("...")` bindings                                                                                |
| Code actions: wrap `trust`, Steal reminders, drop skeleton, trait stubs, `switch` fill, C-ptr wrapper, allocator param, qualify ambiguous | Landed semantically; final-syntax conversion pending |                                                                                                                                                                       |
| Fill missing `switch` arms                                                                                                                | Landed                                               | Lexer-token guard-aware coverage, cases from compiler declaration tables; the scrutinee's declared type resolves through a binding, `base.field`, or a `callee(...)` call; tuple payloads get one capture per element; snippet-capable clients get `SnippetTextEdit` `$0` placeholders, others a valid plain edit (final syntax) |
| `willSaveWaitUntil` autofix                                                                                                               | Landed (opt-in)                                      | `araba.autofix` config; organize imports, qualify a single-candidate identifier, Steal/resource reminder comments — never a semantic guess                             |
| Ownership semantic tokens                                                                                                                 | Landed                                               | Full path-sensitive (`owned`..`generated` including `virtual`/`capability`/`comptime`/`generated`), `full`+`delta`+`range`                                            |
| Ownership inlay hints                                                                                                                     | Landed                                               | Compact inferred types and parameter names; transfer/share glyphs and exceptional ownership state, with tooltip detail                       |
| CodeLens inspectors                                                                                                                       | Landed                                               | Opt-in `show_codelens_inspectors` (default off): layout / drop order / Why trust? / dispatch (approx) / `ownershipFlow`; each driven by `tools/language_server/tests/features/codelens.zig` |
| `araba/ownershipFlow`                                                                                                                     | Landed                                               | `OwnershipEvent` tables (loan create/expire, move, drop) rendered as arrows (native) + markdown facts                                                                 |
| Call hierarchy                                                                                                                            | Landed                                               | `textDocument/prepareCallHierarchy` + `incomingCalls`/`outgoingCalls` via `Hir`                                                                                       |
| Type hierarchy                                                                                                                            | Landed                                               | `typeHierarchy/*` via `Hir`                                                                                                                                           |
| Folding / selection / document highlights                                                                                                 | Landed                                               | `foldingRange`, `selectionRange`, `documentHighlight`                                                                                                                 |
| Virtual docs (layout/drop/dispatch/HIR/MIR/C)                                                                                             | Landed                                               | `araba://` URIs opened by `workspace/executeCommand`                                                                                                                  |
| Literal-data LSP (`.aon`)                                                                                                                 | Landed                                               | Every `.aon` file is parsed as literal data and gets **syntax** diagnostics only; the manifest schema is applied to `araba.aon` alone. `araba.aon`/`araba.lock`: completion/diagnostics/link/hover for `dependencies`, `inputs` |
| `workspace/configuration`                                                                                                                 | Landed                                               | Layered `ara.json` (global + workspace) < `initializationOptions` < `didChangeConfiguration`; pull-based clients answered in `initialized`; wrong-typed values are visible validation errors |
| Build-on-save                                                                                                                             | Landed (opt-in)                                      | `buildOnSave` config runs `araba build --diagnostic-format=json check` out-of-process in the nearest `araba.aon` package and streams the schema-version-1 diagnostics through the `.build` tag; the compiler is the `araba` next to `araba-lsp` or `$ARABA_BINARY` |

Protocol regression suite: `zig build test-lsp` runs the committed golden
JSON-RPC transcripts (`tests/lsp_protocol/cases/*.snap`) **and** the Zig-native
per-feature suite (`tools/language_server/lsp_native_tests.zig`).
Committed goldens: `initialize_capabilities`,
`sync_diag_hover_format_tokens`, `document_version_and_cancel`,
`diagnostics_debounce`, `cancel_request`, `utf8_positions`, `borrow_wording`,
`completion`, `completion_snippets`, `code_actions_match_fill`,
`switch_payload_fill`, `switch_rich_fill`, `ordered_container_forms`,
`will_save_autofix`, `workspace_symbol_ranking`, `literal_data_aon`.
Six runners assert in-process without a committed transcript because their
interleaving is not stable: `workspace_refs_and_symbols`, `references_identity`,
`cross_module_hover`, `watched_files`, `config_layers`, `exit_joins_jobs`.
The Zig-native suite also builds a real multi-module workspace (cross-module
definition/hover/symbols), drives the debounced
`didOpen`/`didChange` -> `publishDiagnostics` path, cancellation, and non-utf16
negotiation deterministically, and unit-tests the adapted
`util/diff.zig` content-change helpers and the tag-separated
diagnostics collection.
Document synchronization rejects stale or repeated client versions, reversed
ranges, split Unicode scalars and malformed edit batches without changing the
live text or snapshot. Changes in a batch use sequential coordinates; oversized
coordinates clamp to line/document end, and CRLF remains intact. Reopening a
file creates a new server lifetime even when client versions restart. The
`test-lsp` native suite covers these boundaries; `python3
tools/lsp_sync_regression.py <ReleaseSafe-binary> <ReleaseFast-binary>` exercises
rejection and recovery over stdio in UTF-8, UTF-16 and UTF-32.

Binding type and concurrency inlays join root AST name spans to exact compiler
function/local identities. Dependency offsets and same-spelled locals cannot
place those hints in the open file. Their opaque `data` records the hint
category and snapshot-local function/local identity plus root binding span;
these identifiers are valid only for the snapshot that produced the hint.
A payload capture stored in both parser fields is visited once, so its type
hint does not appear twice.

Inferred type and transfer/share facts share one binding hint. Send uses `→`
(allowed) or `↛` (disallowed); Sync uses `↔` or `↮`. Origins and full compiler
type details appear in the tooltip. Generic instance labels use `Name(…)`, and
inline type labels are bounded to 32 Unicode code points. Explicit move/drop
and pointer ownership syntax receive no repeated ownership label. Conditional
move state uses `?`, and loan conflicts use `⚠`, with details in the tooltip.
The existing `inlayHints.enabled` switch controls all hint categories; separate
category controls remain open under OLA-2532.

Save autofix validates the combined edits against the compiler before returning
them. Import sorting operates on independent private declaration groups;
comments, other members, public declarations and C headers form boundaries.
Code actions carry the client document version and require negotiated
`workspaceEdit.documentChanges` support. Document lifetimes, dependency
generations and configuration generations reject superseded edit results.
After a semantic error, successfully resolved import identities and warnings
already emitted by the compiler remain available; failed typed HIR does not.

DAP: `zig build test-dap` (path validation + GDB local read,
evaluate / disassemble / readMemory; see `tests/dap_protocol/`).

`.aon` files are literal data (Ara Object Notation), never Ara source. The
server routes every `.aon` document through the compiler's literal-data parser
— one root struct literal of strings, integers, booleans, enum literals,
arrays, and nested struct literals. `araba.aon` is additionally validated
against the package-manifest schema; every other `.aon` file (`version.aon`,
generated schemas) gets syntax diagnostics only, so a valid `version.aon`
reports no errors while malformed literal data still does. The same split
drives `araba check <file.aon>` and `araba fmt <file.aon>`.

### Editor configuration (`ara.json`)

One configuration model covers every server option. Layers are applied per key,
later layers winning; an absent key leaves the current value unchanged, so a
partial settings push never silently disables a feature.

1. Global `ara.json`: `$ARABA_CONFIG_DIR/ara.json`, else
   `$XDG_CONFIG_HOME/araba/ara.json`, else `$HOME/.config/araba/ara.json`.
2. Workspace `ara.json` at each workspace root.
3. `initializationOptions` (VS Code / Zed launch options).
4. `workspace/didChangeConfiguration` push (VS Code forwards its `araba.*`
   section; Zed is pull-based and the server asks through
   `workspace/configuration` in `initialized`).

A key with the wrong type is ignored and reported to the client with
`window/showMessage` — never coerced. The committed schema is
[`tools/language_server/schema.json`](../tools/language_server/schema.json);
set `"$schema"` in an `ara.json` for completion and validation. Supported keys:
`inlayHints`, `semanticTokens`, `ownershipFlow`, `codelens`, `buildOnSave`, and
`autofix` (`enabled` / `organizeImports` / `qualifyAmbiguities` /
`resourceReminders`).


Dependency diagnostics keep their source identity through cold and cached
analysis. An imported Ara failure appears at the root import with related
information pointing to the actual dependency URI and range. C translation
failures retain the Ara import and, when Clang supplies a readable source
location, link to the failing header. Each range uses that source's text and the
negotiated position encoding; a foreign offset is never applied to the open
buffer. An unreadable source or unavailable compiler location stays unlocated,
and an infrastructure failure reports failed analysis rather than an empty
successful result. The root is loaded from the current editor buffer, including
unsaved corrections to a broken disk file. Function-local import failures retain
the original frontend code and location when their branch is taken; an untaken
`comptime if` branch remains non-fatal. Infrastructure failures show one standard
error notification per document revision, including for clients that do not
support the experimental analysis-status notification.

Build-on-save clears unlisted diagnostics only after a successful compiler exit
and a complete diagnostic stream. Semantic failures update files with reported
errors without clearing unproved files. Crashes, launch failures, malformed or
unsupported output, incomplete source locations, and errors confined to
unopened files produce a visible failure message. An incomplete stream retains
the entire previous build contribution, including unreported errors in a file
with a valid prefix diagnostic. Warning-only fragments cannot erase earlier
build errors. Disk results
retain the captured document/workspace revision and never attach to dirty or
reopened buffers. Build output is limited to 4 MiB and 4096 nonempty records;
diagnostic source reads share a 16 MiB budget. A build exceeding 15 minutes is cancelled
and its POSIX process group is terminated (`SIGKILL`) before reaping (processes that
explicitly leave the process group into a new session remain outside POSIX process-group
containment). Related locations use their reported file and the negotiated character encoding.

`buildOnSave` is off by default. Only global user settings or explicit client
configuration can enable it; project `ara.json` may disable it but cannot grant
execution. Client `workspaceTrusted: false` disables execution and cancels active
builds; file configuration cannot grant trust. VS Code supplies its trust state,
while other clients must supply it for restricted workspaces. Ordinary source
analysis uses offline, read-only dependency resolution and never executes
`build.ara`. Missing or altered immutable dependencies require an explicit
`araba pkg resolve` command.

When enabled in a trusted client, saving an `.ara` file inside a
package (a directory with an `araba.aon`) runs
`araba build --diagnostic-format=json check` out-of-process and republishes its
diagnostics through the `.build` tag, alongside the in-process `.compiler` and
`.syntax` producers. The build binary is the `araba` installed next to
`araba-lsp`, or the path in `$ARABA_BINARY`.

---

## CLI Developer Tools

| Command                                                           | Purpose                                                        |
| ----------------------------------------------------------------- | -------------------------------------------------------------- |
| `araba fmt [--check] <file.ara\|file.aon>...`                     | Deterministic source formatter (`.aon` uses the literal-data formatter) |
| `araba doc [--output=dir] [--format=portable\|blume] <file.ara\|dir>` | API documentation generator (recursive logical-module Markdown) |
| `araba test [--format=human\|json] [file.ara\|dir]...`             | Test runner (`test "name" { }` blocks); no path discovers package tests |
| `araba bench <file.ara>`                                          | Microbenchmark runner                                          |
| `araba pkg <init\|check\|tree>`                                   | Package scaffold, validator, dependency graph                  |
| `araba lint <file.ara>`                                           | Static analysis for unused mutables and safety                 |
| `araba dap`                                                       | Launch `araba-dap` (DAP server: GDB/MI inferior, DWARF locals) |

This table is a subset for editor-facing workflows.
[Chapter 17: CLI Reference](/docs/guide/cli-reference) is the canonical,
complete command and global-flag reference, and
[Chapter 14: Developer Tools](/docs/guide/developer-tools) covers install
walkthroughs and the package/build workflow.


Diagnostic publication is scoped to an exact document lifetime, source and
configuration revision. A repaired parse clears obsolete diagnostics immediately
while semantic analysis is pending; the empty list at that point does not certify
a successful semantic check. Compiler and build results from a superseded revision
are discarded, including results from before a close and reopen. Diagnostic
`version` is sent only when the client declares
`textDocument.publishDiagnostics.versionSupport`.

Clients can opt into `capabilities.experimental.arabaAnalysisStatus: true` during
initialization. The server advertises the same experimental capability and sends
`araba/analysisStatus` notifications with `uri`, optional negotiated `version`, and
`state`: `pending`, `complete`, `failed` (analysis infrastructure failure), or
`closed`. This describes the in-process compiler analysis; build-on-save is a
separate producer. Clients without this capability receive standard diagnostics.
