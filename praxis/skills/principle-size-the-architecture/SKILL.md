---
name: principle-size-the-architecture
description: Apply before adding a service, cache, queue, boundary, or abstraction. Add operational complexity only when measured pain exceeds its cost. Use when a task proposes microservices, Redis, an event bus, sharding, or a new layer.
---

# Size the Architecture

> **Infrastructure is a liability with a pager attached.** Add a service, cache, or queue only
> when the measured pain of not having it beats the cost of keeping it alive.

OmniStat ran under 1,000 events a day. Redis was not making it faster; it was a second thing to
page someone about. We removed it and the system got simpler, not slower. That is the default
outcome of this rule.

## ✅ Do

- Name the measured pain: latency, load, contention, failure isolation, or team friction.
- Price the new component: deploy, monitor, retry, backup, on-call, and its failure modes.
- Try the smaller fix first: index, bound, cache locally, batch, simplify the query.
- Prefer a modular monolith until deployment or team size forces a split.

## 🚫 Refuse

- Redis because it "scales better" at sub-1,000 events a day.
- A service boundary between two functions that share a database.
- A queue to avoid fixing a synchronous design that is already fast enough.
- An abstraction added for a second caller that does not exist yet.

Premature abstraction is a tax on velocity. The bill arrives when the second use case does not
match the first. See [`00-foundations/philosophy.md`](../../../00-foundations/philosophy.md).

## 🔄 Revisit When

- The measured workload or team size crosses the threshold you wrote down.
- On-call load from the component exceeds the pain it removed.
- The "temporary" shim is older than the system it wraps.
