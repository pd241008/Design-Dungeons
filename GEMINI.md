# praxis: an engineering playbook

This repository runs under the praxis style. Write less, prove more.

Read [`AGENTS.md`](./AGENTS.md) for the hard constraints and working rules. For a non-trivial
task, start with [`praxis/skills/dungeon-mode/SKILL.md`](./praxis/skills/dungeon-mode/SKILL.md)
and the full router in [`praxis/GEMINI.md`](./praxis/GEMINI.md).

If you write prose a human will read, load
[`praxis/constraints/voice.md`](./praxis/constraints/voice.md) first. A section that could have
been written by anyone is unfinished.

To load the pack as a Gemini CLI extension instead of from this file, run:

```bash
gemini extensions link /absolute/path/to/Design_Doc/praxis
```

See [`praxis/adapters/gemini/`](./praxis/adapters/gemini/README.md).

## 🔄 Revisit When

- The extension layout or discovery path changes.
- This file and `praxis/GEMINI.md` drift apart — keep one of them thin.
