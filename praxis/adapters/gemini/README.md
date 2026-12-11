# gemini: install praxis

`praxis/` is a Gemini CLI extension root. It has `gemini-extension.json`, a `GEMINI.md` context
file, `skills/`, `agents/` (subagents are preview), and `commands/`.

## Install

### Link a local checkout (recommended for development)

```bash
gemini extensions link /absolute/path/to/Design_Doc/praxis
```

The extension `name` must match the directory name, which is `praxis`. Restart the session
after installing or editing.

### Install a copy

```bash
gemini extensions install /absolute/path/to/Design_Doc/praxis
```

`install` copies the extension. Run `gemini extensions update praxis` after changing the
source, or use `link` while developing.

## What Loads

| Path | Becomes |
| :--- | :--- |
| `GEMINI.md` | Always-loaded context (router + hard constraints) |
| `skills/*/SKILL.md` | Agent skills (`dungeon-mode`, `principle-*`, `constraint-review`, `premise-challenge`) |
| `agents/*.md` | Subagents (preview) |
| `commands/dungeon.toml` | `/dungeon` |
| `commands/review.toml` | `/review` |
| `commands/challenge.toml` | `/challenge` |

## Use It

```text
/dungeon add idempotency keys to POST /api/orders
/review
/challenge the speedup in the last benchmark
```

If a command name collides with a user or project command, Gemini prefixes it with the
extension name (for example `/praxis.dungeon`).

## Notes

- `GEMINI.md` keeps the hard constraints inline, so they survive even if a skill is not loaded.
- Skills use the standard `name` + `description` frontmatter and need no changes.
- Subagents are a preview feature; if your Gemini CLI build does not load `agents/`, invoke the
  `constraint-review` and `premise-challenge` skills instead.
