# Pi benchmark results

- [Pi v1.3.0–v1.7.0 comparison](https://github.com/rkoeze/pi_benchmarks/wiki/Pi-Minor-Release-Comparison): same RPC workload, SVG charts, and full reports for all five releases.
- [HTML report index](https://rkoeze.github.io/pi_benchmarks/)

## Historical benchmark survey

Recorded on **Pi 1.7.0 (`b9aae3596`), Node v22.23.2, macOS arm64**. These are historical results, not measurements of the current submodule revision. The fixtures use synthetic input and no real model provider.

## Coding-agent RPC baseline

The [tool-results and auto-compaction fixture](https://github.com/rkoeze/pi_benchmarks/blob/f4534e1/scenarios/tool-results-auto-compaction.yaml) ran with 8 KiB tool results.

| Prompts | Model turns | Tool calls | Compactions | Summary requests | Highest sampled `heapUsed` |
|---:|---:|---:|---:|---:|---:|
| 500 | 1,000 | 500 | 11 | 22 | 79.8 MiB |

`heapUsed` was sampled at checkpoints. It is neither peak process RSS nor post-GC live heap. This was a stock run, not an end-to-end comparison of the prototypes below.

## Memory microbenchmarks

Stock → prototype, medians of five fresh processes per variant. Peak RSS includes setup; sampled JS allocations are cumulative estimates from separate runs. The prototypes were not shipped changes.

| Workload and change | Peak RSS (MiB) | Time (ms) | Sampled JS allocations (MiB) |
|---|---:|---:|---:|
| Paste 2 MiB: filter without character arrays | 164.4 → 62.4 | 75.0 → 2.1 | 135.7 → 2.1 |
| Paste 512 KiB, then type 64 spaces: share text across undo snapshots | 98.6 → 85.3 | 26.7 → 23.3 | 67.2 → 34.9 |
| Eight edits to a 4.46 MiB file: reuse fuzzy normalization | 193.7 → 145.0 | 144.7 → 63.3 | 169.4 → 56.9 |
| Same file, one edit (control) | 127.3 → 127.6 | 28.9 → 28.7 | 25.2 → 25.3 |
| Export 24.67 MiB JSONL: insert transcript data last | 453.5 → 321.5 | 183.7 → 141.1 | 341.5 → 144.7 |
| Same export: write transcript data incrementally | 453.5 → 143.9 | 183.7 → 115.4 | 341.5 → 137.1 |
| Format 64 summary inputs with eight blocks per tool result: collect only the prefix | 66.2 → 66.0 | 3.84 → 3.13 | 32.4 → 14.4 |
| Same summary text, one block per result (control) | 65.1 → 65.0 | 2.01 → 1.98 | 7.9 → 7.5 |

In separate post-GC measurements, undo history added **32.69 → 0.68 MiB** of live heap above the idle baseline while the draft was active. Both variants returned to within 0.3 MiB of baseline after clearing the draft. The two export prototypes are alternatives, not additive savings.

[Recorded survey and measurement setup](https://github.com/rkoeze/pi_benchmarks/blob/f4534e1/docs/pi-memory-survey.md) · [Run the RPC benchmark](https://github.com/rkoeze/pi_benchmarks/blob/master/docs/pi-coding-agent-memory-benchmark-plan.md)
