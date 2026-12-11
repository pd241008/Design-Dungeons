# praxis: an engineering playbook

> **Write less, prove more.** `praxis` is the executable half of this playbook: the router, the
> principles, the hard constraints, and the playbooks, packaged so an agent follows them
> instead of paraphrasing them. It is pstack's shape applied to Design Dungeons — one entry
> point, small skills, and a verification gate that does not care how confident you sound.

The prose source of truth stays in the numbered sections. `praxis` is what an agent loads when
the prose is too far away.

---

## 🏗️ How It Is Built

```text
praxis/
├── plugin.json                 # vendor-neutral manifest
├── .cursor-plugin/             # Cursor adapter
├── .claude-plugin/             # Claude Code adapter
├── gemini-extension.json       # Gemini CLI extension
├── GEMINI.md                   # Gemini CLI context
├── commands/                   # Gemini CLI /dungeon, /review, /challenge
├── skills/
│   ├── dungeon-mode/           # the router
│   ├── constraint-review/      # read-only diff review
│   ├── premise-challenge/      # read-only premise/number test
│   └── principle-*/            # one rule per skill
├── constraints/                # hard rules + how each is enforced + voice
├── playbooks/                  # bug-fix, feature, performance, migration, adr, postmortem
├── agents/                     # read-only constraint reviewer + premise challenger
└── adapters/                   # install notes per harness
```

The order of authority is deliberate:

1. **Constraints** — the non-negotiables, with a tool behind each where possible. If it can be a
   type or a lint rule, it should not be a paragraph.
2. **Principles** — the judgment rules a playbook loads when a step fires.
3. **Playbooks** — the ordered steps for a class of task.
4. **Agents** — read-only critics that check a change or a claim.

A rule that only lives in a prompt is a suggestion with good posture.

---

## 🚀 Use It

Start with [`dungeon-mode`](./skills/dungeon-mode/SKILL.md). It restates the goal, picks a
playbook, copies the steps into the todo list, loads what is in scope, and holds the task to the
verification gate.

| You want to | Read |
| :--- | :--- |
| Fix a defect | [`playbooks/bug-fix.md`](./playbooks/bug-fix.md) |
| Build a feature | [`playbooks/feature.md`](./playbooks/feature.md) |
| Speed up a measured path | [`playbooks/performance.md`](./playbooks/performance.md) |
| Move callers or replace an API | [`playbooks/migration.md`](./playbooks/migration.md) |
| Record a decision | [`playbooks/adr.md`](./playbooks/adr.md) |
| Write up an incident | [`playbooks/postmortem.md`](./playbooks/postmortem.md) |
| Enforce the rules on a diff | [`agents/constraint-reviewer.md`](./agents/constraint-reviewer.md) |
| Attack a stalled premise or a number | [`agents/premise-challenger.md`](./agents/premise-challenger.md) |
| Write prose that sounds like this repo | [`constraints/voice.md`](./constraints/voice.md) |

---

## 📦 Install

The content is harness-agnostic on purpose. Each adapter is a thin manifest or a path mapping,
so there is one source to maintain and four places to point at it:

- **Cursor** — open [`adapters/cursor/`](./adapters/cursor/README.md).
- **Claude Code** — open [`adapters/claude-code/`](./adapters/claude-code/README.md).
- **opencode** — open [`adapters/opencode/`](./adapters/opencode/README.md). This repo also
  ships a working root `opencode.json` that points at `praxis/skills`.
- **Gemini CLI** — open [`adapters/gemini/`](./adapters/gemini/README.md). `praxis/` is a ready
  extension root with `GEMINI.md` and `commands/`.
- **Codex** — open [`adapters/codex/`](./adapters/codex/README.md). The repo root `AGENTS.md`
  plus the symlinks in `.agents/skills/` load the pack automatically.

See [`adapters/README.md`](./adapters/README.md) for the mapping.

---

## 🔧 Make It Yours

This is not a starter kit with the serial numbers filed off. It is the set of rules this repo
actually got burned into. Two edits make it fit your stack:

1. **Name the router.** Rename `dungeon-mode` to `<your-name>-mode` and update the links in this
   README and the adapters. The name should be a reminder, not branding.
2. **Fix the constraints.** Edit [`constraints/`](./constraints/README.md) to match the stack you
   actually run. Every rule you keep needs an enforcement and a failure story. A rule with
   neither is a preference — delete it.

When an agent makes the same mistake twice, do not add another paragraph to a prompt. Move the
rule down the enforcement ladder: prose → reviewer → test → type / lint / schema. See
[`constraints/README.md`](./constraints/README.md#-enforcement-ladder).

And when you write about it, write like a person: [`constraints/voice.md`](./constraints/voice.md).

---

## 📚 Provenance

The rules are not invented here. They were extracted from the places where this repo paid for
them:

- [`00-foundations/philosophy.md`](../00-foundations/philosophy.md)
- [`00-foundations/engineering-standards.md`](../00-foundations/engineering-standards.md)
- [`14-code-review/code-review-checklist.md`](../14-code-review/code-review-checklist.md)
- [`15-security/security-standards.md`](../15-security/security-standards.md)
- [`16-ai-collaboration/agent-collaboration.md`](../16-ai-collaboration/agent-collaboration.md)
- The postmortems under [`02-postmortems/`](../02-postmortems/).

Inspired by [pstack](https://github.com/cursor/plugins/tree/main/pstack).

---

## 🔄 Revisit When

- A rule keeps getting violated — it needs a stricter enforcement, not louder prose.
- A playbook step stops matching how work actually ships.
- The pack grows a section nobody loads — delete it. A pack you don't use is documentation debt.
