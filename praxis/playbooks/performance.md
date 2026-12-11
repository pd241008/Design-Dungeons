# performance: baseline, limiter, one lever

> **Baseline → limiter → one lever → re-measure. No number, no change.** The Helios OOM was not
> a slow model; it was an unbounded load. A profile found that in an hour. A bigger box would
> have hidden it for a month.

## 🪜 Steps

1. **State the symptom and the budget.** Which path is slow, at what workload, and what number
   counts as fixed? Write the budget down.
2. **Measure the baseline.** At least five runs. Report p50/p95 and memory, with warm/cold state
   and hardware. See
   [`principle-instrument-before-optimize`](../skills/principle-instrument-before-optimize/SKILL.md).
3. **Find the limiter.** Profile the real path. Name it: CPU, allocation, I/O, lock, network,
   N+1, or an unbounded loop. "It felt slow" is not a limiter.
4. **Change one lever.** Cache, batch, bound concurrency, stream, lazy-load, or change the
   algorithm. One at a time.
5. **Re-measure.** Same workload, same harness. Report variance, not a single sample.
6. **Check the confounds.** Did you remove work, change tuning, or drop errors? Did the gain
   survive end to end?
7. **Record the number.** Put baseline, limiter, change, and result in the PR. Commit the harness
   when it must be reproducible.

## 🚫 Refuse

- A speedup claim from one run on an unstated workload.
- Stacking several optimizations in one diff.
- A cache before the read is proven expensive and repeatable.
- A distributed component to solve a local hot loop.
- A benchmark that got easier to make the number look better.

## ✅ Done when

- [ ] Baseline and target are written with workload and hardware.
- [ ] The limiter was measured, not assumed.
- [ ] One lever changed; the diff is reviewable.
- [ ] The result includes variance and an end-to-end check.
- [ ] The number is explained with its limiter.

## 🔄 Revisit When

- The workload shape changes by an order of magnitude.
- The optimization adds more maintenance than the gain is worth.
- The budget is met but the user still calls it slow.
