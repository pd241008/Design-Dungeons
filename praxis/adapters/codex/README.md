# codex: install praxis

Codex reads repository guidance from `AGENTS.md` and discovers skills from `.agents/skills`.
This repo is already wired for both.

## What Is Already Wired

| Path | Provides |
| :--- | :--- |
| `AGENTS.md` (repo root) | Durable project guidance, read before any work |
| `.agents/skills/<name>` | Symlinks to each `praxis/skills/<name>` |
| `praxis/skills/*/SKILL.md` | Canonical skill bodies with `name` + `description` |

Codex scans `.agents/skills` from the current directory up to the repository root and follows
symlinked skill folders. The symlinks point at the canonical pack, so there is one source to
edit.

## Add to Another Project

```bash
mkdir -p .agents/skills
for d in /absolute/path/to/Design_Doc/praxis/skills/*/; do
  ln -sfn "$d" ".agents/skills/$(basename "$d")"
done
```

Then copy the repo-root `AGENTS.md` into the target project, or merge its "Start Here" and
"Hard Constraints" sections into that project's `AGENTS.md`.

## Use It

- Ask for `dungeon-mode` when starting a non-trivial task.
- Invoke `constraint-review` to review a diff.
- Invoke `premise-challenge` when a fix keeps failing or a number is suspect.

In Codex, skills are selectable with `/skills` or by typing `$` and the skill name.

## Notes

- Codex has no custom subagent types in the Cursor/Claude sense. The two read-only critics are
  shipped as skills (`constraint-review`, `premise-challenge`) so they work in Codex too.
- Skills use only `name` and `description`, so they need no conversion.
- Codex detects skill changes automatically. Restart it if an update does not appear.
