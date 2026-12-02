# Pi minor-release comparison

2026-12-02 (UTC) · Node v22.23.2, macOS 26.6.2 arm64. 500 prompts, 1,000 model turns, and 500 synthetic 8 KiB tool results per release. All runs used the faux provider and no forced GC.

| Pi | Revision | Sampled peak (MiB) | Finish (MiB) | Compactions | Report |
|---|---|---:|---:|---:|---|
| v1.3.0 | [`71023aec1`](https://github.com/earendil-works/pi/tree/71023aec1546d6d677a65669c5665c0927ce0dd0) | 79.6 | 77.4 | 11 | [HTML](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.3.0/memory.html) |
| v1.4.0 | [`4a080252f`](https://github.com/earendil-works/pi/tree/4a080252f06caf63a525d7873c5d94d3c23887e0) | 80.9 | 80.6 | 11 | [HTML](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.4.0/memory.html) |
| v1.5.0 | [`f9a263655`](https://github.com/earendil-works/pi/tree/f9a26365568127461c47a07a37dcb42c140a3ac5) | 79.4 | 79.2 | 11 | [HTML](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.5.0/memory.html) |
| v1.6.0 | [`faac58588`](https://github.com/earendil-works/pi/tree/faac585884ae2c013a6b1400f3e9e77f10b34bac) | 79.4 | 79.2 | 11 | [HTML](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.6.0/memory.html) |
| v1.7.0 | [`fb0fe8235`](https://github.com/earendil-works/pi/tree/fb0fe823539f6d04850f6e34748c01f01f212e1f) | 80.3 | 80.0 | 11 | [HTML](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.7.0/memory.html) |

This is one run per release. Heap figures are sampled JavaScript heap used, not peak process RSS or post-GC retained memory. Click a chart for the full report and compaction table.

## v1.3.0

[![Heap and active context by model turn on Pi v1.3.0](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.3.0/memory.svg)](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.3.0/memory.html)

## v1.4.0

[![Heap and active context by model turn on Pi v1.4.0](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.4.0/memory.svg)](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.4.0/memory.html)

## v1.5.0

[![Heap and active context by model turn on Pi v1.5.0](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.5.0/memory.svg)](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.5.0/memory.html)

## v1.6.0

[![Heap and active context by model turn on Pi v1.6.0](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.6.0/memory.svg)](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.6.0/memory.html)

## v1.7.0

[![Heap and active context by model turn on Pi v1.7.0](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.7.0/memory.svg)](https://rkoeze.github.io/pi_benchmarks/runs/20261202T025442Z-tool-results-auto-compaction/v1.7.0/memory.html)
