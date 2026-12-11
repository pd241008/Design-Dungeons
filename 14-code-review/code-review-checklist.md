# 🔍 Code Review

> **Review the design, not the formatting.** A reviewer's job is to catch wrong decisions
> before they become expensive, and to stay out of the way of correct, well-tested work.

This is the checklist we actually use, and the etiquette that keeps it from turning into
nitpicking. It assumes the [engineering standards](../00-foundations/engineering-standards.md)
and the [layering rules](../04-reference-code/01-layered-architecture.md) are already in force.

---

## 🧭 What Review Is For

| Review should catch | Review should not block on |
| :--- | :--- |
| Wrong layer or boundary | Personal naming preference |
| Missing error / failure path | Formatting already handled by a tool |
| Unvalidated external input | "I would have structured it differently" |
| Silent failure or swallowed exception | Style that a linter accepts |
| Missing test for changed behavior | Requesting a full rewrite in a drive-by comment |
| Unverified performance or correctness claim | Comment count or PR size alone |
| Security, secrets, or data exposure | Hypothetical scale that is not on the roadmap |
| Undocumented irreversible decision | Bikeshedding a reversible choice |

> [!IMPORTANT]
> **If a tool can enforce it, a reviewer should not be the enforcement.** Move the rule to a
> linter, a type, a test, or a CI check and link it. Human attention is for judgment.

---

## 1️⃣ First Pass — Understand the Change

Before reading line by line:

1. Read the PR description. Does it state **why**, not just **what**?
2. Identify the smallest unit of intent. If a PR mixes a refactor with a feature, ask to split.
3. Read the tests first. They tell you what behavior the author believes they changed.
4. Run the change locally when behavior is not obvious from the diff.

> [!TIP]
> **A PR with no stated intent is unreviewable.** Ask for the one-sentence decision before
> spending review time on the mechanics.

---

## 2️⃣ Architecture & Layering

- [ ] Routes contain endpoints only — no business logic.
- [ ] Controllers parse and validate; they do not decide domain behavior.
- [ ] Services own business and domain logic.
- [ ] Models handle database interactions only.
- [ ] Middleware owns cross-cutting concerns (auth, logging, rate limiting).
- [ ] No shared database across services without an API boundary.
- [ ] No premature abstraction: a new service, cache, or queue has a measured reason.
- [ ] Diagrams (if changed) reflect deployed reality, not the future state.

> [!WARNING]
> **Business logic in a controller is a design bug, not a style nit.** It hides the rule from
> tests and makes reuse impossible.

---

## 3️⃣ Correctness & Failure Paths

- [ ] External input is validated at the boundary.
- [ ] Every `catch` either handles the error or surfaces it — no silent failures.
- [ ] Async work has a defined failure, retry, and idempotency story.
- [ ] Partial failure cannot leave inconsistent state.
- [ ] Guard clauses handle the legitimate states; a guard is not a substitute for a root-cause fix.
- [ ] Edge cases named in the PR description have a test.

---

## 4️⃣ Types, Data, and Contracts

- [ ] No `any` in TypeScript except at a documented external boundary.
- [ ] Python boundaries are typed (Pydantic / MyPy).
- [ ] The API response matches the standard envelope:

```json
{ "success": true, "data": {}, "error": null }
```

- [ ] HTTP status matches the payload — never `200 OK` with `"success": false`.
- [ ] Database changes are backwards compatible or ship with a migration plan.
- [ ] No schema change without a rollback path.

---

## 5️⃣ Tests

- [ ] Changed behavior has a test that fails without the change.
- [ ] Tests assert observable behavior, not implementation details.
- [ ] Infrastructure is mocked at the boundary, not deep inside the logic.
- [ ] Async jobs are tested for retry, idempotency, and failure.
- [ ] The test would catch the bug described in the PR, not a nearby unrelated case.

> [!NOTE]
> **A test that passes when the feature is broken is worse than no test.** It buys false
> confidence.

---

## 6️⃣ Observability & Performance

- [ ] New failure modes are observable (structured log, metric, or trace).
- [ ] Logs do not leak secrets, tokens, or PII.
- [ ] A performance claim includes a baseline, workload, and result.
- [ ] New hot paths have a budget or a measurement, not a hope.
- [ ] No unbounded growth (buffers, caches, queries, pagination loops).

See [Performance Patterns](../11-performance/performance-patterns.md) and
[Observability Patterns](../09-observability/observability-patterns.md).

---

## 7️⃣ Security

- [ ] No secrets, tokens, or credentials in the diff.
- [ ] Authorization is checked on the server, not inferred from the UI.
- [ ] Untrusted input is validated and encoded for its sink (SQL, shell, HTML, path).
- [ ] New dependencies are justified and scanned.
- [ ] Auth flows use the established dual-auth pattern where applicable.

See [Security Standards](../15-security/security-standards.md).

---

## 8️⃣ Documentation & Decisions

- [ ] A reversible choice is documented in the PR, not a new ADR.
- [ ] An irreversible or surprising choice has an ADR.
- [ ] Public behavior changes are reflected in the README / changelog.
- [ ] A production incident has a postmortem with action items.

---

## 🧑‍⚖️ Reviewer Etiquette

- **Be specific.** Cite the line and the rule. "This bypasses the service layer" beats "wrong."
- **Separate blocking from optional.** Use `blocking:` / `non-blocking:` or a severity tag.
- **Explain the cost.** State what breaks or what risk the change carries.
- **Ask, do not command, when you are unsure.** "What happens if the queue is empty here?"
- **Do not re-review the whole PR after a small fix.** Review the delta.
- **Approve when it is good enough and safe.** Perfection is not the merge bar, and a review is
  not a rewrite with comments.

### Severity levels

| Level | Meaning | Blocks merge? |
| :--- | :--- | :--- |
| **P0** | Security, data loss, or correctness bug | Yes |
| **P1** | Wrong layer, unhandled failure, missing test | Yes |
| **P2** | Maintainability risk with a clear fix | Usually |
| **P3** | Style or preference a tool could own | No — move it to a tool |

---

## 🚫 Anti-Patterns

> [!WARNING]
> **DO NOT:**
>
> - Rewrite the author's code in review comments instead of requesting a change.
> - Block on formatting, naming, or personal taste.
> - Approve a correctness claim you did not verify because CI is green.
> - Request a big refactor inside an unrelated bug fix.
> - Leave a "LGTM" on code you did not read.
> - Use review as the only place a rule lives.

---

## 🔄 Revisit When

- The same comment appears in three reviews — encode it in a linter, type, or test.
- A review misses a class of bug — add it to this checklist and the
  [constraint pack](../praxis/constraints/README.md).
- The team grows and the review bar drifts — re-agree on the severity table.
