# Pi RPC timing across releases

Pi v1.3.0–v1.7.0 · 2026-12-02 (UTC) · Node v22.23.2 · macOS 26.6.2 arm64

**v1.7.0 took 3.8% longer than v1.3.0 by median session time** (8.191 s vs. 7.893 s). It took longer in all five rounds, though the observed ranges overlap. These runs show no speedup across releases on this workload; they do not establish a general Pi regression or measure model inference speed.

## Session time and throughput

Each release ran five fresh sessions. Each session completed 2,000 prompts, 4,000 model turns, 2,000 synthetic 8 KiB tool results, and 46 automatic compactions. Session time runs from the first RPC prompt write to the final `agent_settled` event. Build, startup, and shutdown are excluded. Change is relative to v1.3.0; a positive value means the session took longer.

| Pi | Runs | Median session (s) | Min–max (s) | Change | Turns/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1.3.0 | 5 | 7.893 | 7.876–8.006 | 0.0% | 506.7 |
| v1.4.0 | 5 | 8.005 | 7.865–8.063 | 1.4% | 499.7 |
| v1.5.0 | 5 | 7.947 | 7.919–8.275 | 0.7% | 503.3 |
| v1.6.0 | 5 | 8.024 | 7.936–8.314 | 1.7% | 498.5 |
| v1.7.0 | 5 | 8.191 | 7.944–8.329 | 3.8% | 488.3 |

## Prompt latency

Session length had a larger effect than release choice: a typical prompt took about 1.9 ms in the first 500 prompts and 6.2–6.3 ms in the last 500. Each cell below is the median of five per-session latency statistics, in milliseconds, measured from the prompt write to its corresponding `agent_settled`.

| Pi | p50 | p95 | First quarter p50 | First quarter p95 | Last quarter p50 | Last quarter p95 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| v1.3.0 | 3.69 | 6.89 | 1.91 | 2.64 | 6.24 | 7.41 |
| v1.4.0 | 3.72 | 6.96 | 1.91 | 2.70 | 6.29 | 7.54 |
| v1.5.0 | 3.74 | 7.08 | 1.90 | 2.62 | 6.31 | 7.76 |
| v1.6.0 | 3.77 | 6.97 | 1.93 | 2.62 | 6.34 | 7.48 |
| v1.7.0 | 3.83 | 7.05 | 1.93 | 2.71 | 6.34 | 7.64 |

## Reproduce

From the benchmark repository, after installing the [documented prerequisites](https://github.com/rkoeze/pi_benchmarks/blob/4de5147330a2ec2afc3b5e09bc1e74d3f02ad329/docs/pi-coding-agent-timing-benchmark.md):

```sh
node scripts/benchmark-coding-agent-timing.mjs --runs 5
```

All releases used the same [seeded scenario](https://github.com/rkoeze/pi_benchmarks/blob/4de5147330a2ec2afc3b5e09bc1e74d3f02ad329/scenarios/tool-results-auto-compaction.yaml), offline faux provider, and driver-side RPC reader. The starting release rotated each round. The driver measured time; the Pi processes ran with normal garbage collection but without benchmark heap hooks, GC tracing, heap snapshots, or per-turn checkpoint writes.

[Recorded timing summary](https://github.com/rkoeze/pi_benchmarks/blob/4de5147330a2ec2afc3b5e09bc1e74d3f02ad329/benchmark_results/timing/tool-results-auto-compaction/summary.md) · [Separate heap usage reports](https://github.com/rkoeze/pi_benchmarks/wiki/Pi-Minor-Release-Comparison)
