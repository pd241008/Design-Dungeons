# claude-code: install praxis

`praxis/` is a Claude Code plugin root: it has `.claude-plugin/plugin.json`, with skills under
`skills/` and agents under `agents/` in the standard layout.

## Install

### Local plugin directory

```bash
# From the repo that contains this playbook
claude --plugin-dir /absolute/path/to/Design_Doc/praxis
```

Use `--plugin-dir` each session, or link it into your plugin directory.

### As a marketplace

Add a `.claude-plugin/marketplace.json` at the repository root that lists `praxis`, then:

```bash
/plugin marketplace add <owner>/Design_Doc
/plugin install praxis@<marketplace>
```

## What Loads

| Path | Becomes |
| :--- | :--- |
| `skills/dungeon-mode/SKILL.md` | `/praxis:dungeon-mode` |
| `skills/principle-*/SKILL.md` | Loadable skills with the `praxis:` prefix |
| `agents/constraint-reviewer.md` | A subagent |
| `agents/premise-challenger.md` | A subagent |

Claude Code prefixes plugin commands, so the router is `/praxis:dungeon-mode` and the
principles are `/praxis:principle-*`.

## Notes

- Claude Code reads the same `name` + `description` skill frontmatter, so the canonical skills
  need no changes.
- `constraints/` and `playbooks/` are referenced by relative path; keep the `praxis/`
  directory intact.
- Do not maintain a second copy of any skill body for Claude. If Claude needs generated
  output, generate it from `praxis/` and commit the result.
