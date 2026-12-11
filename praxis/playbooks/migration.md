# migration: move callers, delete the legacy

> **Move the callers, then delete the old API in the same wave.** A compatibility shim left
> behind becomes permanent because nobody schedules its removal. "Just in case" is how a
> codebase grows two of everything.

## 🪜 Steps

1. **Inventory the callers.** Search the repo for every use of the old API, type, table, or
   config. Count them and note the non-obvious ones: reflection, strings, tests, scripts, CI.
2. **Define the target.** The new shape, who owns it, and the one behavior that must stay
   identical.
3. **Choose the strategy.**
   - **Big-bang** when the surface is small and the test coverage is strong.
   - **Strangler fig** when the old and new must run side by side. See
     [`04-reference-code/03-strangler-fig-migration.md`](../../04-reference-code/03-strangler-fig-migration.md).
4. **Sequence verifiable units.** Each unit migrates a caller group and ends green. Order them so
   the sequence proves itself.
5. **Migrate callers.** Update the call sites first; keep behavior identical.
6. **Delete the legacy path.** Remove the old API, the adapter, and the dead tests in the same
   change.
7. **Verify parity.** Run the old and new paths against the same input where possible, and
   compare output. "It should be the same" is not parity.
8. **Record.** An irreversible migration gets an ADR with the compatibility window and the
   rollback.

## 🚫 Do not

- Keep a compatibility layer "just in case" with no owner and no removal date.
- Migrate data without a rollback plan.
- Mix the migration with a feature change.
- Delete the old path before every caller is migrated.
- Assume a green build means every caller was found.

## ✅ Done when

- [ ] Every caller is inventoried and migrated.
- [ ] The legacy path is deleted.
- [ ] Behavior parity is checked, not assumed.
- [ ] Rollback is defined for data changes.
- [ ] An irreversible decision has an ADR.

## 🔄 Revisit When

- A caller outside the repo shows up after the cutover.
- A compatibility window expires with the shim still in place.
