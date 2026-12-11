# feature: define the data shape first

> **Define the data shape first. Get the types right and the implementation becomes obvious.**
> Build the UI first and you will discover the contract in the browser, then pay for it in the
> service.

## 🪜 Steps

1. **Name the behavior.** One paragraph: what the user can now do, and what is explicitly out of
   scope.
2. **Name the data shape.** The request, the stored record, the response, and the error cases.
   This is the contract the rest of the work follows.
3. **Plan the layers.** Route → controller → service → model. Say which layer owns each rule.
   See [`constraints/layering.md`](../constraints/layering.md).
4. **Check constraints.** Load the language and surface constraint files. List the hard rules in
   the task, not in your head.
5. **Break into verifiable units.** Each unit ends in a state you can check. Put them in the todo
   list in order.
6. **Build the smallest vertical slice.** One endpoint or one job end to end, with its test,
   before widening.
7. **Test behavior, not implementation.** The test asserts what a user can observe.
8. **Verify the real path.** Run it, read the actual response or stored value, show the output.
9. **Decide the record.** Reversible choice → PR description. Irreversible or surprising →
   [ADR playbook](./adr.md).

## 🚫 Do not

- Build the UI before the data contract is settled.
- Add a dependency without a stated reason and a health/license check.
- Put domain rules in the controller.
- Ship a happy path with no failure, empty, or permission cases.
- Call a mocked service "end to end."

## ✅ Done when

- [ ] The data shape and error cases are written down.
- [ ] Each changed layer has a test or a stated reason it does not.
- [ ] The real path was executed and the output shown.
- [ ] The diff is scoped to the feature.
- [ ] An irreversible decision has an ADR.

## 🔄 Revisit When

- The data shape changes after the first caller — the contract was guessed.
- The "smallest slice" needs a second service to prove itself.
