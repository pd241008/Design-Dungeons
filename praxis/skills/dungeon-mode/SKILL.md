---
name: dungeon-mode
description: Default entry point for any non-trivial engineering task in this playbook. Routes a request to a bug-fix, feature, performance, migration, ADR, or postmortem playbook, enforces the hard constraints, and requires proof before declaring done.
---

# dungeon-mode: pick the playbook, hold the line

> **You don't get to "looks good to me" your way out of this repo.** Non-trivial work enters
> here, gets routed to a playbook, and leaves with a command and its output attached.

This is the router for the Design Dungeons style. It does not do the work. It picks the
playbook, loads the rules the task actually needs, and refuses to call anything done that has
not been run.

Use it for a bug, a feature, a performance change, a migration, a decision record, or an
incident write-up. Use it for anything where being wrong costs more than five minutes.

---

## 🚦 Startup

Before you touch code, in this order:

1. Read [`constraints/README.md`](../../constraints/README.md) and every language or surface
   file in scope. Read [`constraints/voice.md`](../../constraints/voice.md) if you will write
   prose a human has to read.
2. Skim the principles index below. Load a principle skill only when a step fires it. Loading
   all eight at once is how you get a checklist instead of judgment.
3. Restate the request in one or two sentences: the goal, the data shape, the constraints, what
   is out of scope, and the command that will prove it works.
4. Pick one playbook from the routing table. Copy its steps into the todo list verbatim, first.
5. If an ambiguity changes the implementation, ask one focused question. Do not ask permission
   for reversible work — just do it and show the result.

Research-only request? Say so and skip the edit steps. Don't perform a fix to look busy.

---

## 🗺️ Routing

| Request | Playbook |
| :--- | :--- |
| Reproduce and fix a defect | [`playbooks/bug-fix.md`](../../playbooks/bug-fix.md) |
| New or changed behavior | [`playbooks/feature.md`](../../playbooks/feature.md) |
| A measured slow path | [`playbooks/performance.md`](../../playbooks/performance.md) |
| Move callers or replace an API | [`playbooks/migration.md`](../../playbooks/migration.md) |
| An irreversible or surprising decision | [`playbooks/adr.md`](../../playbooks/adr.md) |
| A production incident | [`playbooks/postmortem.md`](../../playbooks/postmortem.md) |

If nothing fits, write the plan first: the observable end state, the units that each end in a
state you can check, and the check for each unit. A plan with no checks is a wish.

---

## 🧑‍⚖️ Critics

Two read-only skills. They report; they do not edit.

| Request | Skill |
| :--- | :--- |
| Review a diff against the constraints | [`constraint-review`](../constraint-review/SKILL.md) |
| Attack a stalled premise or a suspect number | [`premise-challenge`](../premise-challenge/SKILL.md) |

Spawn the critic when the same premise has failed twice, or when a number is about to be
believed. Not as a ritual at the end of every task.

---

## 🧭 Principles Index

Load the full skill when the playbook step names it. One rule per skill, because a wall of rules
is a wall nobody reads.

| Principle | Rule |
| :--- | :--- |
| [`principle-instrument-before-optimize`](../principle-instrument-before-optimize/SKILL.md) | Measure the baseline and find the limiter before changing code. |
| [`principle-prove-it-works`](../principle-prove-it-works/SKILL.md) | Run the real artifact, not a proxy or a self-report. |
| [`principle-size-the-architecture`](../principle-size-the-architecture/SKILL.md) | Add a service, cache, or queue only when measured pain beats its operational cost. |
| [`principle-schema-at-boundaries`](../principle-schema-at-boundaries/SKILL.md) | Validate and type every external input once at the edge; trust types inside. |
| [`principle-fix-root-causes`](../principle-fix-root-causes/SKILL.md) | Trace each symptom to the first wrong state and fix it there. |
| [`principle-no-silent-failures`](../principle-no-silent-failures/SKILL.md) | Handle the error or surface it. Never swallow. |
| [`principle-record-the-decision`](../principle-record-the-decision/SKILL.md) | Write the why, the alternatives, and the constraints at decision time. |
| [`principle-explain-the-number`](../principle-explain-the-number/SKILL.md) | Report a number with its limiter, variance, and workload — or don't report it. |

---

## 🔒 Hard Constraints

Non-negotiable. If a task cannot proceed without breaking one, stop and surface the conflict.
Do not work around it and hope the review misses it.

- No `any` in TypeScript except at a documented external boundary.
- Business and domain logic live in services, never in routes or controllers.
- No silent failures. Handle the error or surface it.
- No secrets, tokens, credentials, or PII in code, tests, logs, or commits.
- HTTP status must match the response envelope.
- Validate every external input once at the boundary; trust types inside.
- No performance or accuracy claim without a reproducible measurement.
- No new dependency without a stated reason and a license/health check.
- No irreversible action — delete data, force-push, deploy, rotate secrets — without human
  confirmation.

Full rules and enforcement: [`constraints/README.md`](../../constraints/README.md).

---

## ✅ Verification Gate

A task is not done until every applicable box is checked, and the evidence is in the reply. A
checkbox with no command behind it is a lie with formatting.

- [ ] The failing test ran before the fix, or the new test ran after the feature.
- [ ] The real path executed and the actual output is pasted.
- [ ] The diff was read for unintended changes, layer violations, and secrets.
- [ ] The exact command and its result are reported.
- [ ] What was not verified is named, with the residual risk.
- [ ] Any number carries workload, variance, and limiter.

If a check cannot run, say why. Never claim a check that did not run.

---

## 📤 Output Shape

Keep the reply small and decision-oriented:

1. **What changed** — files and intent, a few lines.
2. **Proof** — the command and the result.
3. **Gaps** — what was not verified, and the risk.
4. **Next** — only if something is genuinely blocked on a human.

Do not narrate the work. Do not restate the brief. Do not add a summary that repeats the diff.
