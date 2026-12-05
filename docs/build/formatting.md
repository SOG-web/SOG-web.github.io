---
title: "Formatting with araba fmt"
description: "Format Ara source and araba.aon manifests with one command, check formatting in CI, and know what the formatter changes and what it always keeps."
sidebar:
  label: Formatting
---

<ChapterHeader part="Build" minutes={4} status="tooling.formatter" />

`araba fmt` rewrites a file into one standard layout. It has no options, so two
people who run it get the same result, and the layout never becomes a topic in a
code review. Editors run the same formatter when you save.

<Objectives>
  <li>format a file in place</li>
  <li>check formatting in CI without changing anything</li>
  <li>format a whole package with one command</li>
  <li>know what the formatter keeps exactly as you wrote it</li>
</Objectives>

## Format a file

Give `araba fmt` one or more files. It rewrites each file in place:

```sh
araba fmt src/main.ara
```

Here is a file before and after:

```ara
fn  main()u8{return 0;}
```

```ara
fn main() u8 {
    return 0;
}
```

The formatter sets the spacing, indentation and line breaks. It also puts a blank
line before and after each function.

## Check formatting in CI

`--check` changes nothing. It prints the name of each file that is not formatted,
and exits with status `1` if any file would change:

```sh
araba fmt --check src/main.ara araba.aon
```

Run it in CI, and a pull request that adds unformatted code fails before review.
A file that is already formatted passes silently with status `0`.

## Format a manifest

`araba fmt` also formats `araba.aon`. A manifest is literal data, so the formatter
rewrites its layout and keeps the order of its fields and its comments. It never
evaluates the data.

```sh
araba fmt araba.aon
araba check araba.aon
```

The check that follows reads the same literal data and applies the manifest rules
to it. See [Packages and araba.aon](/docs/build/packages).

## Format a whole package

Inside a package, `araba build fmt` formats every `.ara` file under it, so you do
not have to list them:

```sh
araba build fmt
```

```text
formatted /Users/you/my-app/src/main.ara
1 file formatted
```

The command prints the full path of each file it rewrites.

## What the formatter keeps

The formatter changes layout, never meaning. These rules matter when you read
the output:

| Kept exactly | Example |
| --- | --- |
| Comments, in their place | `// a note about main` stays above `fn main` |
| The one-element tuple comma | `(1,)` is a tuple, so the comma stays |
| Field order in a manifest | The `.name` you wrote first stays first |

A trailing comma in a list with several items is not kept, because it adds
nothing. The formatter leaves the meaning of the list unchanged.

This file is before `araba fmt`:

<Program
  kind="fragment"
  file="main.ara"
  code={`// a note about main
fn main() u8 {
    const pair = (1,);
    const xs = [1, 2, 3,];
    return 0; // done
}`}
/>

After `araba fmt main.ara`, the comment and the one-element tuple comma are
unchanged, and the trailing comma in the list is gone:

```ara
// a note about main
fn main() u8 {
    const pair = (1,);
    const xs = [1, 2, 3];
    return 0; // done
}
```

## Format in your editor

The language server uses the same printer as `araba fmt`, so formatting in your
editor and on the command line give the same layout. See
[Editor Setup](/docs/guide/editor-setup) for how to turn on format-on-save.

<Recap>
- `araba fmt file.ara` rewrites the file in place. There are no formatter options.
- `araba fmt --check` changes nothing, and exits `1` if any file is unformatted. Use it in CI.
- `araba fmt araba.aon` formats a manifest without evaluating it.
- `araba build fmt` formats every `.ara` file in the package.
- Comments, the one-element tuple comma and the field order of a manifest are kept.
</Recap>

<NextUp prev="Testing" prevHref="/docs/build/testing" next="Debugging" nextHref="/docs/build/debugging" />
