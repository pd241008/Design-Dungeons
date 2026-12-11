# postmortem: blame the system, not the person

> **Blame the system, not the person. A postmortem that protects a reputation teaches
> nothing.** We have published headlines the per-case data did not support. The fix was to
> change the headline, not defend it.

## 🪜 Steps

1. **Summary and impact.** What happened, who and what was affected, for how long, and how bad.
2. **Timeline.** Detect → diagnose → mitigate → resolve, with timestamps. Facts only.
3. **Root cause.** The first place the system went wrong, not the last person to notice. If there
   are several, name the chain.
4. **What went well / badly.** Detection, response, tooling, communication. Be specific.
5. **Honest assessment.** What was luck, what was skill, what is still unknown. Correct any
   earlier claim the evidence does not support.
6. **Action items.** Each with an owner, a date, and a verification. Prefer structural fixes
   (type, test, lint, guard) over "be more careful."
7. **Verify the actions.** Close the loop: the fix is tested, not just written.

## 🚫 Do not

- Publish a headline the evidence contradicts.
- Stop at the proximate cause.
- Write action items with no owner or date.
- Use the postmortem to justify a rewrite unless the evidence supports it.
- Turn the timeline into a story where you look prescient.

## ✅ Done when

- [ ] Impact and timeline are factual.
- [ ] Root cause is the first wrong state.
- [ ] Claims are separated into observed / inferred / assumed.
- [ ] Every action has an owner, date, and check.
- [ ] Related ADRs or constraints are updated.

## 🔄 Revisit When

- An action item misses its date.
- The same failure mode appears in a different service — the fix was local.
- New evidence contradicts the published root cause.
