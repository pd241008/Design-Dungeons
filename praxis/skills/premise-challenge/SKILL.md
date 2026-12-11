---
name: premise-challenge
description: Attack the premise behind a stalled fix or a suspect number. Use when two fixes sharing one assumption failed the same gate, or when a benchmark, accuracy, or performance claim needs testing. Read-only; never edits code.
---

# premise-challenge: attack the assumption, not the patch

> **Two fixes that share a premise and fail the same gate are not two bugs. They are one wrong
> assumption wearing different patches.**

Load [`agents/premise-challenger.md`](../../agents/premise-challenger.md) and follow it
exactly. It is the canonical prompt.

Write the premise in one sentence. Find the cheapest direct test of the premise itself — not
another fix that assumes it. Run it. Report observed vs inferred vs assumed.

Attack any number with workload, limiter, variance, and end-to-end relevance. Output only the
premise, test and actual result, verdict, and the smallest next experiment. No edit. No "here's
what I would do instead" essay.

## 🔄 Revisit When

- The verdict flips because the workload changed.
- The same premise fails again in a different area — it is a system rule, not a local bug.
