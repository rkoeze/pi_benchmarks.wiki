# Post-GC retained heap growth

Pi v1.3.0–v1.8.0 · 2026-12-04 UTC · Node v22.23.2 · macOS 26.6.2 arm64 (Apple M2 Pro) · seed 42

Five fresh Pi processes per release, with version order rotated between rounds. Each ran the same 2,000-prompt tool workload. After each 250th settled prompt, Pi waited for idle, yielded an event-loop turn, forced GC, and read its own heap. Each run produced all eight samples. No V8 trace or heap snapshots were enabled.

**Rate:** (post-GC MiB at 2,000 − post-GC MiB at 250) × 1,000 / 1,750. Rates below are in MiB per 1,000 prompts. Each range and median is over the five **within-run rates**, not the difference of two median heaps.

| Pi | Successful runs | Median rate | Min–max rate | Median final heap (MiB) |
| --- | ---: | ---: | ---: | ---: |
| v1.3.0 | 5/5 | 9.697 | 9.695–9.699 | 54.622 |
| v1.4.0 | 5/5 | 9.705 | 9.689–9.706 | 54.951 |
| v1.5.0 | 5/5 | 9.974 | 9.959–9.979 | 55.453 |
| v1.6.0 | 5/5 | 9.972 | 9.968–9.974 | 56.250 |
| v1.7.0 | 5/5 | 9.961 | 9.957–9.969 | 56.434 |
| v1.8.0 | 5/5 | 9.964 | 9.959–9.976 | 56.600 |

The median for v1.8.0 was 0.0031 MiB per 1,000 prompts higher than v1.7.0. Compare that gap with range widths of 0.0115 (v1.7.0) and 0.0173 (v1.8.0); the observed ranges overlap. This is one workload on one host, not evidence of a general leak or speed change.

Forced collections change peaks and GC timing. For unforced measurements see the [heap and V8 GC report](https://github.com/rkoeze/pi_benchmarks/wiki/Pi-Minor-Release-Comparison). For latency see the [timing-only comparison](https://github.com/rkoeze/pi_benchmarks/wiki/Pi-RPC-Timing-Comparison).

[Verified run index](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/benchmark_results/2026-12-04/README.md) · [benchmark commit `cdfe04c7c`](https://github.com/rkoeze/pi_benchmarks/commit/cdfe04c7c6dbbc3384d0bee98da70e40bffff559)

## Individual trials

Cells show MiB of growth per 1,000 prompts / final post-GC MiB.

| Pi | Round 1 | Round 2 | Round 3 | Round 4 | Round 5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| v1.3.0 | 9.6953 / 54.613 | 9.6992 / 54.626 | 9.6964 / 54.616 | 9.6992 / 54.628 | 9.6969 / 54.622 |
| v1.4.0 | 9.7051 / 54.951 | 9.7017 / 54.957 | 9.7052 / 54.946 | 9.7061 / 54.969 | 9.6887 / 54.920 |
| v1.5.0 | 9.9594 / 55.431 | 9.9779 / 55.460 | 9.9789 / 55.466 | 9.9743 / 55.453 | 9.9621 / 55.441 |
| v1.6.0 | 9.9692 / 56.250 | 9.9722 / 56.247 | 9.9738 / 56.265 | 9.9680 / 56.246 | 9.9720 / 56.254 |
| v1.7.0 | 9.9574 / 56.430 | 9.9689 / 56.450 | 9.9608 / 56.434 | 9.9611 / 56.423 | 9.9578 / 56.435 |
| v1.8.0 | 9.9759 / 56.619 | 9.9586 / 56.590 | 9.9640 / 56.600 | 9.9647 / 56.604 | 9.9611 / 56.593 |

## Representative charts

Each chart is the trial with the median rate for its release. The lower panel plots actual post-GC MiB by completed prompt, with dashed guides at Pi compactions.

### v1.3.0 · round 5

![Post-GC heap by completed prompt for v1.3.0, round 5](images/20261204T030721Z-tool-results-auto-compaction-post-gc/v1.3.0.svg)

### v1.4.0 · round 1

![Post-GC heap by completed prompt for v1.4.0, round 1](images/20261204T030721Z-tool-results-auto-compaction-post-gc/v1.4.0.svg)

### v1.5.0 · round 4

![Post-GC heap by completed prompt for v1.5.0, round 4](images/20261204T030721Z-tool-results-auto-compaction-post-gc/v1.5.0.svg)

### v1.6.0 · round 5

![Post-GC heap by completed prompt for v1.6.0, round 5](images/20261204T030721Z-tool-results-auto-compaction-post-gc/v1.6.0.svg)

### v1.7.0 · round 3

![Post-GC heap by completed prompt for v1.7.0, round 3](images/20261204T030721Z-tool-results-auto-compaction-post-gc/v1.7.0.svg)

### v1.8.0 · round 3

![Post-GC heap by completed prompt for v1.8.0, round 3](images/20261204T030721Z-tool-results-auto-compaction-post-gc/v1.8.0.svg)

## Reproduce

See the [method and prerequisites](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/docs/pi-coding-agent-memory-benchmark-plan.md#post-gc-heap-growth).

```sh
node scripts/tool-results-auto-compaction/run.mjs --post-gc-every 250 --runs 5
```
