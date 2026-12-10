---
title: Registry Trust Model
description: The threat model, selection semantics, and trust/operations requirements for Ara registry dependencies — the local content-hash contract plus the remote-registry requirements that must be specified before a public registry launches.
sidebar:
  label: Registry Trust
  icon: shield-check
  order: 46
---

RFC 0008 states the contract: registry requirements use semantic versioning,
Git branch/tag references resolve to and lock an immutable commit, and the
workspace lockfile records exact package versions, source identity, content
hash, enabled features, dependency edges, and native input identity. Normal
builds use the lockfile and fail rather than silently changing it.

This page is the trust specification for that contract. It applies today to
local, unsigned registries and is the requirement set a future remote registry
must satisfy before implementation. OLA-449 implements the local half; the
remote half is deliberately unimplemented until this document is accepted and
an operator is selected.

## Integrity model (implemented)

An `araba.lock` entry for an immutable package records:

- **Source kind and locator** — `registry` plus the canonical package name, or
  `git` plus the repository URL.
- **Immutable pin** — the exact semantic version (registry) or commit id
  (Git).
- **Content digest** — a deterministic `sha256` over the package's bytes (the
  published tree for a registry entry, the checkout for Git).
- **Native digest** — a deterministic `sha256` over declared C sources,
  headers, objects, and build inputs.
- **Enabled features and dependency edges** with their target predicates.

Resolution always verifies before use:

1. The selected version/dir must exist (`--locked`/`--frozen` fail with
   `A5022` `lock_stale` if a pin is missing).
2. If the published package carries a `CONTENT_HASH` file, it must equal the
   recomputed tree digest; a mismatch is `A5021` `lock_integrity`.
3. The recomputed digest must equal the digest recorded in `araba.lock`. A
   mismatch means the bytes for an existing `(package, version)` changed, so the
   build is refused and the cache entry is quarantined with a `CORRUPT` marker.
   A quarantined entry is never selected and its build program never executes.
4. For a Git dependency the checked-out `HEAD` must equal the locked commit.

`araba pkg publish` computes its `CONTENT_HASH` with the *same* deterministic
tree digest the resolver verifies, so publication and verification cannot
disagree. Content-addressed publication also mirrors the digest under
`<registry>/by-hash/<sha256>/PACKAGE`.

A local registry is allowed to be unsigned. It is not allowed to be
unverified: the content hash is mandatory. A registry without a `CONTENT_HASH`
file is still verified against the digest recorded in `araba.lock`, which is
written by the explicit `araba pkg resolve` / `araba pkg update` mutation.

### Untrusted names and versions (implemented, OLA-1730)

A registry package lives at `<registry_root>/<name>/<version>/`, so both
segments are paths built from manifest or lockfile text. Neither is trusted:

- **Name grammar.** A registry package name is one lowercase path segment,
  `[a-z0-9][a-z0-9_.-]{0,63}`. `namespace/name` is deliberately *not* part of
  the grammar: the implemented layout is one directory level, and a `/` would
  reach two. RFC 0008's own `acme.codec` spelling is one dotted segment and is
  accepted; names are lowercase-only so the namespace cannot depend on the host
  filesystem's case sensitivity.
- **Where the grammar is enforced.** Once, in
  `compiler/package/trust.zig`, and applied at every producer: the `araba.aon`
  parser (for `.registry`, for the `.alias = "^1.2"` shorthand, and for the
  bare `.version` form, each with the offending literal's span), the `araba.lock`
  parser (for a registry `locator` and `pin`), the resolver, `araba pkg init`
  for its scaffolded `.package.name`, `araba pkg publish` for the package's own
  `.package.name`, and the `package_paths` fuzz target. A rejected dependency
  name carries the stable code `A5028` `invalid_registry_name`; a malformed lock
  is `A5019` `lock_schema`. Init and publish refusals name `.package.name`.
- **Versions are semver, re-serialized.** A locked pin or published
  `.package.version` must parse as strict `MAJOR.MINOR.PATCH[-pre]`, and only the
  re-serialized canonical text is joined, so `../../x`, `v1.2.0`, `latest`, and
  a build-metadata spelling can never become a path segment. A version written
  as `1.2.0+build.5` is accepted and normalized to `1.2.0`; malformed build
  metadata is rejected rather than discarded. Publish validates both identity
  fields before any registry path join or staging creation, and its version
  refusal names `.package.version`.
- **After the join.** Every registry path is `realpath`-asserted to be inside
  `registry_root`, resolving the deepest existing ancestor so a symlinked
  `<registry>/<name>` cannot redirect a lookup or write even when the version
  directory does not exist yet. Publish also refuses final-component symlinks,
  including broken links, at its staging, pointer, and sidecar destinations.

## Where a dependency may point (implemented, OLA-1729)

A `.path` dependency is the one manifest field that names a filesystem
location, so its reach is bounded by *who wrote it*:

| Requirer | May a `.path` edge point… |
| --- | --- |
| Workspace root, declared `.workspace.members` member | anywhere |
| Compiler-provided `std` / `runtime` (and the platform packages `std` declares by path) | anywhere |
| Any package reached from one of the above by another `.path` edge | anywhere |
| A git- or registry-fetched package, and anything it reaches | **only inside its own checkout** |

The last row is the containment rule. It is checked after `realpath`, so a
symlink planted inside a checkout cannot point the build at bytes outside it,
and a violation is `A5027` `dependency_escape` naming the requirer, the declared
path, the resolved path, and the checkout. This is the Cargo-style model: a
local manifest is the user's own declaration, a fetched manifest is not.

The lock is the second half of the rule. `araba.lock` covers **every** package
that can influence the build; the only exclusions are the root, a declared
workspace member, and the explicit **toolchain marker** carried by the injected
`std`/`runtime` packages. The earlier heuristic — "a path package outside the
workspace root is not locked" — was a guess that happened to be right for the
toolchain and wrong for everything else: a `.path` edge that escaped a checkout
produced a package that was neither locked nor content-verified while
`--locked` still reported success. A path package outside the root is now locked
and content-hashed, and records a **requirer-relative** locator so a committed
lock is machine-independent.

## Git fetching policy (implemented, OLA-1731)

A `.git` URL is untrusted manifest text that becomes a network request, so every
git invocation runs under a fixed policy:

- **Transport allowlist.** `protocol.allow=never` plus
  `protocol.https.allow=always` and `protocol.ssh.allow=always`, repeated as
  `GIT_ALLOW_PROTOCOL`. `file://`, a bare local path, and `git://` are reachable
  only from a requirer in your own tree; a fetched manifest that names one is
  `A5029` `unsafe_git_source`. `ext::`/`fd::` helper transports and any value
  starting with `-` are rejected at every trust level.
- **No prompt, ever.** `GIT_TERMINAL_PROMPT=0`, empty `GIT_ASKPASS` and
  `SSH_ASKPASS`, and `GIT_SSH_COMMAND=ssh -oBatchMode=yes`. A private or mistyped
  HTTPS URL fails in milliseconds with the URL in the diagnostic instead of
  blocking a build on a TTY prompt.
- **No ambient configuration.** `GIT_CONFIG_NOSYSTEM=1` and
  `GIT_CONFIG_GLOBAL`/`GIT_CONFIG_SYSTEM=/dev/null`, so a global
  `url.<base>.insteadOf`, `core.hooksPath`, or `core.fsmonitor` cannot change
  which bytes a lock resolves to; a fixed `PATH` keeps resolution reproducible
  across machines.
- **Bounded.** Every invocation has a wall-clock timeout, reported with the URL.
- **A stale mirror is fetched, not rejected.** If the local mirror predates the
  pinned commit, an online resolve fetches it; an offline one reports `A5023`
  `lock_offline` and never mutates the mirror or satisfies the lock from thin air.
- **Cache key.** SHA-256 of the normalized URL, not a truncated 64-bit hash, so
  two remotes cannot share a mirror directory. The lock's `content_sha256`
  remains the security boundary.

## Publication selection (implemented, OLA-673)

The set of bytes `araba pkg publish` writes is exactly what
`.package.publish.{include,exclude}` in `araba.aon` selects; the manifest itself
is always part of the set. Selection is path-safe and deterministic:

- Patterns are relative globs (`*` within a path segment, `**` across
  separators). Absolute patterns and any `..` segment are rejected at manifest
  parse time with the span of the offending literal (`A5024`).
- Every selected file is resolved through symlinks and must stay inside the
  package root; a symlinked file or directory that escapes is rejected, as is
  any two paths that canonicalize to the same real file.
- VCS, cache, and build-output directories (`.git`, `.araba-cache`,
  `.araba-registry`, `zig-out`, `zig-cache`, `node_modules`, `target`) are never
  walked, so a build product cannot be silently published under a broad include.
- Files are ordered by lexical relative path; the content digest hashes
  normalized `/`-separated relative paths and bytes only, so permissions,
  timestamps, and the host path separator never change a package's identity.
- Publishing an existing `(name, version)` with different bytes is refused; an
  identical re-publish is idempotent.

`araba pkg check` runs the same selection and fails on an escape, so the check
and the publisher can never disagree about a package's contents.

## Selection semantics (implemented, OLA-810)

- **At most one version of a registry package per target graph.** Requirements
  are not satisfied edge-by-edge. When two requirers select different versions,
  the resolver unifies to the highest published version that satisfies *every*
  requirement in the target graph and re-resolves, so one package identity
  (and one set of public types) is visible to all importers.
- **Conflicts are explained, not guessed.** If no published version satisfies
  all requirements, the build fails with a `dependency_version_mismatch`
  explanation that names every requirer and its requirement. There is no
  silent "pick one" or per-edge coexistence.
- **Host/build dependencies are isolated.** `build_dependencies` (host) do not
  participate in target-graph unification, so a build tool may use a different
  version of a package than the target graph. This is the one allowed
  exception to at-most-once.
- **New resolution** (`araba pkg resolve`, `araba pkg update`) selects the
  highest unified version. `pkg resolve` also repairs a lock that records two
  selected versions of one package.
- **An ordinary build or a locked/frozen build treats an existing lock as
  authoritative.** A lock that records two selected versions of one package is
  reported as `lock_stale` (with the versions and requirers) rather than
  silently diverging from it; run `araba pkg resolve` to unify and rewrite.
- **Yank interacts with unification.** A yank removes a version from new
  selection; if the yanked version was the unified choice, `pkg update`
  re-unifies to the next highest version satisfying every requirement. A
  version already pinned in the lock stays resolvable for a locked/frozen
  build, so a yank stops new consumers without breaking locked builds.
- `CORRUPT` (quarantined) versions are never selected.
- Git floating branch/tag references resolve to an immutable commit once and
  are pinned from then on.

## Remote registry operations specification (required before implementation)

A public registry must not be implemented until each item below is specified,
reviewed, and owned by a named operator. None of these are satisfied by the
local bootstrap registry.

### Namespace ownership and transfer

- How a namespace (`acme.http`) is claimed, verified, and disputed.
- Transfer rules between owners, including whether a transfer can change the
  identity of an already-published `(name, version)` (it must not).
- Name-squatting, typosquatting, and impersonation policy.

### Immutable release metadata

- Published `(name, version)` triples are immutable; the registry rejects
  re-publication of an existing version and any attempt to change its bytes.
- A publish of a version that already exists is an error, not an overwrite.
- Deletion is expressed as a yank (below), never as byte replacement or
  removal that would change resolution for locked builds.

### Yank semantics

- Yanking prevents *new* selection but must not break an existing locked graph.
- Yanked versions remain fetchable and content-verifiable for locked builds.
- Un-yank is explicit and audited; a yank reason is recorded.
- Whether a yank can be applied to the only satisfying version, and how the
  solver reports it, is documented before launch.

### Signatures, trust roots, or a transparency log

- Each release is authenticated by a detached signature over the canonical
  release metadata (name, version, content digest, dependency metadata) or
  recorded in an append-only transparency log with a stable root.
- The verification key/trust root is distributed out-of-band and pinned in the
  client; it is never fetched from the same server that serves packages.
- Clients verify release metadata *and* the content digest before use; a valid
  signature over a mismatched digest is a failure.
- Key compromise recovery (a new trust root) is defined and testable.

### Key rotation and revocation

- Rotation: new release keys are published under the existing trust root with
  overlapping validity windows; clients tolerate one rotation.
- Revocation: a revoked key invalidates only releases after the revocation
  point; already-locked releases verified before revocation are not silently
  invalidated without an explicit policy decision.
- Revocation lists are signed by the trust root and bounded in size/time.

### Authentication, authorization, and rate limits

- Authentication is per-account tokens scoped to namespaces; credentials never
  appear in `araba.aon` or `araba.lock`.
- Publish/transfer/yank are authorized separately from read.
- Read and write rate limits, abuse response, and audit retention are defined.
- Credential compromise response (token revocation, re-key) is documented.

### Availability and mirrors

- The content-addressed `by-hash` path is the stable fetch unit, so a mirror
  serves bytes whose digest the client verifies against signed metadata.
- Mirror selection never weakens verification: a mirror that returns bytes
  differing from the signed digest is rejected.

## What `--frozen` bounds (OLA-811)

`--frozen` is a **resolution** contract, not a build-execution sandbox:

- It implies `--locked`: a complete `araba.lock` must exist and match the
  resolved graph, and the lock is never rewritten.
- It forbids network access at the Git and registry layer and never mutates the
  lock or the package cache.
- It does **not** replace the build-execution sandbox. `--frozen` bounds
  resolution and the network at the Git/registry layer; OS-level sandboxing of
  configure/make steps is OLA-450 (Landlock / seatbelt, hermetic env,
  default-deny `--allow-sandbox` grants). A step still needs that sandbox (or
  an explicit `--allow-unsafe-build`) to be contained — `--frozen` alone does
  not sandbox `build.ara`.

### Path-dependency content policy

Every locked package — path dependencies included — records a full
source-tree `content_sha256` in `araba.lock` (schema v2, OLA-2775; this
reverses the OLA-811 manifest-only policy, under which a path package
recorded only the digest of its `araba.aon`):

- Editing a path dependency's **source** changes its tree digest. Locked,
  frozen, and default builds fail with `lock_integrity` (`A5021`) until
  `araba pkg resolve` records the edited tree. Resolve/update are the
  intentional-edit path: in mutating modes a path package's new content is
  recorded rather than rejected, while immutable sources (Git, registry)
  remain strict in every mode — a re-resolve never legitimizes tampered
  fetched bytes.
- Editing a path dependency's **manifest** to a new version is resolution
  drift and still fails with `lock_stale` until `araba pkg resolve` runs.
- Build products never churn the digest: the tree hash excludes VCS,
  cache, and build-output directories (`zig-out`, `.araba-cache`, …) and
  `araba.lock` itself.

Since OLA-1729 this applies to *every* locked path package, including one
outside the workspace root and including a nested package inside a fetched
checkout. The only packages still outside the lock are the root, a declared
workspace member, and the compiler-provided toolchain packages — and each
of those is excluded by an explicit fact about it, not by a guess about
where it lives. The nested package of a git dependency is additionally
covered transitively: the parent checkout's tree digest covers every byte
of it.

Workspace members are excluded from the lock by design (they are the
workspace itself, not dependencies), so iterating on a declared member
still needs no re-resolve; pin members byte-for-byte via a committed Git
revision or check them in with the lock.

## Client behavior under failure

- Integrity failure is **fatal** for the build; it is never downgraded to a
  warning.
- `--locked`/`--frozen` fail rather than re-resolving; `--frozen` additionally
  forbids network access and lock/cache mutation, and `--offline` reports
  exactly which immutable source is missing.
- Lock writes are temp-file + fsync + atomic rename under an advisory guard.
  An interrupted writer leaves the previous complete lock; two contending
  resolvers serialize. `tools/lock_atomic_fault_injection.py` reproduces this
  across processes (concurrent resolvers and SIGKILL mid-write).
- A malformed, truncated, or future-version `araba.lock` is rejected in every
  mode (`A5013` `lock_schema`, `A5014` `lock_version`).

## Build authority and effects

Build programs run under explicitly declared authority (OLA-450). Checked
effects ([RFC 0019](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0019-effects-and-capabilities.mdx)), OLA-955) are the language
mechanism that will make "an effect a build program did not declare is a
configuration error" checkable: `@effects(...)` already expresses a ceiling and
the compiler infers the actual effect row for every function, but binding the
build-program authority set to that row is a tracked follow-up. Today a build
program's ambient capabilities come from the declared-authority model, not from
the effect row.

## Out of scope

- Selecting the public registry operator.
- Remote artifact caching before local integrity is proven.
- Sandboxing build execution (see the build-execution/sandbox workstream).
