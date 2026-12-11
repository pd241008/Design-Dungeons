---
name: principle-instrument-before-optimize
description: Apply before any performance change. Measure a reproducible baseline, find the actual limiter with a profiler, and change one lever at a time. Use when a task says slow, optimize, latency, throughput, memory, or speed up.
---

# Instrument Before You Optimize

> **Optimization without a measurement is a coin flip you bill to the team.** No baseline, no
> change. A performance PR without a before/after is a rewrite with extra risk.

The Helios ensemble did not OOM because the model was too big. It loaded every model and every
SHAP explainer at once. A larger box would have hidden that limiter for a month and then it
would have come back.

## ✅ Do

1. Write the baseline down: workload size, warm or cold, hardware, run count, p50/p95.
2. Profile the real path. Name the limiter — CPU, allocation, I/O, lock, network, N+1, or an
   unbounded loop. "It felt slow" is not a limiter.
3. Change one lever. Re-measure with the same harness. If the number moves, you know what moved
   it.
4. Report the after number with its variance and what it did **not** speed up.

## 🚫 Refuse

- A speedup claim from one run with no workload description.
- Optimizing a function that is not on the measured hot path.
- Stacking five optimizations in one diff; when it regresses you won't know what to revert.
- A cache added before the read is proven expensive and repeatable.
- A distributed component to solve a local hot loop.

A profiler is not a verdict. It shows where time went, not whether that time was necessary.
Trace the hot frame back to a product requirement before you rewrite it.

See [`11-performance/`](../../../11-performance/performance-patterns.md).

## 🔄 Revisit When

- The workload shape changes by an order of magnitude.
- A new cache, queue, or model introduces a new limiter.
- The budget is met but the user still calls it slow — you measured the wrong thing.
