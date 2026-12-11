# layering: routes, controllers, services, models

> **If the controller knows the price, the price is in the wrong place.** A change that violates
> this path is a design bug, not a style nit — it hides the rule from tests and makes reuse
> impossible.

The default request path is fixed:

```mermaid
graph LR
    A[Route] --> B[Middleware]
    B --> C[Controller]
    C --> D[Service]
    D --> E[Model]
    E --> F[(Database)]
```

## 🧱 Responsibilities

| Layer | Owns | Never does |
| :--- | :--- | :--- |
| **Route** | Path, method, wiring to middleware | Business logic, DB access |
| **Middleware** | Auth, logging, rate limiting, correlation ID | Domain decisions |
| **Controller** | Parse + validate input, shape the response | Domain rules, queries |
| **Service** | All business and domain logic | HTTP concerns, raw SQL |
| **Model** | Database interaction only | Business rules, HTTP |

## 📏 Rules

- **Business logic lives in services.** If a controller contains an `if` that encodes a product
  rule, move it.
- **Controllers parse and validate.** They translate HTTP into a typed call and the result back
  into the envelope.
- **Models do not call services or controllers.** Dependencies point inward.
- **No shared database across services** without an API boundary.
- **No cyclic dependencies** between layers.
- **Pure functions for domain rules.** Keep them free of I/O so they are cheap to test.
- **One reason to change per layer.** A pricing rule change should not touch the route.

## 📤 Response Shape

The controller returns the standard envelope; the service returns a domain result. The
controller maps domain errors to status codes. The service never imports the HTTP framework.

## 🛡️ Enforced by

Layer-scoped tests, import-boundary lint where available, and the constraint reviewer. See
[`04-reference-code/01-layered-architecture.md`](../../04-reference-code/01-layered-architecture.md).

## 🔄 Revisit When

- A layer starts importing across the boundary.
- A "service" becomes a second controller with a different name.
