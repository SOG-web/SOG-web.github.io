---
title: Memory errors, explained
description: "Every memory and ownership error code in plain words: what the compiler saw, why it matters, and the usual fix, from A3021 use-after-move to A3073 redundant reallocation."
sidebar:
  label: Memory errors, explained
---

<ChapterHeader part="Part II · Memory" minutes={10} status="language.provenance" needs="Memory cookbook" needsHref="/docs/guide/memory/cookbook" />

Memory errors in Ara are compile errors with a code. This page groups them by
what went wrong. Each entry gives the compiler's **title**, what it means in
plain words, and the fix that works most of the time. The quoted *help* is
the exact hint the compiler prints.

Find any other code on the full [diagnostics list](/docs/language-reference/diagnostics).

## Ownership: who owns the value

| Code | Title | In plain words | Usual fix |
| --- | --- | --- | --- |
| **A3021** | Use of moved value | You used a variable after `move`-ing it away. | Use it before the move, or assign a new value first. Help: "reinitialize the binding before using it again". |
| **A3022** | Resource value requires an explicit move | You copied a value that has cleanup (`_ = r;`, `const b = a;`, passing it to a `move` parameter without `move`). | Write `move value`, take a pointer, or let the scope drop it. |
| **A3066** | Ownership transfer needs a `move` parameter | You wrote `move x` at the call, but the parameter only borrows. | Declare the parameter `move`, or drop `move` from the call. |
| **A3060** | Partial move forbidden by custom drop | You moved one field out of a value whose type has its own `drop fn`. | Move the whole value, or destructure all fields. |
| **A3061** | Unsupported partial move | You moved `items[i]` with an index only known at run time. | Use a compile-time index or field, or move the whole aggregate. |

See [Moves, drops, parameters](/docs/guide/memory/moves-and-drops).

## Linear values: must be used

| Code | Title | In plain words | Usual fix |
| --- | --- | --- | --- |
| **A3047** | Unconsumed linear resource | A `linear` value reached the end of its scope without being consumed. | Pass it to a `move` parameter or a consuming method. Help: "consume the linear resource with a consuming method, transfer with 'move', or suppress with `trust { forget(...) }`". |
| **A3048** | Branch-inconsistent consumption of linear resource | One branch of an `if`/`switch` consumes it and another does not. | Consume it on every branch. |

See [Plain, resource, linear](/docs/guide/memory/values).

## Views: pointers into someone else's value

| Code | Title | In plain words | Usual fix |
| --- | --- | --- | --- |
| **A3031** | Move while a checked view is live | You moved the owner while a pointer into it is still used later. | Use the pointer for the last time first. |
| **A3032** | Drop while a checked view is live | You dropped the owner while a pointer into it is still used later. | Same: finish with the view, then drop. |
| **A3033** | Exclusive loan conflicts with a live view | You touched a value while a `*T` (exclusive) view of it is still in use. | Do everything through the view until its last use, or use `*const T`. |
| **A3034** | Mutable access while a checked view is live | You wrote a value while a `*const T` view of it is still in use. | Move the write after the view's last use. |
| **A3035** | Local view escapes its owner scope | You returned or stored a pointer to a local variable. | Return the value, let the caller pass storage in, or use the heap. |
| **A3037** | Reallocation while an element view is live | You called something that may grow a container (like `append`) while holding a pointer into it. | Copy the element out, or keep an index. |
| **A3038** | Public checked return lacks a provenance summary | A function returns a view and the compiler cannot tell which argument it points into. | Take one view parameter, or return an index. |
| **A3039** | Checked view crosses a closure or task boundary | A checked pointer was captured by a closure or sent to a task that may outlive it. | Pass the value itself (or an owned copy) instead of a pointer. |

The compiler's help for these is short and literal, for example A3034:
"end the shared view before mutating the place". See
[Pointers and views](/docs/guide/memory/views).

<CompilerSays
  file="example.ara"
  code={`fn main() u8 {
    var scores: [4]u8 = [7, 42, 3, 19];
    const top = largest(scores[..]);
    scores[1] = 0;
    return top.*;
}`}
  mark={4}
  error="A3034"
  message="cannot access `scores` mutably while `top` still points into it"
  help="end the shared view before mutating the place"
  at="example.ara:4:5"
/>

## Resources and their insides

| Code | Title | In plain words | Usual fix |
| --- | --- | --- | --- |
| **A3029** | Resource view escapes before drop | A pointer into a resource is handed out, but the resource will be dropped automatically first. | Return or move the whole resource. |
| **A3030** | Resource interior view escapes through API | A function returns a pointer into a resource's insides. A warning. | Prefer borrow-scoped helpers, or mark the function [`@(resource_interior_escape)`](/docs/language-reference/attributes/resource-interior-escape) if the API documents the lifetime. |
| **A3071** | Reallocation effect is not declared | A public library function may reallocate the caller's storage but does not say so. | Add [`@(may_reallocate)`](/docs/language-reference/attributes/may-reallocate). |
| **A3072** | Stable-address declaration is not satisfied | A type says `@(stable_address)`, but a method can move its storage. | Remove the attribute, or mark that method `@(may_reallocate)`. |
| **A3073** | Redundant reallocation declaration | `@(may_reallocate)` is on a function that never reallocates. A warning. | Remove the attribute. |

## Unchecked code

| Code | Title | In plain words | Usual fix |
| --- | --- | --- | --- |
| **A3028** | Operation requires trust | You called a `trust fn`, used `forget`, or wrote inline `asm` outside `trust`, or wrapped an ordinary pointer builtin in `trust`. | Add `trust { ... }` around the claim or asm, or remove it from the pointer builtin. |
| **A3036** | Raw cannot substitute for checked | A raw pointer was used where a checked one is required. | Adopt it through a `trust fn`, or keep the raw type. |

See [trust and raw pointers](/docs/guide/memory/trust-and-raw).

## Reading any memory error

1. **Find the two names** in the message: the owner and the view (for
   example `scores` and `top`).
2. **Find the view's last use** below the marked line. That is what keeps it
   live.
3. **Reorder**: move that last use above the marked line, or the marked line
   below it. Most memory errors are fixed this way, with no new code.
4. If you cannot reorder, **copy** the value out, or keep an **index**.

<Recap>
- A3021/A3022/A3066: ownership moved (or didn't) where you didn't expect.
- A3047/A3048: a linear value was not consumed on every path.
- A3031–A3039: a view is still live when the owner is changed, moved, dropped, grown, or leaves scope.
- A3028/A3036: unchecked code needs an explicit `trust` claim.
- Fix by reordering first; copy or use an index second.
</Recap>

<NextUp prev="Memory cookbook" prevHref="/docs/guide/memory/cookbook" next="Strings" nextHref="/docs/guide/strings" />
