# adr: record the decision under constraint

> **Document the decision at the moment you make it, while the constraints are still real.**
> Six months later you will write a cleaner story and call it history.

## 🪜 Steps

1. **Pick the home.** The ADR lives in the repo the decision governs. This catalog routes to it.
2. **Write Context.** Constraints, facts, and forces — no bias, no solution. Scale, budget, time,
   team, existing system.
3. **List Options.** At least two, including the status quo and the rejected one. State why each
   was real.
4. **Write the Decision.** One sentence: what we chose, and why in one line.
5. **Write Consequences.** Good and bad. What becomes easier, what becomes harder, what we
   accept.
6. **Write Revisit When.** The signal that should reopen the decision: scale, cost, team size, a
   dependency change.
7. **Link the source.** The PR, commit, or issue that implemented it.

Use the canonical [ADR template](../../01-documentation/adrs-templates/adr-template.md). One
decision per ADR. A decision with no rejected alternative is a preference.

## 🚫 Do not

- Narrate code instead of a decision.
- Record a decision with no rejected alternative.
- Rewrite history to make an old choice look inevitable.
- Write an ADR for a reversible choice; keep that in the PR.
- Bury the bad consequences at the bottom; put them in Consequences where they belong.

## ✅ Done when

- [ ] Context is factual and constraint-first.
- [ ] At least one credible alternative is recorded.
- [ ] The decision is one sentence.
- [ ] Consequences include the bad ones.
- [ ] There is a revisit trigger.

## 🔄 Revisit When

- The trigger fires.
- A new constraint makes the trade wrong.
- A reviewer cites the ADR and cannot find the reason in it.
