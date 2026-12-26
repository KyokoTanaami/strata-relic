# Filled long-context recall (128K to 512K)

Each tier ran in a fresh process with a distinct set of technical excerpts and two random 12-character passcodes hidden at ~25% and ~75% depth. Zero prompt tokens were reused and zero suffix-copy matches were selected. Greedy generation decoded up to 256 tokens per tier.

| Window | Real input tokens | RAM heads | Prefill tok/s | Prefill sec | Decode tok/s | Exact passcodes | Output |
|---|---:|---:|---:|---:|---:|---|---|
| 128K | 127,990 | 6 | 1,812.12 | 70.63 | **99.48** | `4NNX98ENUQ5U` / `CE11U6ZXEVYW` | [answer_128k.txt](answer_128k.txt) |
| 256K | 255,993 | 5 | 1,654.33 | 154.74 | **91.66** | `P9F7YAAD1LGK` / `55YGOPJCN5OY` | [answer_256k.txt](answer_256k.txt) |
| **512K** | **511,995** | 3 | **1,403.88** | 364.70 | **78.43** | `71WG9INTFNF3` / `L5S15CVFZQY8` | [answer_512k.txt](answer_512k.txt) |

At `512K` (5,137 unique paragraphs), peak VRAM was `11.52 GiB` (`343.7 MiB` free margin), peak system RAM was `20.75 GiB`, GPU KV hit rate was `76.59%`, and 20,480 KV cells stayed GPU-resident alongside a `2,880 MiB` host Q4_0 KV store (`720 MiB` per 128K tokens). All three completed tiers recorded zero VRAM spills and zero CUDA errors.

On this 24 GB RAM PC, `768K` hit Windows pinned-memory limits at startup and `1M` exceeded available RAM headroom.
