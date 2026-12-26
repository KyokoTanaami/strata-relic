# Five configurations on the same 32K workload

Each run executed an 8-token warmup and 16 scored requests on the exact same PC (RTX 3060 12 GB, Ryzen 5 3600, 24 GB DDR4), seed `73140`, 32,768-token window, SC117 `GSQ-RCO IQ3_XXS` trunk, and identical request stream across four sampling modes (code, prose, research, and copy).

| Configuration | Pooled tok/s | All non-copy tok/s | Code/Prose/Research tok/s | Scored tokens |
|---|---:|---:|---:|---:|
| Stock Strata (no drafting) | 79.39 | 77.12 | 77.10 | 7,168 |
| Custom build (no drafting) | **86.55** | **86.52** | **87.52** | 7,168 |
| Stock Strata + RadixArk | 102.34 | 88.69 | 87.56 | 7,168 |
| Stock Strata + Dari (matched config) | 114.59 | 105.76 | 106.59 | 7,163 |
| Custom build + Dari (`0.1.83`) | 157.96 | 132.27 | 125.53 | 7,168 |
| **Patched `v0.2.37` + Dari (this repo)** | **160.83** | **134.55** | **127.45** | **7,168** |

- **Baseline:** Clean upstream [Strata v0.2.37](https://github.com/Niko1221/Strata/tree/7c98495a367b22cd968bb46f0a474058dbaf377b). Default stock runs used INT8 KV, 4,096 prefill, 960 MiB reserve, and RadixArk at 0.35 (Q4_0 selector). Both plain runs verified zero proposals and zero acceptances.
- **Matched-drafter control:** Both Dari runs used zero CUDA errors, confidence `0.45`, direct C: SSD Q5_1 Engram, 2,048 prefill, and 16K resident Q4_0 KV; the custom builds also kept trigram Engram heads in RAM. Stock + Dari finished naturally 5 tokens early on one prose prompt.
- **Exact speedups (patched `v0.2.37` vs stock `v0.2.37`):** **+57.2%** pooled vs default stock + RadixArk (`160.83` vs `102.34`), **+40.4%** vs matched-config stock + Dari (`160.83` vs `114.59`), **+51.7%** ex-copy vs stock RadixArk, and **+13.5%** without drafting on code/prose/research.

Raw data: [metrics.csv](metrics.csv) | [comparison.json](comparison.json)
