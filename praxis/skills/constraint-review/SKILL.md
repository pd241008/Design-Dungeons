---
name: constraint-review
description: Review a diff against the praxis hard constraints and report findings with severity and file:line. Use before merge, or when asked to review a change. Read-only; never edits code.
---

# constraint-review: review the diff, not the vibe

> **A review that says "looks good" without citing a line is a rubber stamp.** This critic reads
> the diff against the constraints and reports only what it can point at.

Load [`agents/constraint-reviewer.md`](../../agents/constraint-reviewer.md) and follow it
exactly. It is the canonical prompt.

Load the constraint files in [`constraints/`](../../constraints/README.md) that apply to the
languages and surfaces in the diff. If the change touches prose, load
[`constraints/voice.md`](../../constraints/voice.md) too.

Report only findings with severity (P0–P3) and a real `file:line`, then one summary line. Do not
edit, stage, or commit. Do not restate the diff. Do not praise.

## 🔄 Revisit When

- A finding class repeats and should become a lint rule or a test.
- The diff has a surface the constraint files do not cover yet.
