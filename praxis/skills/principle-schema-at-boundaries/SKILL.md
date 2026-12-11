---
name: principle-schema-at-boundaries
description: Apply when data crosses a trust boundary (HTTP, CLI, queue, file, network, third-party API). Validate and type the input once at the edge, then trust it inside. Use when adding an endpoint, job, integration, or parser.
---

# Schema at Boundaries

> **A trust boundary is where a stranger hands you data. Parse it there, once, and stop
> re-checking it in the domain.**

An `any` at the edge is not a shortcut. It is a promise to crash later, in the layer with the
least context. The controller turns HTTP into a typed value; the service never sees a string it
has to defend against.

## ✅ Do

- Parse and validate external input once, at the edge, into a typed value.
- Reject unknown fields, bad ranges, oversized payloads, and wrong encodings.
- Encode output for its sink: SQL, shell, HTML, path, JSON, headers.
- Make illegal states unrepresentable in the type.
- Keep one validation point; do not re-validate trusted internal data.

## 🚫 Refuse

- `any` in TypeScript except at a documented external boundary.
- Untyped Python at the boundary; use Pydantic / MyPy.
- String-concatenated SQL, shell, or paths.
- Validation scattered through the domain to compensate for a missing edge guard.
- "The client already checks it" as a server-side validation strategy.

See [`15-security/security-standards.md`](../../../15-security/security-standards.md) and
[`00-foundations/engineering-standards.md`](../../../00-foundations/engineering-standards.md).

## 🔄 Revisit When

- A new surface accepts data from outside the process.
- Invalid state keeps reaching the domain — the boundary is leaking.
