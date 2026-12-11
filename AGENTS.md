# AGENTS.md

> **This repo is a record of decisions that cost something.** Philosophy, standards, ADRs,
> postmortems, and per-domain patterns — written from production, not from a best-practices
> list. If a doc here sounds generic, it is unfinished.

Agents working in this repo follow the rules below. The executable pack lives in
[`praxis/`](./praxis/); the prose source of truth lives in the numbered sections.

---

## 🚦 Start Here

- **Non-trivial task** → use [`praxis/skills/dungeon-mode/SKILL.md`](./praxis/skills/dungeon-mode/SKILL.md).
  It routes to a playbook and enforces the constraints.
- **Reviewing a diff** → use the `constraint-review` skill
  ([`praxis/skills/constraint-review/SKILL.md`](./praxis/skills/constraint-review/SKILL.md)), or
  the `constraint-reviewer` agent
  ([`praxis/agents/constraint-reviewer.md`](./praxis/agents/constraint-reviewer.md)).
- **A fix keeps failing, or a number is suspect** → use the `premise-challenge` skill
  ([`praxis/skills/premise-challenge/SKILL.md`](./praxis/skills/premise-challenge/SKILL.md)), or
  the `premise-challenger` agent
  ([`praxis/agents/premise-challenger.md`](./praxis/agents/premise-challenger.md)).
- **Editing docs** → read [`praxis/constraints/voice.md`](./praxis/constraints/voice.md) first.
  Then match the format: emoji section headings, a blockquote intro, `---` rules, tables,
  Mermaid for diagrams that run, `> [!IMPORTANT]` / `[!WARNING]` / `[!TIP]` admonitions, and a
  "Revisit When" close.

---

## 🔒 Hard Constraints

Non-negotiable. If a task cannot proceed without breaking one, stop and surface the conflict.
Do not work around it and hope review misses it.

- No `any` in TypeScript except at a documented external boundary.
- Business and domain logic live in services, never in routes or controllers.
- No silent failures. Handle the error or surface it.
- No secrets, tokens, credentials, or PII in code, tests, logs, or commits.
- HTTP status must match the response envelope
  (`{ "success": bool, "data": ..., "error": ... }`).
- Validate every external input once at the boundary; trust types inside.
- No performance or accuracy claim without a reproducible measurement.
- No new dependency without a stated reason and a license/health check.
- No irreversible action (delete data, force-push, deploy, rotate secrets) without human
  confirmation.

Full rules and enforcement: [`praxis/constraints/`](./praxis/constraints/README.md).

---

## 🧠 Working Rules

- **Reproduce before fixing.** A bug fix starts with a failing check, not an edit.
- **Prove it works.** Run the real path and show the output. "It compiles" is not verification.
- **Measure before optimizing.** Baseline, limiter, one lever, re-measure.
- **Fix root causes.** A guard is a fix only for a legitimate state.
- **Record decisions.** Irreversible or surprising choices get an ADR; reversible ones stay in
  the PR.
- **Keep the diff scoped.** Do not mix refactors, formatting churn, or renames into behavior
  changes.
- **Report gaps.** Name what was not verified and the residual risk.

A claim with no command behind it is a hypothesis. Treat it that way.

---

## 🗺️ Reference Map

| Area | Doc |
| :--- | :--- |
| Philosophy | [`00-foundations/philosophy.md`](./00-foundations/philosophy.md) |
| Engineering standards | [`00-foundations/engineering-standards.md`](./00-foundations/engineering-standards.md) |
| ADRs | [`01-documentation/adrs/`](./01-documentation/adrs/README.md) |
| Postmortems | [`02-postmortems/`](./02-postmortems/) |
| Performance | [`11-performance/performance-patterns.md`](./11-performance/performance-patterns.md) |
| Code review | [`14-code-review/code-review-checklist.md`](./14-code-review/code-review-checklist.md) |
| Security | [`15-security/security-standards.md`](./15-security/security-standards.md) |
| Working with agents | [`16-ai-collaboration/agent-collaboration.md`](./16-ai-collaboration/agent-collaboration.md) |
| Agent pack | [`praxis/`](./praxis/README.md) — adapters for Cursor, Claude Code, opencode, Gemini CLI, and Codex |
| Voice | [`praxis/constraints/voice.md`](./praxis/constraints/voice.md) — write like the repo, not a vendor README |

---

## 📝 When Adding to This Repo

- Link relative paths; do not invent links. Verify they resolve.
- One decision per ADR; use
  [`adrs-templates/adr-template.md`](./01-documentation/adrs-templates/adr-template.md).
- A new section is added to the [README navigation](./README.md) and the
  [CHANGELOG](./CHANGELOG.md).
- Keep docs project-agnostic; link to a source repo instead of copying its internals.
- Write like a person who paid for the lesson — see
  [`praxis/constraints/voice.md`](./praxis/constraints/voice.md).

---

## 🔄 Revisit When

- A rule keeps getting violated — tighten the enforcement, not the wording.
- A new section duplicates an existing one — merge it, don't grow the index.
- The pack drifts from the prose source of truth — fix the source first, then the pack.
