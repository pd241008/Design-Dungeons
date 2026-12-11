---
name: principle-record-the-decision
description: Apply when a choice is irreversible, surprising, or likely to be re-litigated. Record the context, options, decision, consequences, and revisit trigger. Use when choosing an architecture, dropping a dependency, changing a method, or accepting a tradeoff.
---

# Record the Decision

> **Code tells you what. It never tells you why the other option lost.** Write it while the
> constraints are still real, before memory files a cleaner story.

Six months from now someone will ask why OmniStat does not use Redis, why a migration kept the
old path for a month, or why the evaluator has a guard. If the answer lives only in a Slack
thread, it is gone.

## ✅ Do

- Write an ADR with [the template](../../../01-documentation/adrs-templates/adr-template.md):
  **Context** → **Options** → **Decision** (one-sentence why) → **Consequences** →
  **Revisit When**.
- Record the constraints at the moment of the decision: budget, time, scale, team.
- Keep the body in the repo the decision governs.
- Change the headline when the evidence contradicts it; keep the old one for provenance.

## 🚫 Refuse

- An ADR that narrates code instead of a decision.
- A "decision" with no rejected alternative. If nothing lost, nothing was decided.
- Rewriting history to make an old choice look inevitable.
- Deciding in a PR comment and never recording it.
- An ADR for a reversible choice; leave that in the PR.

Keep reversible choices in the PR. Reserve an ADR for the expensive reversals. See
[`01-documentation/adrs/`](../../../01-documentation/adrs/README.md).

## 🔄 Revisit When

- The trigger in the ADR fires.
- A new constraint makes the old trade wrong.
- The decision is cited in a review and nobody can find the reason.
