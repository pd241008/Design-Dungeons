# ⚡ Performance Patterns

> **Measure first, change second.** Performance work is a science, not a guess. A change
> without a before/after number is not an optimization — it is a rewrite with extra risk.

This is the workflow we run when the tenet has to survive a real workload and a reviewer who
wants the number.

---

## 🧭 The Core Loop

```mermaid
graph LR
    A[Define the symptom] --> B[Measure a baseline]
    B --> C[Find the limiter]
    C --> D[Change one thing]
    D --> E[Re-measure]
    E -->|regression| D
    E -->|win| F[Verify end-to-end]
    F --> G[Record the number]
```

> [!IMPORTANT]
> **If you cannot state the baseline and the target, you are not optimizing — you are
> redecorating.**

Every performance PR answers four questions in its description:

1. **Baseline** — what number did we start at, on what hardware, with what workload?
2. **Limiter** — what did the profile say was actually slow? (CPU, allocation, I/O, lock, network, N+1)
3. **Change** — what single lever moved it?
4. **Result** — the after number, the variance, and what work it did *not* speed up.

---

## 1️⃣ Establish a Baseline

A baseline is only useful if it is reproducible.

| Baseline element | Why it matters |
| :--- | :--- |
| **Workload shape** | 50 rows and 5 million rows have different bottlenecks. State the size. |
| **Warm/cold state** | JIT warmup, caches, and connection pools change the answer. Say which. |
| **Hardware / runtime** | Laptop, CI runner, container limits, Node version, Python build. |
| **Number of runs** | One run is an anecdote. Use at least 5 and report the spread. |

> [!WARNING]
> **A single benchmark run is not a measurement.** Report min/median/max (or p50/p95)
> and keep the harness runnable, so the reviewer can reproduce it.

### Tooling defaults

| Layer | Instrument first |
| :--- | :--- |
| **Node.js** | `--cpu-prof`, `clinic`, heap snapshots, `process.memoryUsage()` |
| **Python** | `cProfile` / `py-spy`, `tracemalloc`, `time.perf_counter()` around the real call |
| **Database** | Query plans (`EXPLAIN ANALYZE`), slow-query log, connection-pool stats |
| **HTTP/edge** | p50/p95/p99 latency, error rate, saturation, queue depth |
| **Frontend** | Lighthouse, React Profiler, network waterfall, long tasks |

---

## 2️⃣ Find the Limiter

Instrumentation answers *where* time goes. Profiling answers *why*.

Common limiters seen in this playbook's projects:

- **Unbounded memory** — the Helios ensemble OOM at predict-time came from loading every
  model + SHAP explainer at once. The fix was bounded concurrency and lazy loading, not a
  bigger box.
- **Pagination that never ends** — the Helios STAC pagination loop fetched page after page
  until the process died. The limiter was the loop contract, not the network.
- **N+1 lookups** — one query per row hides behind a fast local database and then explodes
  under production latency. Count queries per request, not just total time.
- **Ring-buffer overflow** — Aegis edge telemetry needed bounded buffers plus backpressure
  so a slow sink could not drop or grow unbounded.
- **Idle work** — timers, polling, and re-renders that run when nothing changed. These show
  up as constant CPU, not slow requests.

> [!TIP]
> **A profiler is not a verdict.** Flame graphs show where time is spent, not whether that
> time is necessary. Trace the hot frame back to the product requirement before rewriting it.

---

## 3️⃣ Change One Lever at a Time

| Pattern | Use when | Watch for |
| :--- | :--- | :--- |
| **Caching** | The same expensive read repeats and staleness is acceptable | Invalidation bugs, memory growth, thundering herd |
| **Batching** | Many small round-trips dominate | Batch size limits, partial failure semantics |
| **Bounded concurrency** | Work fans out to I/O or models | Memory ceilings, downstream rate limits |
| **Streaming** | The payload is larger than memory | Backpressure, partial-consumer handling |
| **Lazy loading** | Startup cost comes from unused work | First-use latency, cold-start budget |
| **Algorithmic change** | The profile shows the same hot loop | Correctness around edge cases |

> [!WARNING]
> **Do not stack five optimizations into one PR.** If the number improves, you will not know
> which change did it. If it regresses, you will not know which one to revert. If a lever does
> not move the number, delete it — don't keep it because it looks faster.

### The performance budget

Write the budget before the code:

```text
Endpoint:   POST /api/analyze
Baseline:   p95 = 1,840 ms / 120 MB peak RSS
Budget:     p95 ≤ 600 ms / 256 MB peak RSS
Workload:   1,000 requests, 25 concurrent, warm cache, 4 vCPU
```

A feature that ships without a budget has no definition of "fast enough."

---

## 4️⃣ Re-measure and Explain the Number

Before reporting a win, rule out the confounds:

- **Limiter changed** — did you accidentally remove the work instead of speeding it up?
- **Tuning** — did you change thread counts, pool sizes, or batch sizes in the same change?
- **Errors** — did the new path silently return fewer results?
- **Repeat runs** — is the improvement larger than the run-to-run noise?
- **End-to-end relevance** — did the isolated benchmark improvement survive in the real path?

> [!NOTE]
> **Compare like with like.** A cold-start number versus a warm-cache number is not a
> speedup; it is two different experiments.

---

## 🚫 Anti-Patterns

> [!WARNING]
> **DO NOT:**
>
> - Optimize a function that is not on the measured hot path.
> - Add a cache before proving the read is expensive and repeatable.
> - Report a speedup from a single run with no variance and no workload description.
> - Hide a regression by changing the benchmark, the dataset, or the hardware.
> - Trade correctness for a number you cannot reproduce.
> - Add a distributed component to solve a local hot loop.

---

## ✅ Performance Review Checklist

- [ ] Baseline and target are written down, with workload and hardware.
- [ ] The limiter was measured, not assumed.
- [ ] One lever changed; the diff is reviewable.
- [ ] Result includes variance and an end-to-end check.
- [ ] No correctness, error-rate, or memory regression hidden by the win.
- [ ] The benchmark is committed or reproducible.
- [ ] The number is recorded in the PR / changelog when it matters.

---

## 🔄 Revisit When

- The workload shape changes by an order of magnitude.
- A new cache, queue, or model introduces a new limiter.
- The performance budget is met but the UX is still slow (measure the right thing).
- An optimization adds enough complexity that the maintenance cost exceeds the gain.
