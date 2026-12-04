# Pi RPC timing across releases

Pi v1.3.0–v1.8.0 · 2026-12-04 UTC · Node v22.23.2 · macOS 26.6.2 arm64 (Apple M2 Pro) · seed 42

The two scenarios measure different workloads; compare versions **within** a table. Each cell is based on five fresh sessions per release. All use the same offline faux provider, seed, Node executable and driver-side RPC reader. There was no forced GC, tracing or heap sampling. Session time spans the first prompt write to the final `agent_settled`, excluding build, startup and shutdown. Change is relative to v1.3.0; negative means faster.

[Verified run index](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/benchmark_results/2026-12-04/README.md) · [benchmark commit `cdfe04c7c`](https://github.com/rkoeze/pi_benchmarks/commit/cdfe04c7c6dbbc3384d0bee98da70e40bffff559)

## RPC text baseline

100 prompts with 256-byte responses, no tools and no compaction.

Median session time: 0.079 s on v1.8.0 versus 0.080 s on v1.7.0; the observed ranges overlap.

| Pi | Runs | Median session (s) | Min–max (s) | Change | Turns/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1.3.0 | 5 | 0.080 | 0.078–0.084 | 0.0% | 1255.9 |
| v1.4.0 | 5 | 0.078 | 0.077–0.084 | -2.5% | 1287.7 |
| v1.5.0 | 5 | 0.079 | 0.079–0.083 | -0.7% | 1264.3 |
| v1.6.0 | 5 | 0.079 | 0.078–0.081 | -0.3% | 1260.0 |
| v1.7.0 | 5 | 0.080 | 0.079–0.083 | 0.8% | 1246.5 |
| v1.8.0 | 5 | 0.079 | 0.078–0.081 | -1.0% | 1268.6 |

Prompt latency in ms (RPC write → agent_settled). Each column is the median of the per-session statistic.

| Pi | p50 | p95 | First quarter p50 | First quarter p95 | Last quarter p50 | Last quarter p95 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| v1.3.0 | 0.71 | 1.11 | 0.58 | 1.85 | 0.76 | 1.07 |
| v1.4.0 | 0.71 | 1.12 | 0.59 | 1.46 | 0.76 | 0.93 |
| v1.5.0 | 0.72 | 1.13 | 0.61 | 1.87 | 0.76 | 1.20 |
| v1.6.0 | 0.72 | 1.12 | 0.61 | 1.36 | 0.76 | 1.06 |
| v1.7.0 | 0.73 | 1.15 | 0.63 | 1.73 | 0.77 | 1.02 |
| v1.8.0 | 0.71 | 1.06 | 0.62 | 1.24 | 0.75 | 1.03 |

[Recorded text baseline summary](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/benchmark_results/2026-12-04/rpc-text-baseline/timing/summary.md)

## Tool results with auto-compaction

2,000 prompts, 4,000 model turns and 2,000 synthetic 8 KiB tool results per session, with automatic compaction.

Median session time: 8.090 s on v1.8.0 versus 8.024 s on v1.7.0; the observed ranges overlap.

| Pi | Runs | Median session (s) | Min–max (s) | Change | Turns/s |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1.3.0 | 5 | 8.061 | 7.994–8.278 | 0.0% | 496.2 |
| v1.4.0 | 5 | 8.059 | 7.979–8.449 | -0.0% | 496.3 |
| v1.5.0 | 5 | 8.345 | 7.988–8.364 | 3.5% | 479.3 |
| v1.6.0 | 5 | 8.108 | 8.081–8.355 | 0.6% | 493.4 |
| v1.7.0 | 5 | 8.024 | 8.001–8.615 | -0.5% | 498.5 |
| v1.8.0 | 5 | 8.090 | 8.017–8.235 | 0.4% | 494.4 |

Prompt latency in ms (RPC write → agent_settled). Each column is the median of the per-session statistic.

| Pi | p50 | p95 | First quarter p50 | First quarter p95 | Last quarter p50 | Last quarter p95 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| v1.3.0 | 3.80 | 7.13 | 1.90 | 2.66 | 6.38 | 7.82 |
| v1.4.0 | 3.74 | 7.11 | 1.90 | 2.69 | 6.34 | 8.06 |
| v1.5.0 | 3.93 | 7.14 | 2.00 | 2.85 | 6.34 | 8.18 |
| v1.6.0 | 3.77 | 7.26 | 1.94 | 2.72 | 6.46 | 8.18 |
| v1.7.0 | 3.76 | 7.08 | 1.93 | 2.66 | 6.32 | 8.42 |
| v1.8.0 | 3.76 | 7.04 | 1.91 | 2.62 | 6.36 | 7.61 |

[Recorded tool results with auto-compaction summary](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/benchmark_results/2026-12-04/tool-results-auto-compaction/timing/summary.md)

## Reproduce

Install the [prerequisites](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/docs/pi-coding-agent-timing-benchmark.md). The driver rotates the starting release each round and measures from prompt write to `agent_settled`. These are not network or model inference measurements.

```sh
node scripts/rpc-text-baseline/run.mjs
node scripts/rpc-text-baseline/run.mjs --scenario scenarios/tool-results-auto-compaction.yaml --runs 5
```

[Separate heap/GC traces](https://github.com/rkoeze/pi_benchmarks/wiki/Pi-Minor-Release-Comparison) · [Post-GC retained growth](https://github.com/rkoeze/pi_benchmarks/wiki/Post-GC-Heap-Growth)
