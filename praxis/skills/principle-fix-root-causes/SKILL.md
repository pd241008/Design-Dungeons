---
name: principle-fix-root-causes
description: Apply to any bug or recurring symptom. Trace it to the first place the system went wrong and fix it there. Use when a fix keeps failing, a guard is proposed, or the same bug returns in a new form.
---

# Fix Root Causes

> **A guard is a fix only when the state is legitimate. Otherwise it is a lid.** Trace the
> symptom to the first place the system went wrong and fix it there.

A retry around a broken invariant turns one failed request into three, then pages someone at
3 a.m. Two fixes that share one premise and fail the same gate are not two bugs. They are one
wrong assumption wearing different patches.

## ✅ Do

- Reproduce the defect before changing code.
- Walk backward from the symptom to the first wrong state or assumption.
- Fix that state. Add the regression test that would have caught it.
- When two fixes fail the same check, write the shared premise in one sentence and test it
  directly. See [`premise-challenge`](../premise-challenge/SKILL.md).

## 🚫 Refuse

- A guard for state the system should never have produced.
- A retry around an error that signals a broken invariant.
- Patching the caller when the contract is wrong, or the callee when the caller lies.
- More defensive code as a substitute for a correct data model.
- "It stopped reproducing" as evidence that it is fixed.

The root-cause chains are documented, not inferred. Read one before you argue for a guard:
[`02-postmortems/`](../../../02-postmortems/).

## 🔄 Revisit When

- The same bug returns in a new form — the first fix treated a symptom.
- A guard outlives the state it was written for.
