# python: types, async, exceptions

> **Async is where silent failures go to hide.** A task with no owner, an `except: pass`, a
> blocking call inside `async def` — none of them fail the test, and all of them fail the
> service.

## 🔤 Types

- **Type every boundary.** Request bodies, config, queue payloads, and third-party responses
  are parsed into Pydantic models or dataclasses before use.
- **MyPy in CI.** No untyped defs in application code; `Any` only with a documented reason.
- **No mutable default arguments.** Use `None` and build inside the function.
- **Prefer frozen dataclasses / models** for values that cross a boundary.

## ⚡ Async

- **Never block the event loop.** No synchronous I/O, CPU-heavy work, or `time.sleep` inside
  `async def`; offload to a thread/process or an async client.
- **Bound concurrency.** Use a semaphore or a worker pool; do not `gather` an unbounded list.
- **Propagate cancellation.** Do not swallow `asyncio.CancelledError`.
- **Give every task an owner** and a failure path; do not fire-and-forget silently.

## 💥 Exceptions & Errors

- **No bare `except:` and no `except Exception: pass`.** Catch the narrowest type, handle it,
  or re-raise with context (`raise ... from`).
- **Do not use exceptions for control flow** in hot paths.
- **Validate config at startup** and fail closed when required values are missing.
- **Log with structure**, including a correlation ID; never log secrets or PII.

## 🗄️ Data & Resources

- **Close what you open.** Context managers for files, sessions, and connections.
- **Parameterize every query.** No f-strings or `%` formatting into SQL.
- **Bound every loop** that reads a paginated or remote source; cap pages and items. The Helios
  STAC loop fetched until the process died — the limiter was the loop, not the network.

## 🛡️ Enforced by

Pydantic models, MyPy, `ruff` (bugbear, asyncio rules), and the constraint reviewer.

## 🔄 Revisit When

- A new remote source has pagination — set the cap before the first call.
- A library adds sync-only calls used inside async paths.
