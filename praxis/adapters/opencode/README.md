# opencode: install praxis

opencode registers skills from a directory path and agents from `.opencode/agent/`. This repo
ships a working root config, so the pack loads in place.

## What Is Already Wired

```jsonc
// opencode.json (repo root)
{
  "instructions": ["AGENTS.md"],
  "skills": { "paths": ["praxis/skills"] }
}
```

- `AGENTS.md` — the vendor-neutral router opencode reads every session.
- `praxis/skills/**/SKILL.md` — all skills, loaded by path.
- `.opencode/agent/*.md` — thin subagent wrappers that load the canonical prompts from
  `praxis/agents/`.

> [!IMPORTANT]
> opencode loads config once at startup. After adding this file or editing a skill/agent,
> **quit and restart opencode** for it to take effect.

## Add to Another Project

Merge this into that project's `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": ["AGENTS.md"],
  "skills": { "paths": ["path/to/Design_Doc/praxis/skills"] }
}
```

For agents, copy or symlink the wrappers:

```bash
mkdir -p .opencode/agent
ln -s /absolute/path/to/Design_Doc/.opencode/agent/constraint-reviewer.md .opencode/agent/
ln -s /absolute/path/to/Design_Doc/.opencode/agent/premise-challenger.md .opencode/agent/
```

Adjust the relative path inside the wrappers if the pack is not at `praxis/`.

## Use It

- Ask for `dungeon-mode` when starting a non-trivial task.
- Invoke the `constraint-reviewer` subagent to review a diff.
- Invoke the `premise-challenger` subagent when a fix keeps failing or a number is suspect.

## Notes

- `skills.paths` is scanned recursively for `**/SKILL.md`; the folder name must match the
  skill `name`.
- Skills support only `name` and `description` here, so the canonical frontmatter is already
  portable.
- Do not duplicate skill bodies under `.opencode/`.
