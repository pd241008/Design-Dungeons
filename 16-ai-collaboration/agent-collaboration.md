# 🤖 Working With Agents

> **An agent is a fast junior engineer with perfect recall and no judgment.** Give it the
> constraint, the data shape, and a way to prove the result — then review the proof, not the
> prose.

This is how we run agents without letting them sound done before they are. The executable form
lives in the [`praxis`](../praxis/) pack: a router, principle skills, hard constraints,
playbooks, and review agents.

---

## 🧭 The Three Ingredients

Every non-trivial agent task needs all three. Missing one produces confident garbage.

| Ingredient | Question it answers | Artifact |
| :--- | :--- | :--- |
| **Context** | What exists, what is the goal, what is the data shape? | The task brief + the files it may read |
| **Constraints** | What must never happen? What style is mandatory? | [`praxis/constraints/`](../praxis/constraints/README.md) |
| **Verification** | How do we know it works? | A script, test, or real run the agent must execute |

> [!IMPORTANT]
> **"It compiles" is not verification.** The agent must run the feature, read the actual
> output, or execute the check — and show the result.

---

## 1️⃣ Write the Brief Before the Prompt

A good brief is short and testable:

```text
Goal:      Add an idempotency key to POST /api/orders.
Data:      Order { id, userId, items[], idempotencyKey? }
Constraints:
  - Validation in the controller, logic in the service, DB access in the model.
  - No new dependency. Reuse the existing Redis client.
  - Return the standard envelope; status must match the payload.
Verify:    A repeated POST with the same key returns the first order and creates no row.
           Run the integration test and paste the output.
Out of scope: retries, UI changes, schema migration.
```

The brief doubles as the PR description and the review checklist.

---

## 2️⃣ Constraints Beat Instructions

Agents drift toward plausible code. A rule that lives only in the prompt is a suggestion; a
rule that lives in a type, a linter, or a test is enforced.

**Precedence used by this playbook:**

1. **Enforced** — the compiler, type system, linter, schema, or a failing test. Best.
2. **Checked** — `praxis/constraints/` and the reviewer agent read the diff against it.
3. **Stated** — the task brief. Weakest; drifts across turns.

> [!TIP]
> **When you correct the same mistake twice, encode it.** Add a lint rule, a type, a test, or
> a constraint line — not another paragraph in the prompt.

The hard constraints inherited from the [engineering standards](../00-foundations/engineering-standards.md):

- No `any` in TypeScript except at a documented external boundary.
- No business logic in routes or controllers; it belongs in services.
- No silent failures; handle or surface every error.
- No secrets in code, tests, logs, or commit history.
- HTTP status must match the response envelope.
- No unvalidated external input.
- No unmeasured performance claim.

---

## 3️⃣ Delegate to Protect the Context Window

Route bulk work to subagents and keep summaries in the main thread.

| Delegate | Keep in the main thread |
| :--- | :--- |
| Repo-wide searches and inventories | The decision and the plan |
| Mechanical migrations and sweeps | The verification and the final review |
| Independent reviews of a diff | Cross-cutting design judgment |
| Reading large files or logs | The facts you will act on |

> [!WARNING]
> **Do not paste a 4,000-line file into the main thread to "give context."** Ask a subagent
> for the five lines that matter and cite `file:line`.

---

## 4️⃣ The Verification Gate

No task is done until the agent has done all of these that apply:

- [ ] Ran the failing test **before** the fix (bug) or the new test **after** (feature).
- [ ] Executed the real path and pasted the actual output.
- [ ] Inspected the diff for unintended changes.
- [ ] Confirmed the change is in the correct layer.
- [ ] Reported the exact command used and its result.
- [ ] Named what was **not** verified.

> [!IMPORTANT]
> **A claim with no command behind it is not evidence.** Treat self-reported success as a
> hypothesis until a run confirms it.

---

## 5️⃣ Honesty About Claims

This playbook has produced real postmortems from over-claimed results — fabricated FLOPs,
"phantom robustness," and label misalignment. The rule is simple:

- Separate **observed** from **inferred** from **assumed**.
- Report the number, its variance, and what limits it.
- If the result contradicts the headline, change the headline.
- If you cannot reproduce it, say so.
- A negative result is a result; record it.

See [negative results](../13-ml-and-research/negative-results.md) and
[explain the number](../11-performance/performance-patterns.md#4%EF%B8%8F%E2%83%A3-re-measure-and-explain-the-number).

---

## 6️⃣ What Not to Delegate

- Irreversible actions: deleting data, force-push, deploying, rotating secrets.
- Product and preference decisions with no objective test.
- Security and compliance sign-off.
- The final judgment on an unverified claim.

> [!NOTE]
> **Agents may proceed on reversible work and present the result.** Reserve confirmation for
> irreversible actions.

---

## 7️⃣ Using the praxis Pack

The pack provides one entry mode and small skills the mode routes to:

| Entry | Purpose |
| :--- | :--- |
| [`dungeon-mode`](../praxis/skills/dungeon-mode/SKILL.md) | Default router for any non-trivial task |
| [`principle-*`](../praxis/skills/) | One rule per skill, loaded when the step needs it |
| [`constraint-review`](../praxis/skills/constraint-review/SKILL.md) | Read-only diff review against the hard rules |
| [`premise-challenge`](../praxis/skills/premise-challenge/SKILL.md) | Read-only test of a stalled premise or a suspect number |
| [`constraints/`](../praxis/constraints/README.md) | The hard rules, with how each is enforced |
| [`playbooks/`](../praxis/playbooks/) | Step-by-step flows for bug, feature, perf, migration, ADR, postmortem |
| [`agents/`](../praxis/agents/) | Read-only constraint reviewer and premise challenger |

Install instructions per harness — Cursor, Claude Code, opencode, Gemini CLI, and Codex:
[`praxis/adapters/`](../praxis/adapters/README.md).

---

## 🚫 Anti-Patterns

> [!WARNING]
> **DO NOT:**
>
> - Ask for a feature without a data shape, constraints, and a verification command.
> - Accept "done" without a run, a diff review, or a stated gap.
> - Let an agent invent a dependency, a schema, or a secret.
> - Paste the whole repo to avoid writing a brief.
> - Re-prompt the same mistake instead of encoding the constraint.
> - Let an agent make an irreversible change without confirmation.
> - Trust a benchmark or accuracy claim the agent did not reproduce.

---

## ✅ Agent Task Checklist

- [ ] Brief states goal, data shape, constraints, verification, and out-of-scope.
- [ ] The task maps to a playbook; the todo list is explicit.
- [ ] Hard constraints are loaded or enforced by tooling.
- [ ] Bulk work is delegated; the main thread keeps decisions.
- [ ] Verification ran on the real artifact and the output is shown.
- [ ] Diff reviewed for layer, errors, secrets, and scope creep.
- [ ] Claims separated into observed / inferred / assumed.
- [ ] Irreversible actions were confirmed by a human.

---

## 🔄 Revisit When

- A new harness or model changes the failure modes.
- The same correction recurs across tasks — encode it as a constraint.
- A verification step becomes flaky or too expensive.
- The pack's playbooks drift from the way work actually ships.
