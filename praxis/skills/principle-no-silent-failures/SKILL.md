---
name: principle-no-silent-failures
description: Apply whenever code can fail — I/O, network, parsing, auth, async jobs, and background work. Handle the error or surface it; never swallow. Use when reviewing catch blocks, retries, fallbacks, or optional chaining.
---

# No Silent Failures

> **An error that disappears is worse than a crash.** It turns a known failure into corrupt
> state and a delayed incident.

A crash is loud, local, and debuggable. A swallowed write error is quiet, global, and shows up
in a customer report three days later. We know which one we would rather be paged about.

## ✅ Do

- Handle the error where you can act, or surface it where someone can.
- Attach context: operation, identifiers, correlation ID — never secrets or PII.
- Make async jobs fail loudly and retry idempotently.
- Use a fallback only when it is a defined, legitimate degraded state.
- Let a validation or auth error fail closed.

## 🚫 Refuse

- Empty `catch` blocks and `.catch(() => {})`.
- `try/except: pass` and bare `except`.
- Logging an error and continuing as if it succeeded.
- `?? default` on a value whose absence means a bug.
- Retrying a non-idempotent write.
- A fallback that silently returns stale or partial data.

See [`00-foundations/engineering-standards.md`](../../../00-foundations/engineering-standards.md).

## 🔄 Revisit When

- A new async boundary has no failure story.
- The same swallowed error reappears — the fix belongs at the source, not another catch.
