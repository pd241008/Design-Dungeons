# api: envelope, status, idempotency

> **One response shape. One status that means what it says.** A `200 OK` with
> `"success": false` is a lie your monitoring will believe.

## 📦 Response Envelope

Every API response uses the standard shape:

```json
{ "success": true, "data": { "id": "123" }, "error": null }
```

```json
{ "success": false, "data": null, "error": { "code": "NOT_FOUND", "message": "Order not found" } }
```

- **HTTP status must match the payload.** Never `200 OK` with `"success": false`.
- `error` carries a stable machine `code` and a human `message`. No stack traces or internals
  in the response; put the detail in server logs with a correlation ID.
- `data` is `null` on error and the payload on success. One shape across endpoints so the client
  has no per-endpoint branches.

## 🔢 Status Codes

| Situation | Status |
| :--- | :--- |
| Success with body | `200` |
| Created | `201` |
| Accepted / async started | `202` |
| No content | `204` |
| Validation failure | `400` / `422` |
| Unauthenticated | `401` |
| Forbidden | `403` |
| Not found | `404` |
| Conflict / duplicate | `409` |
| Rate limited | `429` |
| Server error | `500` |
| Upstream failure | `502` / `504` |

## 📥 Input

- Validate every body, query, and path parameter with a schema at the controller.
- Reject unknown fields by default.
- Cap payload size, page size, and fan-out.
- Validate `Content-Type`; reject unexpected methods.

## 📄 Pagination

- Cursor-based for large or mutating collections; offset only for small, stable sets.
- Always return a next cursor / `has_more`, even when empty.
- **Bound the loop.** Every client and server that pages needs a hard cap. An unbounded
  pagination loop is an outage waiting for a slow upstream.

## 🔁 Idempotency

- Writes that can be retried accept an idempotency key.
- A repeated key returns the first result and creates no duplicate.
- Retries are safe only for idempotent operations; document which ones qualify.

## 🏷️ Versioning & Changes

- A breaking change gets a version or a migration window; never silently change a field's
  meaning.
- Additive fields are safe; removed or retyped fields are breaking.
- Deprecations name a date and a replacement.

## 🛡️ Enforced by

Schema validation at the controller, integration tests for the envelope and status, and the
constraint reviewer. See [`15-security/security-standards.md`](../../15-security/security-standards.md).

## 🔄 Revisit When

- A new endpoint returns a shape the client has to special-case.
- Pagination meets a source that can grow without bound.
