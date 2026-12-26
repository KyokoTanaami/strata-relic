# Local RTX 3060 drafter benchmarks

In the initial 4-task screen ([measurements.csv](measurements.csv)), Dari swept Inco AI 4/4, raising non-copy throughput from `113.93` to `136.81 tok/s` (**+20.1%**, `+18.4%` pooled).

In the 6-seed head-to-head shootout at confidence `0.45` (512 tokens each of code, prose, and research per seed; 18 distinct sequences and 9,216 scored tokens per drafter):

| Drafter | Code | Prose | Research | Pooled tok/s | Accepted/step | Offered/step | ms/step |
|---|---:|---:|---:|---:|---:|---:|---:|
| Dari BF16 | 135.94 | 119.37 | 125.32 | **126.51** | 1.227 | 2.449 | 17.60 |
| Stage 2 BF16 | 131.52 | 121.03 | 122.93 | 125.00 | **1.379** (+12.4%) | 2.946 (+20.3%) | 19.03 (+1.43 ms) |

Stage 2 accepted **+12.4% more drafts/step** (+6.84% tokens/step) and won 4/6 seeds, but offering +20.3% more guesses added `+1.43 ms/step` (`+8.13%`) of hybrid CPU verification overhead on the 6-core Ryzen 5 3600 (including a slow sixth seed), leaving Dari ahead by `1.19%` on 12 GB CPU offload. Full per-seed data: [paired_results.json](paired_results.json).
