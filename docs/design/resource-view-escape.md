---
title: Resource View Escape Analysis
description: Design and implementation of the local resource-view escape check (A3029).
sidebar:
  label: Resource View Escape
  icon: shield-alert
  badge: A3029
  order: 15
---

<Badge variant="success">Implemented</Badge>

Status: Implemented in the bootstrap compiler as diagnostic **`A3029`**.

:::note[Committed Ara 1.0 syntax]
The safety rule is implemented, and the snippets below use the committed final
Ara 1.0 container syntax.
:::

Companion to [RFC 0003](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0003-memory-capabilities.mdx)).

---

## The Problem

```ara
const OwnedBuf = struct {
    const Self = @This();

    ptr: [*]u8,
    len: usize,

    drop fn(self: *Self) void {
        // frees self.ptr
    }
};

fn leak_ptr() [*]u8 {
    var buf = OwnedBuf { .ptr = /* ... */, .len = 4 };
    return buf.ptr; // copies pointer bits; then buf drops and frees!
}
```

---

## Option 1: Escape Rule

If an expression's value is a **pointer or slice derived from a resource local that this function still owns** (initialized, not moved, not forgotten), it must not:

1. Be **returned**.
2. Be **stored** into an escaping aggregate.

:::note[Rule Summary]
A view into a resource you still own cannot leave the current function.
:::

---

## The Steal API Escape Hatch

When a library author intentionally transfers an unmanaged pointer out of an owned struct (e.g. `into_raw`), they suppress automatic drop with `forget`:

```ara
fn into_raw(buf: move OwnedBuf) [*]u8 {
    const p = buf.ptr;
    trust { forget(buf) }; // Steal: Ara will not auto-drop buf
    return p;
}
```

---

## RFC 0012 refinements (OLA-492 / OLA-781 / OLA-778 / OLA-779)

A resource's own pointer field still mints its owner root (the `leak_ptr`
rejection above), but the descriptor/value boundaries are now narrower:

- a pointer/slice **field** read through `p.*`/`self.*` is attributed to the
  dereferenced pointer's formal roots only when the pointee aggregate declares
  `@(stable_address)`, so its accessor summarizes as receiver/parameter-
  dependent and a reconstructed view loans the owner;
- a view taken through a slice or pointer of `@(stable_address)` aggregates
  (`&binding[i]`, `binding[i].accessor()`) loans the binding that holds the
  allocation, so the owner-coupled form is enforced on heap storage as well as
  inline: dropping/moving the heap owner while the view is live is
  `A3032`/`A3031` and a foreign local view stored through heap indirection is
  `A3035` (OLA-779). Ordinary aggregates keep their inherited roots, so
  arena-backed and self-referential structures are unaffected;
- an element **value** copied out of slice/pointer storage (`out[i] = src[i]`)
  does not inherit the container owner's loan;
- `try`, `catch`/`orelse`, and optional/error-union return payloads keep
  provenance, so a checked view carried through them cannot read as owned;
- a function value whose return-provenance summary exceeds the function type it
  is assigned to is rejected (`A3009`) before an indirect call can under-loan;
- an address into a program-lifetime global is dependency-free, not an untracked
  manufacture (`A3038`); a `@(stable_address)` descriptor is named in the
  `A3038` repair list.

When static analysis must reject a *safe* dynamic aliasing pattern, prefer an
explicit [runtime-checked exclusivity container](/docs/language-reference/exclusivity)
([RFC 0021](https://github.com/SOG-web/araba/blob/compiler-rewrite/rfcs/0021-runtime-checked-exclusivity.mdx))) over widening to `trust`/raw.
Those containers keep this escape rule intact: a live guard is still a checked
view rooted at the owner, so move/drop while borrowed remains `A3031`/`A3032`.
