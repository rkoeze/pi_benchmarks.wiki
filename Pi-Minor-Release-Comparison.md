# Heap usage reports

For latency and throughput on the same workload without heap profiling, see the [RPC timing comparison](https://github.com/rkoeze/pi_benchmarks/wiki/Pi-RPC-Timing-Comparison).

Pi v1.3.0–v1.7.0 · 2026-12-02 (UTC) · Node v22.23.2, macOS 26.6.2 arm64

Each release ran 2,000 prompts, 4,000 model turns, and 2,000 synthetic 8 KiB tool results with the faux provider. Each run recorded V8 GC events and heap samples in the same process without forcing garbage collection.

| Pi | Revision | Sampled peak (MiB) | Finish (MiB) | Pi compactions | Minor GCs | Major GCs |
|---|---|---:|---:|---:|---:|---:|
| [v1.3.0](#v130) | [`71023aec1`](https://github.com/earendil-works/pi/tree/71023aec1546d6d677a65669c5665c0927ce0dd0) | 170.5 | 81.6 | 46 | 1,270 | 2 |
| [v1.4.0](#v140) | [`4a080252f`](https://github.com/earendil-works/pi/tree/4a080252f06caf63a525d7873c5d94d3c23887e0) | 180.6 | 72.5 | 46 | 1,269 | 2 |
| [v1.5.0](#v150) | [`f9a263655`](https://github.com/earendil-works/pi/tree/f9a26365568127461c47a07a37dcb42c140a3ac5) | 179.3 | 73.6 | 46 | 1,272 | 2 |
| [v1.6.0](#v160) | [`faac58588`](https://github.com/earendil-works/pi/tree/faac585884ae2c013a6b1400f3e9e77f10b34bac) | 174.9 | 79.1 | 46 | 1,272 | 2 |
| [v1.7.0](#v170) | [`fb0fe8235`](https://github.com/earendil-works/pi/tree/fb0fe823539f6d04850f6e34748c01f01f212e1f) | 184.1 | 173.6 | 46 | 1,272 | 1 |

This is one traced run per release. Heap figures are sampled JavaScript heap used, not peak RSS or post-GC retained memory. Active context counts messages visible to the model, not the full in-memory transcript. Dashed amber lines mark Pi context compaction; purple markers show major GC, and purple bars count minor GC by turn interval.

GC counts cover complete events on Pi's JavaScript main thread between ready and finish. A collection is placed at the next heap checkpoint. The tables report the recorded event duration, not background work. Tracing can shift GC timing.

## v1.3.0

![Heap usage, active context, and V8 collections by model turn on Pi v1.3.0](images/20261202T040226Z-tool-results-auto-compaction-gc-trace/v1.3.0.svg)

<details>
<summary>V8 garbage collection details</summary>

**Major collections**

| End (ms after ready) | Turn at next checkpoint | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
|---:|---:|---:|---|---:|---:|
| 203.31 | 183 | 1.57 | finalize incremental marking via task | 58.2 | 42.3 |
| 14309.48 | 3852 | 3.38 | finalize incremental marking via stack guard | 171.8 | 69.3 |

**Minor collections by reported reason**

| Reported reason | Collections |
|---|---:|
| allocation failure | 898 |
| task | 372 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 57.8 | 38 |
| 2 | 95 | 189 | 57.5 | 38 |
| 3 | 138 | 275 | 52.5 | 38 |
| 4 | 181 | 361 | 55.3 | 38 |
| 5 | 224 | 447 | 63.5 | 38 |
| 6 | 267 | 533 | 56.6 | 38 |
| 7 | 310 | 619 | 59.1 | 38 |
| 8 | 353 | 705 | 70.2 | 38 |
| 9 | 396 | 791 | 72.5 | 38 |
| 10 | 439 | 877 | 65.6 | 38 |
| 11 | 482 | 963 | 74.2 | 38 |
| 12 | 525 | 1049 | 71.8 | 38 |
| 13 | 568 | 1135 | 74.2 | 38 |
| 14 | 611 | 1221 | 76.4 | 38 |
| 15 | 654 | 1307 | 87.0 | 38 |
| 16 | 697 | 1393 | 81.8 | 38 |
| 17 | 740 | 1479 | 78.8 | 38 |
| 18 | 783 | 1565 | 91.1 | 38 |
| 19 | 826 | 1651 | 93.3 | 38 |
| 20 | 869 | 1737 | 95.7 | 38 |
| 21 | 912 | 1823 | 88.4 | 38 |
| 22 | 955 | 1909 | 96.0 | 38 |
| 23 | 998 | 1995 | 102.6 | 38 |
| 24 | 1041 | 2081 | 101.9 | 38 |
| 25 | 1084 | 2167 | 104.1 | 38 |
| 26 | 1127 | 2253 | 101.4 | 38 |
| 27 | 1170 | 2339 | 101.9 | 38 |
| 28 | 1213 | 2425 | 111.0 | 38 |
| 29 | 1256 | 2511 | 117.1 | 38 |
| 30 | 1299 | 2597 | 110.7 | 38 |
| 31 | 1342 | 2683 | 127.2 | 38 |
| 32 | 1385 | 2769 | 122.9 | 38 |
| 33 | 1428 | 2855 | 123.5 | 38 |
| 34 | 1471 | 2941 | 129.3 | 38 |
| 35 | 1514 | 3027 | 134.1 | 38 |
| 36 | 1557 | 3113 | 137.5 | 38 |
| 37 | 1600 | 3199 | 141.1 | 38 |
| 38 | 1643 | 3285 | 136.2 | 38 |
| 39 | 1686 | 3371 | 146.3 | 38 |
| 40 | 1729 | 3457 | 148.5 | 38 |
| 41 | 1772 | 3543 | 156.6 | 38 |
| 42 | 1815 | 3629 | 151.5 | 38 |
| 43 | 1858 | 3715 | 154.0 | 38 |
| 44 | 1901 | 3801 | 166.8 | 38 |
| 45 | 1944 | 3887 | 82.4 | 38 |
| 46 | 1987 | 3973 | 83.4 | 38 |

</details>

## v1.4.0

![Heap usage, active context, and V8 collections by model turn on Pi v1.4.0](images/20261202T040226Z-tool-results-auto-compaction-gc-trace/v1.4.0.svg)

<details>
<summary>V8 garbage collection details</summary>

**Major collections**

| End (ms after ready) | Turn at next checkpoint | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
|---:|---:|---:|---|---:|---:|
| 114.73 | 103 | 1.59 | finalize incremental marking via task | 54.8 | 41.3 |
| 14427.23 | 3872 | 3.03 | finalize incremental marking via stack guard | 172.2 | 62.8 |

**Minor collections by reported reason**

| Reported reason | Collections |
|---|---:|
| allocation failure | 920 |
| task | 349 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 44.1 | 38 |
| 2 | 95 | 189 | 48.6 | 38 |
| 3 | 138 | 275 | 60.6 | 38 |
| 4 | 181 | 361 | 61.9 | 38 |
| 5 | 224 | 447 | 65.6 | 38 |
| 6 | 267 | 533 | 58.7 | 38 |
| 7 | 310 | 619 | 61.2 | 38 |
| 8 | 353 | 705 | 72.3 | 38 |
| 9 | 396 | 791 | 74.8 | 38 |
| 10 | 439 | 877 | 67.7 | 38 |
| 11 | 482 | 963 | 76.3 | 38 |
| 12 | 525 | 1049 | 73.9 | 38 |
| 13 | 568 | 1135 | 76.3 | 38 |
| 14 | 611 | 1221 | 78.5 | 38 |
| 15 | 654 | 1307 | 81.2 | 38 |
| 16 | 697 | 1393 | 91.5 | 38 |
| 17 | 740 | 1479 | 86.7 | 38 |
| 18 | 783 | 1565 | 83.7 | 38 |
| 19 | 826 | 1651 | 85.9 | 38 |
| 20 | 869 | 1737 | 88.3 | 38 |
| 21 | 912 | 1823 | 90.5 | 38 |
| 22 | 955 | 1909 | 98.1 | 38 |
| 23 | 998 | 1995 | 104.8 | 38 |
| 24 | 1041 | 2081 | 104.0 | 38 |
| 25 | 1084 | 2167 | 106.2 | 38 |
| 26 | 1127 | 2253 | 103.7 | 38 |
| 27 | 1170 | 2339 | 104.0 | 38 |
| 28 | 1213 | 2425 | 112.9 | 38 |
| 29 | 1256 | 2511 | 119.0 | 38 |
| 30 | 1299 | 2597 | 112.4 | 38 |
| 31 | 1342 | 2683 | 123.9 | 38 |
| 32 | 1385 | 2769 | 121.1 | 38 |
| 33 | 1428 | 2855 | 119.0 | 38 |
| 34 | 1471 | 2941 | 135.1 | 38 |
| 35 | 1514 | 3027 | 136.4 | 38 |
| 36 | 1557 | 3113 | 139.1 | 38 |
| 37 | 1600 | 3199 | 132.0 | 38 |
| 38 | 1643 | 3285 | 146.2 | 38 |
| 39 | 1686 | 3371 | 143.1 | 38 |
| 40 | 1729 | 3457 | 155.2 | 38 |
| 41 | 1772 | 3543 | 148.9 | 38 |
| 42 | 1815 | 3629 | 164.5 | 38 |
| 43 | 1858 | 3715 | 163.1 | 38 |
| 44 | 1901 | 3801 | 162.0 | 38 |
| 45 | 1944 | 3887 | 71.8 | 38 |
| 46 | 1987 | 3973 | 74.6 | 38 |

</details>

## v1.5.0

![Heap usage, active context, and V8 collections by model turn on Pi v1.5.0](images/20261202T040226Z-tool-results-auto-compaction-gc-trace/v1.5.0.svg)

<details>
<summary>V8 garbage collection details</summary>

**Major collections**

| End (ms after ready) | Turn at next checkpoint | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
|---:|---:|---:|---|---:|---:|
| 141.63 | 127 | 1.56 | finalize incremental marking via task | 53.3 | 41.2 |
| 14467.60 | 3885 | 2.89 | finalize incremental marking via stack guard | 170.6 | 62.0 |

**Minor collections by reported reason**

| Reported reason | Collections |
|---|---:|
| allocation failure | 916 |
| task | 356 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 56.9 | 38 |
| 2 | 95 | 189 | 46.2 | 38 |
| 3 | 138 | 275 | 59.2 | 38 |
| 4 | 181 | 361 | 60.4 | 38 |
| 5 | 224 | 447 | 64.2 | 38 |
| 6 | 267 | 533 | 57.5 | 38 |
| 7 | 310 | 619 | 59.8 | 38 |
| 8 | 353 | 705 | 70.9 | 38 |
| 9 | 396 | 791 | 73.2 | 38 |
| 10 | 439 | 877 | 66.3 | 38 |
| 11 | 482 | 963 | 74.8 | 38 |
| 12 | 525 | 1049 | 80.5 | 38 |
| 13 | 568 | 1135 | 74.9 | 38 |
| 14 | 611 | 1221 | 77.1 | 38 |
| 15 | 654 | 1307 | 87.7 | 38 |
| 16 | 697 | 1393 | 82.5 | 38 |
| 17 | 740 | 1479 | 79.5 | 38 |
| 18 | 783 | 1565 | 91.8 | 38 |
| 19 | 826 | 1651 | 94.1 | 38 |
| 20 | 869 | 1737 | 96.4 | 38 |
| 21 | 912 | 1823 | 89.1 | 38 |
| 22 | 955 | 1909 | 96.7 | 38 |
| 23 | 998 | 1995 | 93.6 | 38 |
| 24 | 1041 | 2081 | 96.5 | 38 |
| 25 | 1084 | 2167 | 98.8 | 38 |
| 26 | 1127 | 2253 | 109.0 | 38 |
| 27 | 1170 | 2339 | 106.1 | 38 |
| 28 | 1213 | 2425 | 111.6 | 38 |
| 29 | 1256 | 2511 | 117.4 | 38 |
| 30 | 1299 | 2597 | 114.5 | 38 |
| 31 | 1342 | 2683 | 128.5 | 38 |
| 32 | 1385 | 2769 | 130.0 | 38 |
| 33 | 1428 | 2855 | 130.1 | 38 |
| 34 | 1471 | 2941 | 132.7 | 38 |
| 35 | 1514 | 3027 | 136.1 | 38 |
| 36 | 1557 | 3113 | 130.4 | 38 |
| 37 | 1600 | 3199 | 137.1 | 38 |
| 38 | 1643 | 3285 | 145.1 | 38 |
| 39 | 1686 | 3371 | 142.5 | 38 |
| 40 | 1729 | 3457 | 155.2 | 38 |
| 41 | 1772 | 3543 | 149.7 | 38 |
| 42 | 1815 | 3629 | 165.4 | 38 |
| 43 | 1858 | 3715 | 161.1 | 38 |
| 44 | 1901 | 3801 | 162.6 | 38 |
| 45 | 1944 | 3887 | 73.5 | 38 |
| 46 | 1987 | 3973 | 75.3 | 38 |

</details>

## v1.6.0

![Heap usage, active context, and V8 collections by model turn on Pi v1.6.0](images/20261202T040226Z-tool-results-auto-compaction-gc-trace/v1.6.0.svg)

<details>
<summary>V8 garbage collection details</summary>

**Major collections**

| End (ms after ready) | Turn at next checkpoint | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
|---:|---:|---:|---|---:|---:|
| 129.04 | 111 | 1.93 | finalize incremental marking via task | 54.5 | 40.1 |
| 15063.98 | 3933 | 3.27 | finalize incremental marking via task | 176.3 | 70.7 |

**Minor collections by reported reason**

| Reported reason | Collections |
|---|---:|
| allocation failure | 892 |
| task | 380 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 47.2 | 38 |
| 2 | 95 | 189 | 50.2 | 38 |
| 3 | 138 | 275 | 48.3 | 38 |
| 4 | 181 | 361 | 50.8 | 38 |
| 5 | 224 | 447 | 53.4 | 38 |
| 6 | 267 | 533 | 62.1 | 38 |
| 7 | 310 | 619 | 64.4 | 38 |
| 8 | 353 | 705 | 61.3 | 38 |
| 9 | 396 | 791 | 63.5 | 38 |
| 10 | 439 | 877 | 72.0 | 38 |
| 11 | 482 | 963 | 65.0 | 38 |
| 12 | 525 | 1049 | 80.0 | 38 |
| 13 | 568 | 1135 | 74.4 | 38 |
| 14 | 611 | 1221 | 84.7 | 38 |
| 15 | 654 | 1307 | 79.1 | 38 |
| 16 | 697 | 1393 | 89.9 | 38 |
| 17 | 740 | 1479 | 84.8 | 38 |
| 18 | 783 | 1565 | 81.9 | 38 |
| 19 | 826 | 1651 | 89.4 | 38 |
| 20 | 869 | 1737 | 95.9 | 38 |
| 21 | 912 | 1823 | 88.6 | 38 |
| 22 | 955 | 1909 | 96.2 | 38 |
| 23 | 998 | 1995 | 102.9 | 38 |
| 24 | 1041 | 2081 | 102.1 | 38 |
| 25 | 1084 | 2167 | 104.3 | 38 |
| 26 | 1127 | 2253 | 102.1 | 38 |
| 27 | 1170 | 2339 | 102.3 | 38 |
| 28 | 1213 | 2425 | 111.1 | 38 |
| 29 | 1256 | 2511 | 117.2 | 38 |
| 30 | 1299 | 2597 | 111.0 | 38 |
| 31 | 1342 | 2683 | 124.6 | 38 |
| 32 | 1385 | 2769 | 126.2 | 38 |
| 33 | 1428 | 2855 | 129.1 | 38 |
| 34 | 1471 | 2941 | 131.6 | 38 |
| 35 | 1514 | 3027 | 135.3 | 38 |
| 36 | 1557 | 3113 | 129.4 | 38 |
| 37 | 1600 | 3199 | 135.8 | 38 |
| 38 | 1643 | 3285 | 143.8 | 38 |
| 39 | 1686 | 3371 | 142.3 | 38 |
| 40 | 1729 | 3457 | 149.7 | 38 |
| 41 | 1772 | 3543 | 144.3 | 38 |
| 42 | 1815 | 3629 | 157.9 | 38 |
| 43 | 1858 | 3715 | 156.0 | 38 |
| 44 | 1901 | 3801 | 157.1 | 38 |
| 45 | 1944 | 3887 | 172.2 | 38 |
| 46 | 1987 | 3973 | 78.2 | 38 |

</details>

## v1.7.0

![Heap usage, active context, and V8 collections by model turn on Pi v1.7.0](images/20261202T040226Z-tool-results-auto-compaction-gc-trace/v1.7.0.svg)

<details>
<summary>V8 garbage collection details</summary>

**Major collections**

| End (ms after ready) | Turn at next checkpoint | Duration (ms) | Reported reason | Heap before (MiB) | Heap after (MiB) |
|---:|---:|---:|---|---:|---:|
| 182.98 | 165 | 1.49 | finalize incremental marking via task | 60.8 | 42.4 |

**Minor collections by reported reason**

| Reported reason | Collections |
|---|---:|
| allocation failure | 907 |
| task | 365 |

</details>

<details>
<summary>Completed Pi compactions (46)</summary>

| Compaction | Prompt | Turn | Heap after (MiB) | Active messages after |
|---:|---:|---:|---:|---:|
| 1 | 52 | 103 | 47.9 | 38 |
| 2 | 95 | 189 | 48.1 | 38 |
| 3 | 138 | 275 | 59.3 | 38 |
| 4 | 181 | 361 | 60.5 | 38 |
| 5 | 224 | 447 | 64.1 | 38 |
| 6 | 267 | 533 | 57.3 | 38 |
| 7 | 310 | 619 | 59.8 | 38 |
| 8 | 353 | 705 | 70.9 | 38 |
| 9 | 396 | 791 | 64.0 | 38 |
| 10 | 439 | 877 | 72.5 | 38 |
| 11 | 482 | 963 | 65.6 | 38 |
| 12 | 525 | 1049 | 80.5 | 38 |
| 13 | 568 | 1135 | 74.9 | 38 |
| 14 | 611 | 1221 | 85.2 | 38 |
| 15 | 654 | 1307 | 79.8 | 38 |
| 16 | 697 | 1393 | 90.1 | 38 |
| 17 | 740 | 1479 | 85.3 | 38 |
| 18 | 783 | 1565 | 82.4 | 38 |
| 19 | 826 | 1651 | 84.7 | 38 |
| 20 | 869 | 1737 | 86.9 | 38 |
| 21 | 912 | 1823 | 94.5 | 38 |
| 22 | 955 | 1909 | 101.1 | 38 |
| 23 | 998 | 1995 | 93.6 | 38 |
| 24 | 1041 | 2081 | 96.5 | 38 |
| 25 | 1084 | 2167 | 98.8 | 38 |
| 26 | 1127 | 2253 | 109.0 | 38 |
| 27 | 1170 | 2339 | 107.5 | 38 |
| 28 | 1213 | 2425 | 111.4 | 38 |
| 29 | 1256 | 2511 | 117.4 | 38 |
| 30 | 1299 | 2597 | 111.5 | 38 |
| 31 | 1342 | 2683 | 125.2 | 38 |
| 32 | 1385 | 2769 | 126.9 | 38 |
| 33 | 1428 | 2855 | 130.1 | 38 |
| 34 | 1471 | 2941 | 132.7 | 38 |
| 35 | 1514 | 3027 | 136.8 | 38 |
| 36 | 1557 | 3113 | 130.3 | 38 |
| 37 | 1600 | 3199 | 142.0 | 38 |
| 38 | 1643 | 3285 | 134.9 | 38 |
| 39 | 1686 | 3371 | 152.3 | 38 |
| 40 | 1729 | 3457 | 151.8 | 38 |
| 41 | 1772 | 3543 | 146.9 | 38 |
| 42 | 1815 | 3629 | 160.4 | 38 |
| 43 | 1858 | 3715 | 158.7 | 38 |
| 44 | 1901 | 3801 | 160.5 | 38 |
| 45 | 1944 | 3887 | 172.7 | 38 |
| 46 | 1987 | 3973 | 175.1 | 38 |

</details>
