---
title: "Packages and araba.aon"
description: "Create a package, write its araba.aon manifest, depend on another package by path or version, and lock the versions so every build resolves the same way."
sidebar:
  label: Packages & araba.aon
---

<ChapterHeader part="Build" minutes={8} status="package.manifest" />

A **package** is a directory with an `araba.aon` file at its root. The manifest
says what the package is and what it depends on. The source files under `src/`
say what it does. This page covers the commands and the manifest fields you need
to work with packages day to day.

<Objectives>
  <li>create a package and check it with `araba pkg`</li>
  <li>write the manifest fields you actually need</li>
  <li>depend on another package and import it by name</li>
  <li>lock the versions, then build in CI without changing them</li>
</Objectives>

## Create a package

Run `araba pkg init` with a name and a kind. `--bin` makes an executable, `--lib`
makes a library, and `--workspace` makes a root that holds several packages.

```sh
araba pkg init my-app --bin
```

```text
==> Initializing new Araba package 'my-app' (executable)...
==> Created araba.aon, src/main.ara, and .gitignore.
```

<FileTree tree={`my-app
  araba.aon     # the manifest
  .gitignore
  src
    main.ara    # the entry point`} />

The name must be a registry name: lowercase letters, digits, `_`, `.` and `-`,
at most 64 characters. `init` checks the name before it writes anything. It
refuses to overwrite existing project files unless you pass `--force`.

## Check the package

`araba pkg check` reads the manifest, resolves the dependencies and configures
the build. It does not compile your code, so it is the fastest way to find a
broken manifest.

```sh
araba pkg check
```

```text
==> Checking package manifest araba.aon...
  [OK] Package manifest syntax valid (manifest_version = 1)
  [OK] Resolved 1 package: 0 normal + 0 host build dependencies
  [OK] Effective metadata: edition=2026
  [--] no araba.lock (0 locked packages); run `araba pkg resolve`
  [OK] Source entry point src/main.ara found
  [OK] Publication set: 3 files
  [OK] Build graph configured and finalized (no make steps)
All package checks passed.
```

`araba pkg tree` prints the dependency graph. Use it when you want to see which
version of a package your build will use.

## Write the manifest

This is a complete manifest for a private executable:

<Program
  kind="package"
  files={[{ name: "araba.aon", plain: true, code: `.{
    .manifest_version = 1,
    .package = .{
        .name = "my-app",
        .version = "0.1.0",
        .edition = "2026",
        .private = true,
        .ara_version = ">=0.1.0",
    },
}` }]}
  command="araba check araba.aon"
  output="check ok: 'araba.aon'"
/>

The manifest is **literal data**. It is parsed, never evaluated, so it cannot
run code or read the environment. Every key is checked. A typo fails with an
error that names the field:

```text
error[A5014]: unknown field `.edtion` in `.package`
```

Top-level keys:

| Key | What it holds |
| --- | --- |
| `.manifest_version` | Required. Must be `1`, the only version this compiler reads. |
| `.package` | The package's name, version and metadata. |
| `.dependencies` | Packages your code imports. |
| `.build_dependencies` | Packages that only `build.ara` uses. They are built for the host. |
| `.features` | Named feature sets. |
| `.inputs` | Files that `@embedFile` reads. The build tracks their bytes. |
| `.workspace` | Turns this file into a workspace root. |

Keys inside `.package`:

| Key | What it holds |
| --- | --- |
| `.name` | Required for a package. A registry name. |
| `.version` | A semantic version such as `"0.1.0"`. |
| `.edition` | The language edition. Use `"2026"`. |
| `.ara_version` | The compiler versions the package works with, such as `">=0.1.0"`. |
| `.private` | `true` marks the package as not publishable. |
| `.description`, `.license`, `.repository` | Descriptive metadata. |
| `.build` | The path of the build program, or `false`. |
| `.publish` | `.include` and `.exclude` lists for the files a published package carries. |

If you leave out `src/main.ara`, `src/lib.ara`, `tests/` and `build.ara`, the
package has nothing to build, and `araba build` says so.

## Depend on another package

A dependency is a key under `.dependencies`. Its value says where to find the
package. Here `app` depends on a `codec` package that sits next to it on disk:

```text
workspace
  app
    araba.aon
    src/main.ara
  codec
    araba.aon
    src/lib.ara
```

<Program
  kind="package"
  command="araba build run"
  exit={42}
  output=""
  files={[
    { name: "araba.aon", plain: true, code: `.{
    .manifest_version = 1,
    .package = .{
        .name = "app",
        .version = "0.1.0",
        .edition = "2026",
        .private = true,
    },
    .dependencies = .{
        .codec = .{ .path = "../codec" },
    },
}` },
    { name: "src/main.ara", code: `const codec = @import("codec");

pub fn main() u8 {
    return codec.answer();
}` },
  ]}
  note="codec/src/lib.ara declares pub fn answer() u8 { return 42; }. The program exits with that value."
/>

The import name is the **alias**, not the package's internal name. The
`src/lib.ara` file of a dependency is its default module, so you import the
package by alias and never name the file. Each form of dependency works like this:

| Form | Where the package comes from |
| --- | --- |
| `.codec = "^2.1"` | A version from the registry. |
| `.codec = .{ .path = "../codec" }` | A directory on this machine. |
| `.codec = .{ .git = "https://…", .tag = "v2.1.0" }` | A git repository. Pin it with `.tag`, `.branch` or `.rev`. |

Git sources must use `https://`, `ssh://` or `git@host:path`. A dependency
accepts `.features`, `.optional` and `.target` next to its source. Use
`.target` to include a dependency only for some platforms.

## Lock the versions

Dependencies are resolved into `araba.lock`. The lock records the exact package
versions and a checksum of their contents. Only two commands change it:

```sh
araba pkg resolve   # resolve the manifest and write araba.lock
araba pkg update    # re-resolve after you change a requirement
```

```text
  [OK] araba.lock written: 1 package, 1 edge (…/araba.lock)
resolved 2 packages, 1 edge
```

The lock file starts with a comment that says not to edit it by hand. Commit it
with your code, and let `araba pkg resolve` regenerate it.

Changing a requirement without updating the lock makes a locked build fail. Here
the `codec` package moved from `0.1.0` to `0.2.0`:

```text
error[A5022]: `araba.lock` is out of date with `araba.aon`; run `araba pkg resolve` (or `araba pkg update`)
  + package codec@0.2.0
  - package codec@0.1.0
  ~ edge app@0.1.0.codec
```

Three build flags control how strictly the lock is used:

| Flag | Behavior |
| --- | --- |
| `--locked` | Needs an up-to-date lock. It never rewrites the lock. A missing or stale lock is an error. |
| `--frozen` | `--locked`, and also no network access and no writes to the lock or cache. Use it in CI. |
| `--offline` | Uses only sources already on this machine, and reports what is missing. |

```sh
araba build --locked
araba build --frozen
araba build --offline
```

A build that would need to change the resolution fails instead of editing the
lock. That is what keeps CI and your laptop on the same versions.

The same holds for the bytes themselves: every locked package — path
dependencies included — records a content hash of its source tree. Editing a
path dependency's source after resolving makes `--locked`/`--frozen` fail
with a content-mismatch error (`A5021`); run `araba pkg resolve` to record
the edited tree in the lock.

## Group packages in a workspace

A workspace root holds several packages. Its manifest lists the member
directories. `araba pkg init --workspace` creates one for you:

```sh
araba pkg init demo --workspace
```

<FileTree tree={`demo
  araba.aon          # workspace root
  member
    araba.aon        # a member package
    src
      lib.ara`} />

```ara
// member/src/lib.ara
pub fn answer() u8 {
    return 42;
}
```

The root manifest names the members. A pattern such as `packages/*` selects every
directory under `packages`:

```aon
.{
    .manifest_version = 1,
    .workspace = .{
        .members = ["member"],
    },
}
```

`araba pkg tree` lists the root and each member, and marks the members as
workspace members.

<Recap>
- `araba pkg init` creates a package, and `araba pkg check` validates it without compiling.
- `araba.aon` is literal data. It is the only manifest, and unknown keys fail the check.
- A dependency is a key under `.dependencies`, and you import it by alias: `const codec = @import("codec");`.
- `araba pkg resolve` and `araba pkg update` are the only commands that change `araba.lock`.
- In CI, build with `--locked` or `--frozen`. A build never edits the lock.
</Recap>

<NextUp next="build.ara" nextHref="/docs/build/build-scripts" />
