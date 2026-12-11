# constraints: rules and their enforcement

> **A rule that lives only in a prompt is a suggestion.** Every constraint here pairs the rule
> with the mechanism that enforces it. When a correction repeats, move the rule down this
> ladder: prose → reviewer → test → type / linter / schema.

The reviewer agent reads these files against a diff. `dungeon-mode` loads the ones for the
language and surface in scope.

---

## 🪜 Enforcement Ladder

| Level | Mechanism | Strength |
| :--- | :--- | :--- |
| 1 | Compiler / type system | Cannot merge a violation |
| 2 | Linter / formatter / schema | Fails CI |
| 3 | Test | Fails CI for the tested path |
| 4 | Constraint reviewer agent | Catches what tools miss in review |
| 5 | Task brief prose | Weakest — drifts |

> [!IMPORTANT]
> **If a constraint can be a type or a lint rule, make it one.** Keep the prose here for the
> reviewer and the human, not as the only line of defense. A rule nobody enforces is a rule
> that gets skipped on the Friday deploy.

---

## 🔒 Hard Constraints

| Rule | Source | Preferred enforcement |
| :--- | :--- | :--- |
| No `any` in TypeScript except a documented external boundary | [Standards](../../00-foundations/engineering-standards.md) | `tsconfig` strict + ESLint `no-explicit-any` |
| Python typed at boundaries | [Standards](../../00-foundations/engineering-standards.md) | Pydantic + MyPy in CI |
| Business logic in services, not routes/controllers | [Layering](../../04-reference-code/01-layered-architecture.md) | Reviewer + tests per layer |
| No silent failures | [Standards](../../00-foundations/engineering-standards.md) | Lint rule / reviewer |
| HTTP status matches payload | [Standards](../../00-foundations/engineering-standards.md) | Integration test + reviewer |
| No unvalidated external input | [Security](../../15-security/security-standards.md) | Schema parse at boundary |
| No secrets in code, tests, logs, or history | [Environments](../../06-environments/environment-standards.md) | Secret scan + `.gitignore` |
| No unmeasured performance claim | [Performance](../../11-performance/performance-patterns.md) | Reviewer + committed harness |
| No new dependency without a reason | [Security](../../15-security/security-standards.md) | Reviewer + license scan |
| Branch naming by intent | [Git](../../05-git-and-versioning/05-git-and-versioning.md) | Branch protection / CI |
| Prose sounds like this repo, not a vendor README | [Voice](./voice.md) | Reviewer |

---

## 📂 Files

| File | Covers |
| :--- | :--- |
| [`typescript.md`](./typescript.md) | Types, `any`, nullability, errors |
| [`python.md`](./python.md) | Pydantic, MyPy, async, exceptions |
| [`api.md`](./api.md) | Envelope, status codes, pagination, idempotency |
| [`layering.md`](./layering.md) | Routes → controllers → services → models |
| [`git.md`](./git.md) | Branches, commits, PR shape |
| [`voice.md`](./voice.md) | First-person, concrete, anti-generic prose |

---

## 🧱 Constraint Template

Adding a rule? Use this shape and add it to the table above:

```markdown
### Rule name

- **Rule:** one sentence, testable.
- **Why:** the failure it prevents. Name the incident, not a hypothetical.
- **Enforced by:** type / lint / test / reviewer.
- **Escape hatch:** the one legitimate exception, and how it is documented.
```

A rule with no enforcement and no failure story is a preference. Keep it out of this folder.

---

## 🔄 Revisit When

- The same correction lands in three reviews — encode it.
- A rule stops matching the stack — rewrite or delete it.
- A new surface (queue, webhook, CLI) has no boundary rule — add one.
