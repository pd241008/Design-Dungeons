# git: branches, commits, delivery

> **A commit is a message to the person debugging it at 2 a.m.** Write the why, not a restatement
> of the diff. They will not have your Slack thread.

## 🌿 Branches

Name by intent:

- `feature/<slug>`
- `fix/<slug>`
- `chore/<slug>`
- `docs/<slug>`
- `refactor/<slug>`

One branch, one intent.

## ✍️ Commits

Conventional Commits, imperative subject, why in the body:

```text
fix(orders): reject duplicate idempotency keys

The retry path created a second order because the check ran after the
insert. Move the check into the unique constraint and return the existing
row on conflict.
```

- Subject ≤ 72 characters, no trailing period.
- Body explains **why**, not a restatement of the diff.
- One logical change per commit; each commit ends in a verifiable state.
- Reference the ADR or issue when the change is a decision.

## 🔀 Pull Requests

- State intent, constraints, and verification in the description.
- Keep the diff reviewable. Split a refactor from a feature.
- Include the command used to verify and its result.
- Link the ADR for an irreversible choice; link the postmortem for an incident.
- Do not mix formatting churn with behavior change.

## 🔐 Safety

- **Never commit secrets.** `.env` stays ignored; only `.env.example` is tracked.
- **No force-push to a shared branch.** Rebase only your own unpublished work.
- **No direct push to the protected branch.** Open a PR.
- **Never rewrite published history** to hide a mistake; add a follow-up commit or a revert.
- **Irreversible actions** — deleting data, deploying, rotating secrets — need human
  confirmation.

## 🔁 Merge & Rollback

- Prefer a merge that preserves the reviewed commits, or squash with a message that keeps the
  why.
- A revert is a normal commit with a reason; do not "fix forward" a broken deploy without
  rolling back first.
- Tag releases when deployment depends on a version.

## 🛡️ Enforced by

Branch protection, commit hooks / CI lint, secret scanning, and the constraint reviewer. See
[`05-git-and-versioning/`](../../05-git-and-versioning/05-git-and-versioning.md).

## 🔄 Revisit When

- The same commit message omission causes a bad revert.
- A shared branch starts accepting force-pushes.
