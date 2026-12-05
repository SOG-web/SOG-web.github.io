---
title: select
description: Wait on several queue, send, or future operations and run the arm of whichever is ready first.
sidebar:
  label: select
---

<RefHeader kind="Keyword · Statement" status="language.control-flow" />

`select` is implemented as a statement. It is part of the concurrency library surface (RFC 0006), so it needs `std.sync.concurrency`. This page is short on purpose: the queue and future types are taught in the [concurrency guide](/docs/guide/concurrency).

## Syntax

```ara
select {
    queue.receive() => |msg| { statements },
    queue.send(move value) => { statements },
    future.await() => |result| { statements },
    clock.sleepUntil(deadline) => { statements },
    else => { statements },
}
```

## Rules

<Rules>
  <Rule n="R1">Each arm is an operation, `=>`, and a body. An arm is ready when its operation could finish without waiting.</Rule>
  <Rule n="R2">Arms are probed in the order written. The first ready arm runs, and only that arm.</Rule>
  <Rule n="R3">A `receive` or `await` arm may capture its result with `|name|`. A `send` or `sleepUntil` arm has no payload.</Rule>
  <Rule n="R4">If no arm is ready, the select waits until one is. An `else` arm makes the select non-blocking: it runs when every other arm has been probed and none is ready.</Rule>
  <Rule n="R5">At most one `else` arm and at most one `sleepUntil` deadline arm are allowed. `else` must be last and takes no capture.</Rule>
  <Rule n="R6">A select needs at least one queue or future arm. A deadline or `else` alone selects between nothing and is rejected.</Rule>
  <Rule n="R7">An unlabeled `break` or `continue` inside an arm is ambiguous, so label the loop it should target (**A3010**).</Rule>
</Rules>

## Diagnostics

| Code | Meaning | Fix |
| --- | --- | --- |
| [`A2001`](/docs/language-reference/diagnostics) | Malformed select: a second `else` or deadline arm, `else` not last, a capture on `else`, or no waiting arm | Fix the arm list |
| [`A3010`](/docs/language-reference/diagnostics) | Unlabeled `break` or `continue` in an arm | Label the loop and use `break :label` |

<Related>
  <RelatedLink kind="Learn" href="/docs/guide/concurrency">Concurrency</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/break">break / continue</RelatedLink>
  <RelatedLink kind="Keyword" href="/docs/language-reference/keywords/switch">switch</RelatedLink>
</Related>
