---
title: Editor setup
description: Set up araba-lsp, formatting, and Tree-sitter highlighting in Zed, VS Code, and Cursor, and learn how the editor settings, inlay hints, and build-on-save behave.
sidebar:
  label: Editor setup
---

<ChapterHeader part="Part VI · Tooling" minutes={12} status="tooling.editors" needs="Developer tools" needsHref="/docs/guide/developer-tools" />

An editor can give you errors as you type, completion, go to definition, rename, format on
save, and a view of ownership. Two pieces make that work. **Tree-sitter** gives fast
highlighting, folding, and an outline by reading the shape of the text. **`araba-lsp`**, a
language server, runs the real compiler to give type-aware answers. This chapter sets up
both in Zed and VS Code (Cursor works like VS Code).

<Objectives>
  <li>build `araba-lsp` and install the Zed or VS Code extension</li>
  <li>apply settings that turn on formatting, inlay hints, and ownership colors</li>
  <li>share editor options with a workspace `ara.json`</li>
  <li>read inlay hints for Send, Sync, and move state</li>
  <li>understand what build-on-save is allowed to run</li>
</Objectives>

The editor stack is <Status id="tooling.editors" />, and the server is
<Status id="tooling.lsp" />. The features below work today, but sustained latency and
memory guarantees on large workspaces are not established. For a feature-by-feature
inventory see [Editor support](/docs/editor-support).

## 1. Build the tools

```sh
zig build -Doptimize=ReleaseSafe   # araba, araba-lsp, and araba-dap, optimized
# or
zig build lsp                      # araba-lsp only (Debug)
```

A plain `zig build` makes Debug binaries, which analyze and compile 2-3 times slower. That
is fine when you work on the compiler. Use `-Doptimize=ReleaseSafe` for daily editing.
`araba --build-info` reports the mode as `compiler_optimize`.

## 2. Zed

Install the language extension and the LSP launcher:

```sh
./editors/zed/install-dev.sh
./editors/zed-lsp/install-dev.sh
# Zed > Extensions > Install Dev Extension > pick editors/zed, then editors/zed-lsp
```

Zed's language display name is still **Araba** for compatibility. The public language name
is Ara. Add this to `~/.config/zed/settings.json`:

```json
{
  "languages": {
    "Araba": {
      "language_servers": ["araba-lsp", "..."],
      "format_on_save": "on",
      "formatter": "language_server",
      "code_actions_on_format": { "source.organizeImports": true },
      "inlay_hints": { "enabled": true, "show_background": false },
      "semantic_tokens": "combined",
      "document_symbols": "on",
      "document_folding_ranges": "on",
      "soft_wrap": "editor_width",
      "tab_size": 4
    }
  },
  "lsp": {
    "araba-lsp": {
      "binary": { "path": "araba-lsp" }
    }
  }
}
```

What each field does:

| Setting | Effect |
| --- | --- |
| `format_on_save` with `formatter: language_server` | wires `textDocument/formatting` and range formatting to the same printer as `araba fmt` |
| `code_actions_on_format` | runs the `source.organizeImports` code action on save |
| `semantic_tokens: combined` | shows `owned`, `borrowed`, and `moved` colors. Required if your global `semantic_tokens` is `off` |
| `inlay_hints.enabled` | shows inferred types, parameter names, and transfer/share symbols |
| `document_folding_ranges: on` | uses the server's folding ranges |

Keep `"araba-lsp"` as a bare name on `PATH`. The launcher also falls back to
`<worktree>/zig-out/bin/araba-lsp`, so hard-coding a path is not needed. To check it works,
run `zed: open log` and look for the `araba-lsp` `initialize` response with
`positionEncoding: utf-8`, then `publishDiagnostics` with a `version`.

## 3. VS Code and Cursor

From `editors/vscode/`:

```sh
npm install && npm run compile
# Extensions > Install from Location > editors/vscode
# or press F5 for an Extension Development Host
```

Settings:

```json
{
  "araba.lsp.path": "araba-lsp",
  "araba.lsp.trace.server": "off",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": { "source.organizeImports": "explicit" },
  "editor.inlayHints.enabled": "on",
  "editor.semanticHighlighting.enabled": true
}
```

The extension adds the commands `Araba: Show Ownership Flow`, `Araba: Show Layout`,
`Araba: Show Drop Order`, `Araba: Why Trust?`, and `Araba: Show Dispatch`. Each opens an
`araba://` virtual document (`araba://layout/<id>`, `araba://drop/...`, `araba://hir/...`)
with a hover fallback.

## 4. What the server does for you

**Rename and find references** resolve through compiler identity, not spelling. Same-named
symbols in different modules or scopes are never mixed up, and a rename is refused when the
compiler cannot bind the symbol, instead of guessing.

**Completion** keeps working on an incomplete line such as `var q = p.;` or `Point.|`. The
server recovers the syntax tree and analyzes it with import stubs, so member lists come from
the compiler, not a text scan. The "fill missing `switch` arms" quick fix respects guards and
resolves the value through a binding, a field access, or a call, with one capture per tuple
payload element.

**Document versions** must increase until the file is closed. A malformed incremental edit
leaves the previous buffer intact. Closing and reopening starts a new document lifetime, so
an old analysis cannot land in the reopened file.

**Manifests.** `araba.aon` gets completion, diagnostics, hover, and go to definition in the
same server, with awareness of dependencies (`path`, `git`, `registry`), `inputs`, and
`araba.lock` pins. Every `.aon` file is literal data, so the server reports syntax errors
only, and applies the package schema to `araba.aon` alone. A valid `version.aon` opens clean.
`araba check <file.aon>` and `araba fmt <file.aon>` use the same parser on the command line.

**Pending analysis.** After an edit repairs syntax, stale diagnostics clear before the full
semantic check finishes, so an empty list in that window means analysis is pending. Clients
that negotiate the experimental `arabaAnalysisStatus` capability can show this state.

### Inlay hints

A hint at each binding combines the inferred type with transfer and share information:

| Symbol | Meaning |
| --- | --- |
| `→` / `↛` | Send / not Send |
| `↔` / `↮` | Sync / not Sync |
| `?` | conditional move state |
| `⚠` | a loan conflict |

Hover the hint for the full type and the compiler's reason. Long types are shortened, and
generic instances show as `Name(...)`. Explicit `move`, `drop`, and pointer syntax do not get
repeated ownership labels. Hints attach to the end of a real binding name in the open file,
never to a matching offset in a comment or another identifier. The enable switch covers all
categories today. Independent category settings are planned (OLA-2532), and presentation
and performance hardening is tracked in OLA-2530.

## 5. Layered settings with `ara.json`

Every server option is one configuration model. Sources are applied per key, and later
wins. A key that is absent leaves the current value alone.

1. Global `ara.json`: `$ARABA_CONFIG_DIR/ara.json`, else `$XDG_CONFIG_HOME/araba/ara.json`, else `$HOME/.config/araba/ara.json`.
2. A workspace `ara.json` at a workspace root.
3. `initializationOptions` passed at launch.
4. A `workspace/didChangeConfiguration` push. VS Code forwards its `araba.*` section, and Zed answers the server's `workspace/configuration` pull.

Commit a workspace `ara.json` to share settings with your team:

```json
{
  "$schema": "./tools/language_server/schema.json",
  "araba": {
    "inlayHints": { "enabled": true },
    "semanticTokens": true,
    "ownershipFlow": true,
    "codelens": false,
    "buildOnSave": false,
    "autofix": {
      "enabled": true,
      "organizeImports": true,
      "qualifyAmbiguities": true,
      "resourceReminders": true
    }
  }
}
```

A value with the wrong type is ignored and reported through `window/showMessage`, so a typo
never silently disables a feature. The schema is `tools/language_server/schema.json`. In
Zed the same keys go under `lsp.araba-lsp.settings`.

Autofix checks the whole proposed edit batch with the compiler. It keeps declarations and
comment associations between import groups, leaves C headers in their original order, and
skips repairs it cannot validate. Code actions need a client that supports versioned
document edits, and a buffer, dependency, or settings change cancels an outstanding edit
request.

## 6. Build-on-save and trust

Build-on-save is opt-in and separate from analysis. Background analysis uses the compiler's
resolver in a read-only, offline mode. It reads existing Git checkouts and local registry
content, verifies immutable dependency bytes against `araba.lock`, and reports missing or
altered dependencies instead of fetching or repairing them. Run `araba pkg resolve` to
prepare dependencies. Opening, typing, and navigating never run `build.ara` or update the
lock. Declared C inputs may run the installed Clang frontend to translate headers, but the
resulting C code is never run.

Build-on-save is the part that runs a build:

- Enable it in global user settings or client configuration. A project `ara.json` may turn it off but cannot turn it on.
- The client-only `workspaceTrusted: false` setting denies save execution and cancels active builds. File configuration cannot grant trust. VS Code supplies its workspace trust automatically. Other clients must supply it if they support restricted workspaces, and a client with no trust signal authorizes execution by enabling build-on-save explicitly.
- That permission covers `build.ara` and every command the configured build runs.
- One external build runs at a time. Repeated saves of a queued document coalesce, and edits, configuration changes, or closing the document discard obsolete queued saves. A changed workspace revision cancels the active build and terminates its isolated POSIX process group. A build over 15 minutes is cancelled.
- Diagnostics from a build clear unlisted files only after a successful exit and a complete diagnostic stream. A crash, launch failure, malformed output, or incomplete locations produces a visible failure message and keeps the previous build's contribution. Warning-only output cannot erase earlier errors. Results attach only to the captured revision and never to dirty or reopened buffers.
- Build output is limited to 4 MiB and 4096 non-empty records, and diagnostic source reads share a 16 MiB budget. On POSIX, owned build subprocesses and their normal descendants run in an isolated process group killed with `SIGKILL` on cancellation, timeout, output limit, or server exit (processes that explicitly escape into a new session remain out of scope).

## 7. Load and limits

If analysis is already running or the queue is full, a feature request gets
`ServerCancelled` so the client can retry. It never receives a reduced set of imported
declarations or hints. Queued diagnostic edits coalesce to the latest revision, and a
document that is edited continuously yields to other queued documents. Cancellation reaches
module loading, semantic phases, and expression and statement analysis, and propagates as
control flow, not as a smaller graph. Long parser, generic, comptime, and C-child work still
needs finer cancellation.

Stdio messages are limited to 8 MiB per body, 8 KiB and 32 header fields (each field must
fit the 4 KiB input buffer), and JSON depth 64 and 131072 items. An oversized frame closes
the connection and exits with status 1 after cleanup, and the editor may restart the server.
Bounded malformed JSON recovers as usual.

Dependency diagnostics keep their source identity. An imported Ara failure appears at the
root import, with related information pointing at the real file and range. A C translation
failure keeps the Ara import and, when Clang gives a readable location, links the failing
header. A required C import that fails translation is `A5007` and is never stored as a
successful empty module. C translations are cached in `.araba-cache` across restarts, and
the server checks the live Clang identity, options, and recorded transitive header contents
before reusing one. The root is read from the editor buffer, so an unsaved fix to a broken
file on disk is honored.

These paths are covered by `test-lsp` and `test-lsp-native`. Held-child admission and
supersession are checked by `tools/lsp_build_admission_audit.py` and
`tools/lsp_build_cancellation_audit.py`. Cancellation inside long compiler passes and
sustained workspace latency and memory acceptance remain open.

## 8. Formatting and Tree-sitter

`araba fmt` has no configuration. It uses four-space indentation, and a future `max_width`
option is reserved. The language server uses the same printer. For CI, use
`araba fmt --check` or `araba build fmt`.

The Tree-sitter grammar models the final syntax: ordered root members,
`const Name = struct { ... };` type values, literal-only `@import`, `@This()`, inline
generic binders and `type<A, B>`, exhaustive `switch`, loop captures, labeled value blocks,
type-factory application, `select`, comptime statements, declaration attributes, and
`c { ... }`. The old `match`, `#import`, `type X = ...`, and angle-bracket generic
application are not accepted. The grammar is gated in CI by generation, corpus tests, and
highlight and outline queries. Tree-sitter handles structure. `araba-lsp` stays the
authority for types, diagnostics, and ownership.

<Recap>
- Build with `zig build -Doptimize=ReleaseSafe` for daily editing. Debug builds are 2-3 times slower.
- Zed needs two dev extensions and a `languages.Araba` block. VS Code needs the extension and `araba.lsp.path`.
- Set `semantic_tokens` to `combined` in Zed to see ownership colors.
- A workspace `ara.json` shares settings. A project file can disable build-on-save but never enable it.
- The editor stack is preview. Navigation can still fall back to name matching in places.
</Recap>

<QuickCheck
  question="Your project's `ara.json` sets `buildOnSave: true`. Does the editor build on save?"
  options={[
    "Yes, project settings win",
    "*No. A project ara.json can disable build-on-save but not enable it",
    "Only in VS Code",
  ]}
  explain="Executing a build is a trust decision, so it must come from global user settings or client configuration, and a workspaceTrusted value of false denies it."
  hint="Think about who should be allowed to make your editor run a build."
/>

<NextUp prev="Developer tools" prevHref="/docs/guide/developer-tools" next="Native plugins" nextHref="/docs/guide/native-plugins" />
