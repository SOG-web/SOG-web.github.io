---
title: Regular Expressions (Design)
description: std.text.regexp — PCRE2 via direct .h binding; subset-engine option recorded.
sidebar:
  label: Regular Expressions
  icon: regex
  order: 19
---

<div className="flex gap-2 mb-6">
  <Badge variant="warning">Design</Badge>
  <Badge>Stdlib</Badge>
</div>

**Tracking:** [OLA-610](https://github.com/SOG-web/araba/blob/compiler-rewrite/linear/done/OLA-610.md)) (façade removal),
[OLA-99](https://linear.app/olalekan-raheem/issue/OLA-99) (historical MVP note)

Go analog: `regexp`. Ara ships **full PCRE2 semantics** for day-1 matching by
binding vendored PCRE2 10.45 directly from Ara — not a miniature opcode VM.

---

## Landed (OLA-610)

`std.text.regexp` imports the `pcre2` c_module (`pcre2.h`,
`PCRE2_CODE_UNIT_WIDTH=8`) and calls the width-suffixed exports
(`pcre2_compile_8`, `pcre2_match_8`, …). There is no `araba_regexp` façade.

| API | Meaning |
| --- | ------- |
| `compile` / `Pattern.new` | Compile a pattern; empty → `CompileError.Empty` |
| `isMatch` | Full-string match (start 0, end = length) |
| `find` | Unanchored search; returns start offset / `MatchSpan` |
| `findPrefix` | Match must start at offset 0 (OLA-446) |
| captures / `named` | Capture offsets (`UNSET` for unset); named-group lookup |

Public handles stay opaque (`?*anyopaque`). Prefer `std.str` helpers when a
regexp is overkill.

---

## Decision record

- **Chosen:** direct PCRE2 `.h` binding (keep the engine, delete the shim).
- **Deferred:** pure-Ara subset engine. If/when prioritized, define the
  supported syntax explicitly and reject the rest; prove against PCRE2 with
  the OLA-615 differential harness before deleting `std/vendor/pcre2`.

---

## Related

- [Chapter 13: Standard Library](/docs/guide/standard-library)
- [std.text API](/docs/api/std/text)
- [OLA-87](https://linear.app/olalekan-raheem/issue/OLA-87) string helpers
