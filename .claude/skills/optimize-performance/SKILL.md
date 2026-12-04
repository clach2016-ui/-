---
name: optimize-performance
description: Find and fix real performance problems by measuring first - slow functions, heavy queries, large bundles, slow page loads. Use when the user says the app is slow, "البرنامج بطيء", or asks to optimize.
---

# Optimize Performance

**Measure, don't guess.** Most code is fast enough; find the one hot spot.

## Steps
1. **Define "slow"**: which action, how slow now, what target.
2. **Measure a baseline** with the right tool:
   - Python: `cProfile`, `time.perf_counter`; Node: `--prof`, `console.time`;
   - Web: Lighthouse, browser Performance tab, bundle analyzer;
   - DB: `EXPLAIN ANALYZE`, slow-query log.
3. **Find the bottleneck** (usually one of):
   - N+1 queries / missing database index
   - work inside a loop that could be done once (repeated I/O, re-parsing, re-fetching)
   - wrong data structure (list lookup in a loop → use a set/dict)
   - huge images or JS bundles, no caching, no lazy loading
   - blocking/sequential I/O that could run in parallel
4. **Fix one thing**, re-measure, and report before → after numbers.
5. Keep behaviour identical; run the tests.

## Avoid
- Micro-optimizations without measurements.
- Making code much harder to read for a tiny gain.
