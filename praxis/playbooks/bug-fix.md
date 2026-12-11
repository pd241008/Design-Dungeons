# bug-fix: reproduce, root-cause, verify

> **Reproduce first. A fix without a reproduction is a guess with a green diff.** Most of the
> postmortems in this repo started with a reproduction, not a theory.

## 🪜 Steps

1. **Reproduce.** State expected vs actual and the smallest way to trigger it. Run it and
   capture the real output. If you cannot reproduce, stop and gather evidence; do not edit code
   to see what happens.
2. **Write the failing check.** Add a test or script that fails for the reported reason. Run it
   and watch it fail before the fix.
3. **Find the first wrong state.** Walk backward from the symptom to the place the system first
   diverged from its invariant. See
   [`principle-fix-root-causes`](../skills/principle-fix-root-causes/SKILL.md).
4. **Fix at the root.** Change the state, contract, or type that was wrong. A guard is allowed
   only for a legitimate state.
5. **Verify.** Run the failing check → it passes. Then run the real path and paste the output.
6. **Check the blast radius.** Search for other callers of the changed function, other tests
   that assert the old behavior, and related paths. Update or explain them.
7. **Report.** What was wrong, the root cause, the fix, the command and result, and anything not
   verified.

## 🚫 Do not

- Add a guard for state that should be impossible.
- Fix the symptom in the caller when the contract is wrong.
- Declare done because "it compiles" or because an unrelated suite is green.
- Bundle a refactor or rename into the bug fix. The reviewer cannot tell which line fixed it.

## ✅ Done when

- [ ] A reproduction test fails before and passes after.
- [ ] The real path was executed and the output shown.
- [ ] Related callers and tests were checked.
- [ ] The report names what was not verified.

## 🔄 Revisit When

- The bug returns in a new form — the first fix was a symptom.
- The reproduction is too slow or too flaky to keep; replace it, don't delete the check.
