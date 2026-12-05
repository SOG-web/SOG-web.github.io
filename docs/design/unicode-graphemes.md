---
title: "Unicode grapheme clusters and terminal width"
description: "How std.text segments user-perceived characters and measures terminal display width."
---

`std.text.unicode` has two independent stories, both pure Ara data-table
lookups: terminal cell width (UAX #11 East Asian Width) and grapheme-cluster
segmentation (UAX #29 extended grapheme clusters).

## Terminal width is pure Ara

`codepointWidth` / `displayWidth` reproduce `utf8proc_charwidth()` (UAX #11 East
Asian Width plus the combining/zero-width rules) from a generated table in
`std/src/text/unicode_width_data.ara`:

- The table is run-length encoded into `938` constant-width ranges covering the
  full `0..0x10FFFF` scalar space; a binary search returns `0` (zero
  width/control/combining), `1` (narrow), or `2` (wide), and out-of-range
  scalars report `1` like utf8proc's fallback.
- `tools/gen_unicode_width.py` generated it from the Unicode 17.0.0 property
  data that was vendored with utf8proc 2.11.3, and the module records that
  version (`std.text.unicode.unicodeVersion`). Regenerating after a Unicode bump
  means re-vendoring utf8proc, running
  `python3 tools/gen_unicode_width.py --write`, and formatting the result.
- The utf8proc C shim, header, and vendor tree are gone (OLA-606), so
  `std.text` no longer has a C dependency.

Parity is pinned by `tests/vectors/unicode_width.vec` (938 range records over
`1,114,112` scalars) and `tools/run_vector_gate.py`, wired as `test-vectors`.
Before the C shim was deleted, the committed differential oracle proved the port
against `utf8proc_charwidth()` over the full range: `1,114,112` inputs,
`0` mismatches, stream
`sha256 21b2bfecc992ddb944fb6dce74b79d78dbed4e2e86aa91fb81ef190dc9dbbda5`.

## Grapheme clusters are full UAX #29

`graphemeClusters(input)` returns an iterator whose `next()` yields each
successive extended grapheme cluster as a `[]const u8` slice of the input;
`graphemeClusterCount(input)` consumes it. Malformed UTF-8 follows the width
API's convention: `error.Invalid` for a bad sequence, `error.Truncated` for a
sequence cut short by end-of-input. The legacy `nextGrapheme` / `graphemeCount`
subset remains for existing callers.

The runtime implements the Unicode 16.0.0 **default grapheme cluster breaking**
algorithm in full — GB1–GB13 including the 16.0 additions — as a single
`breaksBetween` decision per adjacent pair plus iterator state:

- GB3/GB4/GB5: CR, LF, CR×LF, and Control boundaries.
- GB6–GB8: Hangul jamo composition (L·V·T·LV·LVT).
- GB9/GB9a: `× Extend | ZWJ` and `× SpacingMark`.
- GB9b/GB9c: `Prepend ×`, and the new-in-16.0 Indic conjunct linking — a
  trailing run of `Indic_Conjunct_Break` Extend/Linker that contains at least
  one Linker binds the following Consonant.
- GB11: Extended_Pictographic `Extend* ZWJ ×` Extended_Pictographic (ZWJ
  emoji families), tracked with an emoji state machine (`none / pictographic /
  after-zwj`).
- GB12/GB13: Regional Indicator pairing by parity — the iterator carries a
  trailing RI-run counter that any non-RI scalar resets.
- GB999: break everywhere else.

All decisions come from one generated packed-property table,
`std/src/text/unicode_grapheme_data.ara`: each run stores the GCB class in bits
0–3, Extended_Pictographic in bit 4, and the InCB class in bits 5–6, run-length
encoded into `1,917` ranges over the full scalar space, looked up by binary
search (`lookupGraphemeBreak`). `graphemeUnicodeVersion` records the covered
version (`16.0.0`).

`tools/gen_unicode_grapheme_data.py` regenerates the table offline from the
vendored UCD files `tools/ucd/GraphemeBreakProperty.txt`,
`tools/ucd/emoji-data.txt`, and `tools/ucd/DerivedIndicConjunctBreak.txt`;
`--check` re-derives and diffs it in CI.

Parity is pinned by the `unicode.grapheme` vector domain:
`tests/vectors/unicode_grapheme.vec` embeds **all 1,093 cases** of the official
`GraphemeBreakTest.txt` conformance file (plus empty and malformed-UTF-8
records, 1,103 total), each expected result derived purely from Unicode's own ÷/×
break markers. `tools/gen_unicode_grapheme_vectors.py` refuses to write unless
the compiled Ara producer's segmentation matches every single case — if a case
disagrees, the algorithm or table is fixed, never the case list.

## Not yet

- Unicode Character Database–backed case mapping / normalization (NFC/NFD);
  `caseFold` covers ASCII + Latin-1 only (UAX #44 needs UCD tables).

## Harness

The vector format and runners live in `tools/vector_harness.py` and
`tools/vectors/README.md`; `test-vectors` runs every committed domain against
its pure-Ara producer. See [Standard library internals](/docs/design/stdlib-internals)
for the surrounding `trust` idioms.
