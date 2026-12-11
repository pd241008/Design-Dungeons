---
name: principle-explain-the-number
description: Apply before trusting, reporting, or acting on a measured number — a speedup, regression, throughput, latency, accuracy, or eval result. Find the limiter and rule out that it measured the wrong work. Use when a task quotes a benchmark or metric.
---

# Explain the Number

> **A number without a workload, a limiter, and a variance is a rumor with a decimal point.**

This rule exists because fabricated FLOPs and "phantom robustness" shipped once. BlackIce taught
us the expensive version: a headline that the per-case data did not support. The fix was not a
better headline. It was separating what we observed from what we inferred from what we assumed.

## ✅ Do

- State what the number measures and the workload that produced it.
- Name the limiter: CPU, memory, I/O, network, algorithm, or the harness itself.
- Rule out that it measured less work — dropped rows, skipped errors, shorter input.
- Report variance across runs, not one sample.
- Confirm the isolated gain survives end to end.
- Separate **observed** from **inferred** from **assumed**.

## 🚫 Refuse

- A speedup from one run on an unstated workload.
- A headline result that contradicts the per-case data.
- Changing the benchmark, dataset, or hardware to make the number look better.
- Reporting accuracy without the split, seed, and baseline.
- Acting on a number you cannot reproduce.

A negative result is a result. Write it down; the next person will otherwise repeat the
experiment. See [`13-ml-and-research/negative-results.md`](../../../13-ml-and-research/negative-results.md).

## 🔄 Revisit When

- The workload or dataset changes.
- A new harness makes an old comparison meaningless.
- A "win" stops showing up in the real path.
