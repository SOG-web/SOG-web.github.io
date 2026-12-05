---
title: Documentation Sync Gate
description: How language-visible changes are kept in sync with docs — the doc-sync gate, the declaration ledger, and the reviewer checklist (OLA-963).
sidebar:
  label: Documentation Sync
  icon: refresh-cw
  order: 44
---

Documentation accuracy is a gated deliverable, not a review convention. The
language-surface gate is `tools/doc_sync/doc_sync.py`, wired as
`zig build test-doc-sync` and run by the `linux`/`macos` CI jobs next to
`test-docs`. The committed module browser has a second deterministic gate:
`tools/doc_gen/site.py --check`, wired as `zig build test-doc-gen`, regenerates
the `std`, `runtime`, and package trees through `araba doc` and compares every
owned page. Both gates fail, rather than warn, when the compiler and the
published documentation drift apart.

## What the gate checks

| Check | Source of truth | Fails when |
| --- | --- | --- |
| Capability map | [`capabilities.json`](https://github.com/SOG-web/araba/blob/compiler-rewrite/capabilities.json)) | a surface has no `tools/doc_sync/doc_map.json` entry, or a mapped page/section is missing |
| RFC map | capability `rfcs` + RFCs 0016–0021 | a tracked RFC has no language-reference page/section |
| Declaration ledger | `compiler/lexer/tokens.zig`, `compiler/parser/declarations.zig` | a live keyword/attribute is not listed in `docs/language-reference/surface.mdx`, or a listed spelling is no longer accepted |
| Diagnostics reference | `compiler/source/diagnostic.zig` `Code.id` | `docs/language-reference/diagnostics.mdx` differs from the generated text |
| Release-gate dashboard | `linear/open/`, `linear/done/`, `linear/research/`, `linear/verify/` | a `| Gate | Status | Tracked by |` row in `docs/design/release-gates.mdx` names an issue that does not exist, disagrees with its `agent_status`/location, claims `met` while a tracked issue is still open, or stays `in progress`/`blocked` after every tracked issue closed; or the page mentions an `OLA-` id with no spec (OLA-1736) |
| Generated module reference | `tools/doc_gen/site.py` + compiler `araba doc` | `docs/api/generated/` differs from a fresh recursive generation of `std/src`, `runtime/src`, and package sources |

`doc_map.json` is the hand-maintained map; everything else is derived from the
compiler, so it cannot be edited into a false pass.

## The declaration ledger

The gate treats the lexer and attribute parser as the declaration ledger: the
set of accepted keywords and `@(name)` attributes **is** the language surface.
`docs/language-reference/surface.mdx` must list exactly that set. Adding a
keyword or attribute therefore requires a same-series docs change, and removing
one requires deleting its table row — the gate reds either way.

## Language-visible change series

A change is **language-visible** when it adds or removes a keyword, attribute,
surface form, semantic rule, or diagnostic class (`A####`). Such a change must,
in the same series:

1. Update the affected `docs/language-reference/` page (or the
   [surface inventory](/docs/language-reference/surface))).
2. Update the affected `docs/guide/` chapter.
3. Add or update the `doc_map.json` entry when a capability or RFC is involved.
4. Regenerate `diagnostics.mdx` (`python3 tools/doc_sync/doc_sync.py --write`)
   when a diagnostic code is added, removed, or renamed.

The reviewer checklist lives in
[`.github/pull_request_template.md`](https://github.com/SOG-web/araba/blob/compiler-rewrite/.github/pull_request_template.md)).

## Regenerating

```sh
python3 tools/doc_sync/doc_sync.py            # check
python3 tools/doc_sync/doc_sync.py --write    # regenerate diagnostics.mdx
python3 tools/doc_sync/doc_sync.py --self-test  # prove fail-on-violation
python3 tools/doc_gen/site.py --write          # regenerate the module browser
python3 tools/doc_gen/site.py --check          # verify the committed module browser
```

`--self-test` proves eight fail-on-violation cases (undocumented keyword, stale
keyword row, missing section, missing docs heading, unmapped capability, stale
generated page, `met` gate row with an open tracking issue, stale `in progress`
gate row / nonexistent tracking issue) without touching the working tree.

## Related

- [Continuous Integration](/docs/design/ci))
- [Capability matrix](https://github.com/SOG-web/araba/blob/compiler-rewrite/CAPABILITIES.md))
- [Language reference](/docs/language-reference/index))
