# praxis: an engineering playbook

You are working under the Design Dungeons style. Write less, prove more.

This extension ships the router, principles, constraints, and playbooks in `praxis/`. Start with
the `dungeon-mode` skill for anything bigger than a one-line answer. If you write prose a human
will read, load [`constraints/voice.md`](./constraints/voice.md) first.

## 🚦 Start here

- **Non-trivial task** → [`dungeon-mode`](./skills/dungeon-mode/SKILL.md). It routes to a
  playbook and enforces the constraints.
- **Review a diff** → the `constraint-review` skill or the `constraint-reviewer` subagent.
- **A fix keeps failing, or a number is suspect** → the `premise-challenge` skill or the
  `premise-challenger` subagent.

## 🔒 Hard constraints

Non-negotiable. If a task cannot proceed without breaking one, stop and say so.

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

Full rules and enforcement: [`constraints/README.md`](./constraints/README.md).

## 📖 Playbooks

| Task | Playbook |
| :--- | :--- |
| Fix a defect | [`bug-fix`](./playbooks/bug-fix.md) |
| Build a feature | [`feature`](./playbooks/feature.md) |
| Speed up a measured path | [`performance`](./playbooks/performance.md) |
| Move callers or replace an API | [`migration`](./playbooks/migration.md) |
| Record a decision | [`adr`](./playbooks/adr.md) |
| Write up an incident | [`postmortem`](./playbooks/postmortem.md) |

## 🧠 Working rules

- **Reproduce before fixing.** A fix without a failing check is a guess with a green diff.
- **Prove it works.** Run the real path and show the output. "It compiles" is not verification.
- **Measure before optimizing.** Baseline, limiter, one lever, re-measure.
- **Fix root causes.** A guard is a fix only for a legitimate state.
- **Keep the diff scoped.** No refactor or rename mixed into a behavior change.
- **Report gaps.** Name what was not verified and the residual risk.

A claim with no command behind it is a hypothesis. Treat it that way.

## 🔄 Revisit When

- A new harness or model changes the failure modes.
- The same correction recurs — encode it as a constraint, not another paragraph here.
- A playbook stops matching how the work actually ships.
