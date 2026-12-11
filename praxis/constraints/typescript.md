# typescript: types, boundaries, errors

> **`any` is not a style preference. It is a hole in the one thing that catches your mistakes
> before production does.** Use `unknown` at the edge and narrow it; do not hand the compiler a
> reason to stop helping.

## 🔤 Types

- **No `any`.** Use `unknown` at a boundary, then narrow it with a schema or a type guard. The
  only exception is a documented external boundary, marked with a comment that names the vendor
  and the reason.
- **No `as` casts to silence the compiler.** A cast is a claim; prove it with a guard or fix the
  type. `as const` is fine.
- **Enable strict mode.** `strict`, `noUncheckedIndexedAccess`, and `noImplicitAny` on.
- **Make illegal states unrepresentable.** Prefer a discriminated union over parallel booleans.
  Two booleans give you four states; you wanted three.
- **Brand semantic primitives** (IDs, currencies, timestamps) when mixing them is a bug.
- **Parse external data at the boundary.** A fetch response is `unknown` until validated.

## 💥 Errors

- **No empty `catch`.** Handle or rethrow with context.
- **No `catch (e: any)`.** Narrow with `e instanceof Error` or a helper.
- **Do not log and continue** on a failure whose absence changes behavior.
- **Use a result type** for expected failures; reserve exceptions for unexpected ones.

## 🧩 Functions

- Small, pure, and testable by default.
- No hidden mutable module state; pass dependencies in.
- Prefer explicit return types on exported functions.
- Validate arguments at the public edge, not in every internal helper.

## 📦 Imports & Modules

- No deep relative reaches into another module's internals; use its public entry.
- No circular imports between layers.
- A shared type lives where both sides can import it without reversing the dependency.

## 🛡️ Enforced by

`tsconfig` strict flags, ESLint `@typescript-eslint/no-explicit-any`,
`no-floating-promises`, `no-misused-promises`, and the constraint reviewer.

## 🔄 Revisit When

- A vendor SDK forces an `any` — document the boundary and wrap it.
- A new module introduces a shared type that reverses the dependency.
