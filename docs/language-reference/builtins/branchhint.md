---
title: "@branchHint"
description: Mark a function or branch path as likely, unlikely, cold, or unpredictable.
sidebar:
  label: "@branchHint"
---

<RefHeader kind="Builtin · Branch" status="language.final-syntax" />

`@branchHint(hint)` tells the compiler how likely a path is, so it can lay
out branches and cold code well (RFC 0024 §5). It is not an expression: it
is only valid as the **first statement** of a function body or a branch
body — an `if`/`else` branch, a switch arm, or a loop body (including a
bare body, `if (c) @branchHint(.cold);`). It never changes what the program
computes.

## Syntax

```ara
@branchHint(.cold);
```

## Rules

<Rules>
  <Rule n="R1">The hint is a literal case: `.none`, `.likely`, `.unlikely`, `.cold`, or `.unpredictable`. A non-literal value is an error (A3042); an unknown case is an error (A3020).</Rule>
  <Rule n="R2">Placement is restricted. The hint must be the first statement of a function body or a branch body; anywhere else — later in a block, in a plain value block, in a `catch` handler, or in expression position — is A3077. Only one side of a branch may carry a hint; hinting both sides is also A3077.</Rule>
  <Rule n="R3">On a function body, `.cold` marks the whole function `cold` in the generated code (cold functions are laid out away from hot code). The other hints are accepted there but have no effect.</Rule>
  <Rule n="R4">In a branch body the hint describes that path relative to the other side: `.likely` weights the hinted edge 2000:1, `.unlikely` and `.cold` weight it 1:2000, and `.unpredictable` attaches `!unpredictable` metadata to the branch instead of weights. `.none` emits nothing. This applies to `if`/`else` condition branches, captured-condition branches, switch case edges (unhinted successors take a baseline weight of 100), per-arm test branches in linear switch lowering, and loop continuation branches (`while` and desugared `for`).</Rule>
  <Rule n="R5">Hints are advisory only. They survive MIR block-remapping passes, and LLVM may still reweight or drop them; observable behavior is identical with or without hints.</Rule>
</Rules>

## Example

<Program
  file="branchhint.ara"
  code={`fn rejectEmpty(qty: u32) u8 {
    if (qty == 0) {
        @branchHint(.cold);
        return 1;
    }
    return 42;
}

pub fn main() u8 {
    var n: u32 = 3;
    var acc: u32 = 0;
    while (n > 0) {
        @branchHint(.likely);
        acc += n;
        n -= 1;
    }
    if (rejectEmpty(0) != 1) return 1;
    if (rejectEmpty(9) != 42) return 3;
    if (acc != 6) return 2;
    return 0;
}`}
  output=""
  exit={0}
/>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A3077`](/docs/language-reference/diagnostics) | Hint is not the first statement of a function/branch body, or both sides of a branch are hinted | Move it to the head of one body (or one side) |
| [`A3042`](/docs/language-reference/diagnostics) | The hint is not a literal case | Write `.likely`, `.cold`, etc. directly |
| [`A3020`](/docs/language-reference/diagnostics) | Unknown hint case | Use `.none`, `.likely`, `.unlikely`, `.cold`, or `.unpredictable` |

<CompilerSays
  file="bad.ara"
  code={`fn main() u8 {
    var x: u8 = 0;
    if (x == 0) {
        x = 1;
        @branchHint(.cold);
        return 42;
    }
    return 1;
}`}
  mark={5}
  error="A3077"
  message="@branchHint must be the first statement of a function body or a branch body (if/else branch, switch arm, loop body)"
  at="bad.ara:5:9"
/>

<Related>
  <RelatedLink kind="Builtin" href="/docs/language-reference/builtins/prefetch">@prefetch</RelatedLink>
  <RelatedLink kind="Learn" href="/docs/guide/basics-control-flow">Control flow</RelatedLink>
</Related>
