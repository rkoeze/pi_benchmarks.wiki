# Heap usage and V8 GC

Pi v1.3.0–v1.8.0 · 2026-12-04 UTC · Node v22.23.2 · macOS 26.6.2 arm64 (Apple M2 Pro) · seed 42

Each release ran one traced session without forcing GC: 2,000 prompts, 4,000 model turns, 2,000 synthetic 8 KiB tool results, and 46 automatic compactions. The separate [post-GC comparison](https://github.com/rkoeze/pi_benchmarks/wiki/Post-GC-Heap-Growth) measures retained heap; the [timing comparison](https://github.com/rkoeze/pi_benchmarks/wiki/Pi-RPC-Timing-Comparison) runs without memory profiling.

| Pi | Revision | Sampled peak (MiB) | Finish (MiB) | Pi compactions | Minor GCs | Major GCs |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| [v1.3.0](#v130) | [`71023aec1`](https://github.com/earendil-works/pi/tree/71023aec1546d6d677a65669c5665c0927ce0dd0) | 182.0 | 170.0 | 46 | 1271 | 1 |
| [v1.4.0](#v140) | [`4a080252f`](https://github.com/earendil-works/pi/tree/4a080252f06caf63a525d7873c5d94d3c23887e0) | 180.9 | 74.5 | 46 | 1271 | 2 |
| [v1.5.0](#v150) | [`f9a263655`](https://github.com/earendil-works/pi/tree/f9a26365568127461c47a07a37dcb42c140a3ac5) | 179.8 | 75.8 | 46 | 1272 | 2 |
| [v1.6.0](#v160) | [`faac58588`](https://github.com/earendil-works/pi/tree/faac585884ae2c013a6b1400f3e9e77f10b34bac) | 184.7 | 184.7 | 46 | 1272 | 1 |
| [v1.7.0](#v170) | [`fb0fe8235`](https://github.com/earendil-works/pi/tree/fb0fe823539f6d04850f6e34748c01f01f212e1f) | 83.9 | 77.0 | 46 | 1267 | 14 |
| [v1.8.0](#v180) | [`867444aa6`](https://github.com/earendil-works/pi/tree/867444aa64f64a5dd69efe74a620530fa5fd37ea) | 96.1 | 60.4 | 46 | 1275 | 12 |

Heap samples include temporary allocations; the raw finish is not post-GC heap or RSS. Amber guides mark Pi context compactions. Purple markers and bars describe major and minor collections on the JavaScript main thread completed between ready and finish. Counts and peaks can shift with GC timing; these are not averages across repeated trials.

[Verified run index](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/benchmark_results/2026-12-04/README.md) · [benchmark commit `cdfe04c7c`](https://github.com/rkoeze/pi_benchmarks/commit/cdfe04c7c6dbbc3384d0bee98da70e40bffff559) · [Method and untraced controls](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/benchmark_results/2026-12-04/README.md#memory-reports)

Reproduce after installing the [prerequisites](https://github.com/rkoeze/pi_benchmarks/blob/cdfe04c7c6dbbc3384d0bee98da70e40bffff559/docs/pi-coding-agent-memory-benchmark-plan.md): `node scripts/tool-results-auto-compaction/run.mjs --trace-gc`.

## v1.3.0

![Heap, active context and V8 collections for v1.3.0](images/20261204T025827Z-tool-results-auto-compaction-gc-trace/v1.3.0.svg)

<details>
<summary>V8 collection details</summary>

**Major collections**

| End (ms after ready) | Next checkpoint turn | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
| ---: | ---: | ---: | --- | ---: | ---: |
| 150.70 | 137 | 1.70 | finalize incremental marking via task | 52.7 | 41.8 |

**Minor collections by reported reason**

| Reason | Count |
| --- | ---: |
| allocation failure | 903 |
| task | 368 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 52 | 103 | 57.5 | 38 |
| 2 | 95 | 189 | 47.4 | 38 |
| 3 | 138 | 275 | 59.5 | 38 |
| 4 | 181 | 361 | 60.7 | 38 |
| 5 | 224 | 447 | 64.3 | 38 |
| 6 | 267 | 533 | 57.4 | 38 |
| 7 | 310 | 619 | 60.0 | 38 |
| 8 | 353 | 705 | 71.1 | 38 |
| 9 | 396 | 791 | 73.4 | 38 |
| 10 | 439 | 877 | 66.5 | 38 |
| 11 | 482 | 963 | 75.1 | 38 |
| 12 | 525 | 1049 | 72.7 | 38 |
| 13 | 568 | 1135 | 75.1 | 38 |
| 14 | 611 | 1221 | 77.3 | 38 |
| 15 | 654 | 1307 | 87.9 | 38 |
| 16 | 697 | 1393 | 82.5 | 38 |
| 17 | 740 | 1479 | 79.7 | 38 |
| 18 | 783 | 1565 | 92.3 | 38 |
| 19 | 826 | 1651 | 94.2 | 38 |
| 20 | 869 | 1737 | 96.6 | 38 |
| 21 | 912 | 1823 | 89.3 | 38 |
| 22 | 955 | 1909 | 96.9 | 38 |
| 23 | 998 | 1995 | 103.8 | 38 |
| 24 | 1041 | 2081 | 102.5 | 38 |
| 25 | 1084 | 2167 | 105.0 | 38 |
| 26 | 1127 | 2253 | 102.3 | 38 |
| 27 | 1170 | 2339 | 103.2 | 38 |
| 28 | 1213 | 2425 | 111.9 | 38 |
| 29 | 1256 | 2511 | 118.0 | 38 |
| 30 | 1299 | 2597 | 111.6 | 38 |
| 31 | 1342 | 2683 | 112.7 | 38 |
| 32 | 1385 | 2769 | 130.2 | 38 |
| 33 | 1428 | 2855 | 129.9 | 38 |
| 34 | 1471 | 2941 | 132.4 | 38 |
| 35 | 1514 | 3027 | 135.6 | 38 |
| 36 | 1557 | 3113 | 139.3 | 38 |
| 37 | 1600 | 3199 | 131.1 | 38 |
| 38 | 1643 | 3285 | 137.7 | 38 |
| 39 | 1686 | 3371 | 149.8 | 38 |
| 40 | 1729 | 3457 | 151.8 | 38 |
| 41 | 1772 | 3543 | 160.9 | 38 |
| 42 | 1815 | 3629 | 154.6 | 38 |
| 43 | 1858 | 3715 | 169.7 | 38 |
| 44 | 1901 | 3801 | 170.4 | 38 |
| 45 | 1944 | 3887 | 169.3 | 38 |
| 46 | 1987 | 3973 | 170.1 | 38 |

</details>

## v1.4.0

![Heap, active context and V8 collections for v1.4.0](images/20261204T025827Z-tool-results-auto-compaction-gc-trace/v1.4.0.svg)

<details>
<summary>V8 collection details</summary>

**Major collections**

| End (ms after ready) | Next checkpoint turn | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
| ---: | ---: | ---: | --- | ---: | ---: |
| 110.95 | 101 | 1.51 | finalize incremental marking via task | 54.8 | 41.4 |
| 15182.05 | 3967 | 3.15 | finalize incremental marking via task | 180.2 | 69.0 |

**Minor collections by reported reason**

| Reason | Count |
| --- | ---: |
| allocation failure | 894 |
| task | 377 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 52 | 103 | 48.0 | 38 |
| 2 | 95 | 189 | 48.7 | 38 |
| 3 | 138 | 275 | 60.8 | 38 |
| 4 | 181 | 361 | 62.0 | 38 |
| 5 | 224 | 447 | 65.6 | 38 |
| 6 | 267 | 533 | 58.8 | 38 |
| 7 | 310 | 619 | 61.3 | 38 |
| 8 | 353 | 705 | 72.4 | 38 |
| 9 | 396 | 791 | 74.8 | 38 |
| 10 | 439 | 877 | 67.8 | 38 |
| 11 | 482 | 963 | 76.4 | 38 |
| 12 | 525 | 1049 | 82.1 | 38 |
| 13 | 568 | 1135 | 76.3 | 38 |
| 14 | 611 | 1221 | 78.7 | 38 |
| 15 | 654 | 1307 | 89.2 | 38 |
| 16 | 697 | 1393 | 83.8 | 38 |
| 17 | 740 | 1479 | 81.1 | 38 |
| 18 | 783 | 1565 | 93.4 | 38 |
| 19 | 826 | 1651 | 91.4 | 38 |
| 20 | 869 | 1737 | 98.0 | 38 |
| 21 | 912 | 1823 | 90.6 | 38 |
| 22 | 955 | 1909 | 98.2 | 38 |
| 23 | 998 | 1995 | 104.9 | 38 |
| 24 | 1041 | 2081 | 104.1 | 38 |
| 25 | 1084 | 2167 | 106.3 | 38 |
| 26 | 1127 | 2253 | 103.8 | 38 |
| 27 | 1170 | 2339 | 104.3 | 38 |
| 28 | 1213 | 2425 | 113.5 | 38 |
| 29 | 1256 | 2511 | 119.5 | 38 |
| 30 | 1299 | 2597 | 113.0 | 38 |
| 31 | 1342 | 2683 | 113.9 | 38 |
| 32 | 1385 | 2769 | 130.3 | 38 |
| 33 | 1428 | 2855 | 131.7 | 38 |
| 34 | 1471 | 2941 | 134.1 | 38 |
| 35 | 1514 | 3027 | 136.7 | 38 |
| 36 | 1557 | 3113 | 139.4 | 38 |
| 37 | 1600 | 3199 | 146.1 | 38 |
| 38 | 1643 | 3285 | 138.5 | 38 |
| 39 | 1686 | 3371 | 152.4 | 38 |
| 40 | 1729 | 3457 | 149.2 | 38 |
| 41 | 1772 | 3543 | 159.8 | 38 |
| 42 | 1815 | 3629 | 152.5 | 38 |
| 43 | 1858 | 3715 | 162.7 | 38 |
| 44 | 1901 | 3801 | 164.9 | 38 |
| 45 | 1944 | 3887 | 166.8 | 38 |
| 46 | 1987 | 3973 | 75.1 | 38 |

</details>

## v1.5.0

![Heap, active context and V8 collections for v1.5.0](images/20261204T025827Z-tool-results-auto-compaction-gc-trace/v1.5.0.svg)

<details>
<summary>V8 collection details</summary>

**Major collections**

| End (ms after ready) | Next checkpoint turn | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
| ---: | ---: | ---: | --- | ---: | ---: |
| 123.99 | 105 | 2.08 | finalize incremental marking via task | 58.5 | 41.1 |
| 15127.37 | 3939 | 2.53 | finalize incremental marking via task | 165.7 | 58.5 |

**Minor collections by reported reason**

| Reason | Count |
| --- | ---: |
| allocation failure | 897 |
| task | 375 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 52 | 103 | 57.3 | 38 |
| 2 | 95 | 189 | 55.1 | 38 |
| 3 | 138 | 275 | 49.5 | 38 |
| 4 | 181 | 361 | 51.9 | 38 |
| 5 | 224 | 447 | 54.6 | 38 |
| 6 | 267 | 533 | 63.3 | 38 |
| 7 | 310 | 619 | 65.6 | 38 |
| 8 | 353 | 705 | 62.5 | 38 |
| 9 | 396 | 791 | 64.8 | 38 |
| 10 | 439 | 877 | 73.3 | 38 |
| 11 | 482 | 963 | 66.3 | 38 |
| 12 | 525 | 1049 | 81.2 | 38 |
| 13 | 568 | 1135 | 75.7 | 38 |
| 14 | 611 | 1221 | 77.8 | 38 |
| 15 | 654 | 1307 | 88.4 | 38 |
| 16 | 697 | 1393 | 83.3 | 38 |
| 17 | 740 | 1479 | 80.4 | 38 |
| 18 | 783 | 1565 | 92.6 | 38 |
| 19 | 826 | 1651 | 94.8 | 38 |
| 20 | 869 | 1737 | 97.2 | 38 |
| 21 | 912 | 1823 | 89.8 | 38 |
| 22 | 955 | 1909 | 97.7 | 38 |
| 23 | 998 | 1995 | 94.3 | 38 |
| 24 | 1041 | 2081 | 97.3 | 38 |
| 25 | 1084 | 2167 | 99.5 | 38 |
| 26 | 1127 | 2253 | 106.7 | 38 |
| 27 | 1170 | 2339 | 109.7 | 38 |
| 28 | 1213 | 2425 | 115.3 | 38 |
| 29 | 1256 | 2511 | 118.4 | 38 |
| 30 | 1299 | 2597 | 115.4 | 38 |
| 31 | 1342 | 2683 | 113.6 | 38 |
| 32 | 1385 | 2769 | 129.8 | 38 |
| 33 | 1428 | 2855 | 131.2 | 38 |
| 34 | 1471 | 2941 | 133.7 | 38 |
| 35 | 1514 | 3027 | 137.2 | 38 |
| 36 | 1557 | 3113 | 142.5 | 38 |
| 37 | 1600 | 3199 | 135.5 | 38 |
| 38 | 1643 | 3285 | 145.5 | 38 |
| 39 | 1686 | 3371 | 143.9 | 38 |
| 40 | 1729 | 3457 | 151.4 | 38 |
| 41 | 1772 | 3543 | 146.3 | 38 |
| 42 | 1815 | 3629 | 162.9 | 38 |
| 43 | 1858 | 3715 | 157.7 | 38 |
| 44 | 1901 | 3801 | 159.5 | 38 |
| 45 | 1944 | 3887 | 177.6 | 38 |
| 46 | 1987 | 3973 | 76.2 | 38 |

</details>

## v1.6.0

![Heap, active context and V8 collections for v1.6.0](images/20261204T025827Z-tool-results-auto-compaction-gc-trace/v1.6.0.svg)

<details>
<summary>V8 collection details</summary>

**Major collections**

| End (ms after ready) | Next checkpoint turn | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
| ---: | ---: | ---: | --- | ---: | ---: |
| 168.91 | 155 | 1.81 | finalize incremental marking via task | 58.4 | 44.2 |

**Minor collections by reported reason**

| Reason | Count |
| --- | ---: |
| allocation failure | 912 |
| task | 360 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 52 | 103 | 47.7 | 38 |
| 2 | 95 | 189 | 49.4 | 38 |
| 3 | 138 | 275 | 61.3 | 38 |
| 4 | 181 | 361 | 62.5 | 38 |
| 5 | 224 | 447 | 66.3 | 38 |
| 6 | 267 | 533 | 59.6 | 38 |
| 7 | 310 | 619 | 61.9 | 38 |
| 8 | 353 | 705 | 73.0 | 38 |
| 9 | 396 | 791 | 66.2 | 38 |
| 10 | 439 | 877 | 74.6 | 38 |
| 11 | 482 | 963 | 67.7 | 38 |
| 12 | 525 | 1049 | 82.6 | 38 |
| 13 | 568 | 1135 | 77.0 | 38 |
| 14 | 611 | 1221 | 79.5 | 38 |
| 15 | 654 | 1307 | 89.8 | 38 |
| 16 | 697 | 1393 | 84.7 | 38 |
| 17 | 740 | 1479 | 81.8 | 38 |
| 18 | 783 | 1565 | 94.0 | 38 |
| 19 | 826 | 1651 | 96.2 | 38 |
| 20 | 869 | 1737 | 98.6 | 38 |
| 21 | 912 | 1823 | 91.2 | 38 |
| 22 | 955 | 1909 | 98.9 | 38 |
| 23 | 998 | 1995 | 95.7 | 38 |
| 24 | 1041 | 2081 | 98.7 | 38 |
| 25 | 1084 | 2167 | 100.9 | 38 |
| 26 | 1127 | 2253 | 111.1 | 38 |
| 27 | 1170 | 2339 | 109.2 | 38 |
| 28 | 1213 | 2425 | 116.3 | 38 |
| 29 | 1256 | 2511 | 119.2 | 38 |
| 30 | 1299 | 2597 | 116.2 | 38 |
| 31 | 1342 | 2683 | 130.0 | 38 |
| 32 | 1385 | 2769 | 130.6 | 38 |
| 33 | 1428 | 2855 | 131.6 | 38 |
| 34 | 1471 | 2941 | 134.0 | 38 |
| 35 | 1514 | 3027 | 138.2 | 38 |
| 36 | 1557 | 3113 | 131.4 | 38 |
| 37 | 1600 | 3199 | 142.9 | 38 |
| 38 | 1643 | 3285 | 135.6 | 38 |
| 39 | 1686 | 3371 | 152.2 | 38 |
| 40 | 1729 | 3457 | 151.7 | 38 |
| 41 | 1772 | 3543 | 146.9 | 38 |
| 42 | 1815 | 3629 | 164.5 | 38 |
| 43 | 1858 | 3715 | 164.1 | 38 |
| 44 | 1901 | 3801 | 166.1 | 38 |
| 45 | 1944 | 3887 | 167.4 | 38 |
| 46 | 1987 | 3973 | 168.7 | 38 |

</details>

## v1.7.0

![Heap, active context and V8 collections for v1.7.0](images/20261204T025827Z-tool-results-auto-compaction-gc-trace/v1.7.0.svg)

<details>
<summary>V8 collection details</summary>

**Major collections**

| End (ms after ready) | Next checkpoint turn | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
| ---: | ---: | ---: | --- | ---: | ---: |
| 197.81 | 171 | 2.08 | finalize incremental marking via task | 58.2 | 45.6 |
| 1417.50 | 997 | 1.41 | finalize incremental marking via task | 70.1 | 44.0 |
| 2125.39 | 1307 | 1.93 | finalize incremental marking via task | 60.7 | 50.6 |
| 2907.37 | 1603 | 1.55 | finalize incremental marking via task | 74.1 | 52.6 |
| 3916.15 | 1917 | 1.75 | finalize incremental marking via task | 69.8 | 52.9 |
| 5041.03 | 2217 | 1.82 | finalize incremental marking via task | 69.3 | 53.8 |
| 6258.26 | 2497 | 1.95 | finalize incremental marking via task | 68.5 | 53.6 |
| 7486.74 | 2747 | 1.74 | finalize incremental marking via task | 68.7 | 55.4 |
| 8884.63 | 3001 | 1.65 | finalize incremental marking via task | 66.7 | 53.6 |
| 10342.23 | 3239 | 1.49 | finalize incremental marking via stack guard | 63.1 | 53.3 |
| 11633.80 | 3447 | 1.49 | finalize incremental marking via task | 63.4 | 55.1 |
| 12825.25 | 3623 | 1.84 | finalize incremental marking via task | 71.4 | 61.0 |
| 13937.77 | 3774 | 2.08 | finalize incremental marking via stack guard | 75.6 | 60.4 |
| 15184.08 | 3937 | 1.78 | finalize incremental marking via task | 72.1 | 59.0 |

**Minor collections by reported reason**

| Reason | Count |
| --- | ---: |
| allocation failure | 879 |
| task | 388 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 52 | 103 | 48.0 | 38 |
| 2 | 95 | 189 | 55.2 | 38 |
| 3 | 138 | 275 | 51.8 | 38 |
| 4 | 181 | 361 | 54.2 | 38 |
| 5 | 224 | 447 | 56.9 | 38 |
| 6 | 267 | 533 | 65.6 | 38 |
| 7 | 310 | 619 | 67.9 | 38 |
| 8 | 353 | 705 | 64.8 | 38 |
| 9 | 396 | 791 | 67.1 | 38 |
| 10 | 439 | 877 | 75.5 | 38 |
| 11 | 482 | 963 | 68.6 | 38 |
| 12 | 525 | 1049 | 60.0 | 38 |
| 13 | 568 | 1135 | 54.4 | 38 |
| 14 | 611 | 1221 | 56.8 | 38 |
| 15 | 654 | 1307 | 57.1 | 38 |
| 16 | 697 | 1393 | 68.2 | 38 |
| 17 | 740 | 1479 | 63.2 | 38 |
| 18 | 783 | 1565 | 60.3 | 38 |
| 19 | 826 | 1651 | 56.5 | 38 |
| 20 | 869 | 1737 | 58.8 | 38 |
| 21 | 912 | 1823 | 66.4 | 38 |
| 22 | 955 | 1909 | 73.0 | 38 |
| 23 | 998 | 1995 | 63.2 | 38 |
| 24 | 1041 | 2081 | 66.6 | 38 |
| 25 | 1084 | 2167 | 68.9 | 38 |
| 26 | 1127 | 2253 | 68.9 | 38 |
| 27 | 1170 | 2339 | 70.0 | 38 |
| 28 | 1213 | 2425 | 72.7 | 38 |
| 29 | 1256 | 2511 | 62.1 | 38 |
| 30 | 1299 | 2597 | 73.3 | 38 |
| 31 | 1342 | 2683 | 72.6 | 38 |
| 32 | 1385 | 2769 | 69.1 | 38 |
| 33 | 1428 | 2855 | 70.3 | 38 |
| 34 | 1471 | 2941 | 73.0 | 38 |
| 35 | 1514 | 3027 | 63.8 | 38 |
| 36 | 1557 | 3113 | 66.5 | 38 |
| 37 | 1600 | 3199 | 61.2 | 38 |
| 38 | 1643 | 3285 | 66.5 | 38 |
| 39 | 1686 | 3371 | 65.2 | 38 |
| 40 | 1729 | 3457 | 64.3 | 38 |
| 41 | 1772 | 3543 | 61.0 | 38 |
| 42 | 1815 | 3629 | 66.7 | 38 |
| 43 | 1858 | 3715 | 67.8 | 38 |
| 44 | 1901 | 3801 | 69.2 | 38 |
| 45 | 1944 | 3887 | 71.4 | 38 |
| 46 | 1987 | 3973 | 63.1 | 38 |

</details>

## v1.8.0

![Heap, active context and V8 collections for v1.8.0](images/20261204T025827Z-tool-results-auto-compaction-gc-trace/v1.8.0.svg)

<details>
<summary>V8 collection details</summary>

**Major collections**

| End (ms after ready) | Next checkpoint turn | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
| ---: | ---: | ---: | --- | ---: | ---: |
| 224.64 | 197 | 2.00 | finalize incremental marking via task | 61.6 | 43.0 |
| 3038.27 | 1603 | 1.40 | finalize incremental marking via task | 82.3 | 47.1 |
| 4253.89 | 1977 | 1.64 | finalize incremental marking via task | 56.9 | 47.7 |
| 5368.17 | 2271 | 1.41 | finalize incremental marking via task | 58.6 | 51.5 |
| 6533.23 | 2543 | 1.66 | finalize incremental marking via task | 68.2 | 56.9 |
| 7667.08 | 2777 | 1.91 | finalize incremental marking via task | 71.9 | 55.7 |
| 8847.24 | 2999 | 2.55 | finalize incremental marking via stack guard | 78.8 | 63.3 |
| 10136.38 | 3225 | 1.90 | finalize incremental marking via task | 80.1 | 59.3 |
| 11588.89 | 3457 | 2.22 | finalize incremental marking via task | 81.5 | 65.3 |
| 12824.96 | 3636 | 2.37 | finalize incremental marking via stack guard | 83.3 | 63.0 |
| 14107.39 | 3813 | 1.55 | finalize incremental marking via task | 71.4 | 55.9 |
| 15502.27 | 3997 | 1.73 | finalize incremental marking via task | 66.4 | 58.5 |

**Minor collections by reported reason**

| Reason | Count |
| --- | ---: |
| allocation failure | 888 |
| task | 387 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 52 | 103 | 48.5 | 38 |
| 2 | 95 | 189 | 53.5 | 38 |
| 3 | 138 | 275 | 53.0 | 38 |
| 4 | 181 | 361 | 55.7 | 38 |
| 5 | 224 | 447 | 64.1 | 38 |
| 6 | 267 | 533 | 62.8 | 38 |
| 7 | 310 | 619 | 65.2 | 38 |
| 8 | 353 | 705 | 61.5 | 38 |
| 9 | 396 | 791 | 70.1 | 38 |
| 10 | 439 | 877 | 63.4 | 38 |
| 11 | 482 | 963 | 71.9 | 38 |
| 12 | 525 | 1049 | 72.4 | 38 |
| 13 | 568 | 1135 | 83.0 | 38 |
| 14 | 611 | 1221 | 78.0 | 38 |
| 15 | 654 | 1307 | 88.0 | 38 |
| 16 | 697 | 1393 | 82.7 | 38 |
| 17 | 740 | 1479 | 79.3 | 38 |
| 18 | 783 | 1565 | 82.0 | 38 |
| 19 | 826 | 1651 | 51.0 | 38 |
| 20 | 869 | 1737 | 58.6 | 38 |
| 21 | 912 | 1823 | 65.2 | 38 |
| 22 | 955 | 1909 | 57.7 | 38 |
| 23 | 998 | 1995 | 56.6 | 38 |
| 24 | 1041 | 2081 | 60.0 | 38 |
| 25 | 1084 | 2167 | 62.2 | 38 |
| 26 | 1127 | 2253 | 59.8 | 38 |
| 27 | 1170 | 2339 | 55.9 | 38 |
| 28 | 1213 | 2425 | 64.6 | 38 |
| 29 | 1256 | 2511 | 60.9 | 38 |
| 30 | 1299 | 2597 | 64.3 | 38 |
| 31 | 1342 | 2683 | 64.2 | 38 |
| 32 | 1385 | 2769 | 79.4 | 38 |
| 33 | 1428 | 2855 | 70.5 | 38 |
| 34 | 1471 | 2941 | 73.7 | 38 |
| 35 | 1514 | 3027 | 64.8 | 38 |
| 36 | 1557 | 3113 | 78.5 | 38 |
| 37 | 1600 | 3199 | 71.8 | 38 |
| 38 | 1643 | 3285 | 72.9 | 38 |
| 39 | 1686 | 3371 | 73.4 | 38 |
| 40 | 1729 | 3457 | 80.4 | 38 |
| 41 | 1772 | 3543 | 76.0 | 38 |
| 42 | 1815 | 3629 | 81.2 | 38 |
| 43 | 1858 | 3715 | 80.2 | 38 |
| 44 | 1901 | 3801 | 75.9 | 38 |
| 45 | 1944 | 3887 | 64.8 | 38 |
| 46 | 1987 | 3973 | 70.3 | 38 |

</details>
