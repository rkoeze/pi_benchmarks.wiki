# Heap usage reports

Pi v1.3.0–v1.7.0 · 2026-12-02 (UTC) · Node v22.23.2, macOS 26.6.2 arm64

Each release ran 500 prompts, 1,000 model turns, and 500 synthetic 8 KiB tool results with the faux provider and no forced garbage collection.

| Pi | Revision | Sampled peak (MiB) | Finish (MiB) | Compactions |
|---|---|---:|---:|---:|
| [v1.3.0](#v130) | [`71023aec1`](https://github.com/earendil-works/pi/tree/71023aec1546d6d677a65669c5665c0927ce0dd0) | 79.6 | 77.4 | 11 |
| [v1.4.0](#v140) | [`4a080252f`](https://github.com/earendil-works/pi/tree/4a080252f06caf63a525d7873c5d94d3c23887e0) | 80.9 | 80.6 | 11 |
| [v1.5.0](#v150) | [`f9a263655`](https://github.com/earendil-works/pi/tree/f9a26365568127461c47a07a37dcb42c140a3ac5) | 79.4 | 79.2 | 11 |
| [v1.6.0](#v160) | [`faac58588`](https://github.com/earendil-works/pi/tree/faac585884ae2c013a6b1400f3e9e77f10b34bac) | 79.4 | 79.2 | 11 |
| [v1.7.0](#v170) | [`fb0fe8235`](https://github.com/earendil-works/pi/tree/fb0fe823539f6d04850f6e34748c01f01f212e1f) | 80.3 | 80.0 | 11 |

This is one run per release. Heap figures are sampled JavaScript heap used, not peak process RSS or post-GC retained memory. The charts show heap usage and active context by completed model turn. Dashed markers denote successful compactions. Active context counts messages visible to the model, not the full in-memory transcript.

## v1.3.0

![Heap usage and active context by completed model turn on Pi v1.3.0](images/20261202T025442Z-tool-results-auto-compaction/v1.3.0.svg)

<details>
<summary>Completed compactions (11)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 57.3 | 38 |
| 2 | 95 | 189 | 46.8 | 38 |
| 3 | 138 | 275 | 58.0 | 38 |
| 4 | 181 | 361 | 61.1 | 38 |
| 5 | 224 | 447 | 64.8 | 38 |
| 6 | 267 | 533 | 57.9 | 38 |
| 7 | 310 | 619 | 60.4 | 38 |
| 8 | 353 | 705 | 71.5 | 38 |
| 9 | 396 | 791 | 73.8 | 38 |
| 10 | 439 | 877 | 66.9 | 38 |
| 11 | 482 | 963 | 75.5 | 38 |

</details>

## v1.4.0

![Heap usage and active context by completed model turn on Pi v1.4.0](images/20261202T025442Z-tool-results-auto-compaction/v1.4.0.svg)

<details>
<summary>Completed compactions (11)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 44.0 | 38 |
| 2 | 95 | 189 | 48.6 | 38 |
| 3 | 138 | 275 | 60.6 | 38 |
| 4 | 181 | 361 | 61.8 | 38 |
| 5 | 224 | 447 | 65.5 | 38 |
| 6 | 267 | 533 | 64.0 | 38 |
| 7 | 310 | 619 | 66.3 | 38 |
| 8 | 353 | 705 | 63.2 | 38 |
| 9 | 396 | 791 | 65.5 | 38 |
| 10 | 439 | 877 | 73.9 | 38 |
| 11 | 482 | 963 | 67.0 | 38 |

</details>

## v1.5.0

![Heap usage and active context by completed model turn on Pi v1.5.0](images/20261202T025442Z-tool-results-auto-compaction/v1.5.0.svg)

<details>
<summary>Completed compactions (11)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 57.2 | 38 |
| 2 | 95 | 189 | 58.1 | 38 |
| 3 | 138 | 275 | 53.1 | 38 |
| 4 | 181 | 361 | 55.9 | 38 |
| 5 | 224 | 447 | 64.1 | 38 |
| 6 | 267 | 533 | 57.2 | 38 |
| 7 | 310 | 619 | 59.7 | 38 |
| 8 | 353 | 705 | 70.8 | 38 |
| 9 | 396 | 791 | 64.0 | 38 |
| 10 | 439 | 877 | 72.5 | 38 |
| 11 | 482 | 963 | 65.5 | 38 |

</details>

## v1.6.0

![Heap usage and active context by completed model turn on Pi v1.6.0](images/20261202T025442Z-tool-results-auto-compaction/v1.6.0.svg)

<details>
<summary>Completed compactions (11)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 58.9 | 38 |
| 2 | 95 | 189 | 58.2 | 38 |
| 3 | 138 | 275 | 53.1 | 38 |
| 4 | 181 | 361 | 55.7 | 38 |
| 5 | 224 | 447 | 64.1 | 38 |
| 6 | 267 | 533 | 57.2 | 38 |
| 7 | 310 | 619 | 59.7 | 38 |
| 8 | 353 | 705 | 70.8 | 38 |
| 9 | 396 | 791 | 64.0 | 38 |
| 10 | 439 | 877 | 72.5 | 38 |
| 11 | 482 | 963 | 65.5 | 38 |

</details>

## v1.7.0

![Heap usage and active context by completed model turn on Pi v1.7.0](images/20261202T025442Z-tool-results-auto-compaction/v1.7.0.svg)

<details>
<summary>Completed compactions (11)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 48.0 | 38 |
| 2 | 95 | 189 | 55.4 | 38 |
| 3 | 138 | 275 | 49.6 | 38 |
| 4 | 181 | 361 | 52.0 | 38 |
| 5 | 224 | 447 | 54.7 | 38 |
| 6 | 267 | 533 | 63.4 | 38 |
| 7 | 310 | 619 | 65.9 | 38 |
| 8 | 353 | 705 | 62.6 | 38 |
| 9 | 396 | 791 | 64.9 | 38 |
| 10 | 439 | 877 | 73.3 | 38 |
| 11 | 482 | 963 | 66.4 | 38 |

</details>
