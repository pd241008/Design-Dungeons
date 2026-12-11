---
name: principle-prove-it-works
description: Apply after a task, before declaring it done. Verify against the real artifact by running the feature, reading the actual value, or executing the check. Use when finishing a fix, feature, migration, or any change with a claim of success.
---

# Prove It Works

> **"It compiles" is not proof. Neither is a green suite on a path you did not change.** Run the
> real thing and paste what it said.

A proxy is not a result: a file mtime, a cached response, an agent's self-report, or a nearby
test that happened to pass. When a check fails, suspect the observation method before you
suspect the system.

## ✅ Do

- Run the feature and paste the actual output.
- Read the real value from the database, file, or response.
- Inspect the diff for unintended changes.
- Script the check so a reviewer can rerun it without trusting you.
- Name what was not verified and the residual risk.

## 🚫 Refuse

- Declaring done because CI is green on an unrelated change.
- Reporting a check that did not run.
- Replacing a failing observation with a convenient explanation before testing the method.
- Calling a mocked integration "end to end."

The expensive version of this lesson is in the postmortems: a headline the per-case data did not
support. The cheap version is the command you forgot to run.

See [`16-ai-collaboration/agent-collaboration.md`](../../../16-ai-collaboration/agent-collaboration.md)
and [`02-postmortems/`](../../../02-postmortems/).

## 🔄 Revisit When

- A verification step becomes flaky or too expensive to run.
- A new surface has no real-path check — build one before shipping.
