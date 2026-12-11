# cursor: install praxis

`praxis/` is already a Cursor plugin root: it has `.cursor-plugin/plugin.json` with
`"skills": "./skills/"` and `"agents": "./agents/"`.

## Install

1. In Cursor, add `praxis/` as a local plugin (or copy it into `~/.cursor/plugins/praxis/`).
2. Restart Cursor / reload the plugin host.
3. Pick the router from the command menu, or invoke it directly: `praxis:dungeon-mode`.

Cursor prefixes plugin commands, so `dungeon-mode` is available as `praxis:dungeon-mode` and
the reviewer as the `constraint-reviewer` subagent type.

## What Loads

| Path | Becomes |
| :--- | :--- |
| `skills/dungeon-mode/SKILL.md` | The router command |
| `skills/principle-*/SKILL.md` | Loadable principle skills |
| `agents/constraint-reviewer.md` | `subagent_type: "constraint-reviewer"` |
| `agents/premise-challenger.md` | `subagent_type: "premise-challenger"` |

`constraints/` and `playbooks/` are referenced by relative path from the skills and agents, so
keep the whole `praxis/` directory together.

## Notes

- The pack uses only `name` and `description` frontmatter for portability. Cursor-specific
  fields such as `disable-model-invocation` are optional; add them only if you want a
  principle to be invoke-only.
- Do not duplicate skill bodies into the `.cursor-plugin/` directory.
