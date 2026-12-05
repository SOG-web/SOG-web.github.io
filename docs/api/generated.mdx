---
title: Generated reference
description: Compiler-generated declaration reference for Ara source roots, and how it complements the curated API pages.
sidebar:
  label: Generated reference
  icon: file-code
  order: 5
---

The API reference has two layers:

1. **Curated reference** — the [`std`](/docs/api/std),
   [`runtime`](/docs/api/runtime), and [`packages`](/docs/api/packages)
   sections explain semantics, ownership, portability, limitations, and runnable
   examples. These pages are reviewed documentation and do not attempt to list
   every internal or public declaration.
2. **Generated reference** — `araba doc` enumerates the declarations in a real
   source root and renders deterministic module pages. It is the exhaustive
   declaration index used to look up a concrete type, member, function, error
   case, attribute, or signature.

This division is intentional. A generated page is useful for discovery and
exact signatures, but it cannot by itself explain when an API should be used,
what it borrows, which target supports it, or why an example is safe. Use the
curated page for that model and the generated page for completeness.

:::tip[Committed snapshot]
The site snapshot is generated from the checked-in `std/src`, `runtime/src`,
and `packages/**/src` trees. Regenerate it with
`python3 tools/doc_gen/site.py --write`; `zig build test-doc-gen` verifies it
byte-for-byte. The generator never invents signatures: a page is explicitly
marked as a SIR fallback when the current single-file analysis cannot resolve
its imports.
:::

## Browse the generated modules

<CardGroup cols={3}>
  <Card title="Standard Library" href="/docs/api/generated/std" icon="library">
    162 logical modules, including memory, collections, text, I/O, networking,
    encoding, crypto, synchronization, and platform facts.
  </Card>
  <Card title="Hosted Runtime" href="/docs/api/generated/runtime" icon="cpu">
    11 runtime modules for process capabilities, async, streams, paths,
    metrics, lifecycle, and panic reporting.
  </Card>
  <Card title="Packages" href="/docs/api/generated/packages" icon="package">
    28 platform, database, and package-root modules generated from the package
    source trees.
  </Card>
</CardGroup>

## Generate a source root

The direct generator accepts a file or a source-root directory:

```console
araba doc --output=build/api/std std/src
araba doc --output=build/api/runtime runtime/src
araba doc --output=build/api/packages/sqlite packages/sqlite/src
```

Use the package's `src/` directory so logical module names include the package
root. For the standard library and hosted runtime, the same source roots are
`std/src` and `runtime/src`. Platform and database packages each use
`packages/<name>/src`.

The recursive walk includes every `.ara` file below the selected root, apart
from generator-irrelevant `vendor/` and `zig-out/` directories. It maps the
source tree to logical module identities and writes a hierarchy rather than a
flat pile of same-named files:

```text
<output>/
├── index.md
├── .araba-doc-manifest
└── <root>/
    ├── index.md
    └── <domain>/
        ├── index.md
        ├── <module>.md
        └── <nested-module>.md
```

For example, `std/src/time/epoch.ara` becomes the logical module
`std.time.epoch`, and `packages/win32/src/socket.ara` becomes
`win32.socket`. Dots in a logical module become directory separators in the
output path. `index.md` is the catalog; `.araba-doc-manifest` lists the output
paths owned by that generation run so the site generator can remove stale
files without guessing.

## What the generator resolves

The authoritative inputs are Ara source and its `///` comments under
`std/src/**`, `runtime/src/**`, and `packages/**/src/**`. When the compiler can
load a file's imports and analyze the module, generated signatures come from
typed HIR: parameter and return types, fields, interfaces, impls, enums, unions,
error cases, globals, provenance attributes, and generic binders are rendered
from semantic declarations. Generic templates that do not survive
post-monomorphization are rendered from their source declarations.

A file that cannot be loaded in the current package-aware analysis context falls
back to a SIR declaration view. The page labels that fallback explicitly. A
fallback still lists declarations but does not claim resolved cross-module types,
so it must not be used as proof that a signature type-checks. Making the full
snapshot package-aware is generator/compiler work; it is not a reason to invent
signatures in a curated page.
