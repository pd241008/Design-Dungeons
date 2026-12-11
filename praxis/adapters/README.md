# adapters: one pack, five harnesses

> **Copy a skill body into an adapter and you have two packs that will drift by Friday.** One
> canonical source, five thin mappings. The content never forks; only the manifest and the path
> differ.

| Harness | Manifest | Components | Install |
| :--- | :--- | :--- | :--- |
| Cursor | `praxis/.cursor-plugin/plugin.json` | `skills/`, `agents/` | [cursor/](./cursor/README.md) |
| Claude Code | `praxis/.claude-plugin/plugin.json` | `skills/`, `agents/` | [claude-code/](./claude-code/README.md) |
| opencode | root `opencode.json` + `skills.paths` | `skills/`, `.opencode/agent/` | [opencode/](./opencode/README.md) |
| Gemini CLI | `praxis/gemini-extension.json` + `GEMINI.md` | `skills/`, `agents/`, `commands/` | [gemini/](./gemini/README.md) |
| Codex | root `AGENTS.md` + `.agents/skills/` | `skills/` | [codex/](./codex/README.md) |

## The Canonical Package

`praxis/` is the only source of truth:

- `skills/<name>/SKILL.md` — `name` and `description` frontmatter, portable to all five.
- `agents/<name>.md` — `name` and `description` frontmatter, then the prompt body.
- `constraints/`, `playbooks/` — plain Markdown referenced by relative path.

> [!IMPORTANT]
> **Do not copy skill bodies into an adapter.** If an adapter needs content, reference the
> canonical file or generate the copy. Two sources drift.

## Adding a Harness

Add a folder here with a `README.md` that states:

1. Where the harness expects the manifest.
2. Where it expects skills and agents.
3. Any name prefix or discovery rule.
4. A one-command install or a two-line manual step.

Then add it to the table above.

## 🔄 Revisit When

- A harness changes where it looks for skills or agents.
- An adapter starts carrying content instead of pointing at `praxis/`.
- A sixth tool shows up and the mapping is not obvious.
