# Custom Strata + Dari BF16 vs published results

**HumanEval and Betelgeuse**

| System | Observed |
|---|---|
| GPU | NVIDIA GeForce RTX 3060 |
| CPU and RAM | AMD Ryzen 5 3600 / 24 GB DDR4 |
| Engine | Custom Strata, Dari BF16 at 0.45, Q4_0 KV, 32768 context |
| GPU expert slots | 6605 (automatic) |
| Free VRAM at load | 595 MiB |
| Peak sampled GPU temperature | 76 C across 591 output samples |
| Resident KV / VRAM reserve | 16384 tokens / 384 MiB |
| Completed requests | 206/206 |
| Reused prompt tokens | 0 |
| GPU errors / driver resets | 0 / 0 |
| Shutdown | clean |

## HumanEval | output tokens per second

| Run | Mean | Pooled | Peak | Separate PP2048 | Passed |
|---|---:|---:|---:|---:|---:|
| Custom Strata + Dari BF16 (164 tasks) | 336.86 | 336.29 | 466.40 | 2,378.40 | 146/164 (89.02%) |
| qwen4_fast RTX 3060 | 177.9 | ~176.05 | 203.1 | 811 | 150/164 |
| qwen4_fast RTX 5070 | 220.8 | ~216.36 | 274.2 | 1,219 | 152/164 |
| qwen4_fast RTX 4070 Ti | 284.7 | ~279.31 | 352.2 | 1,072 | 149/164 |
| qwen4_fast RTX 3080 Ti | 306.9 | ~294.72 | 364.1 | 1,421 | 150/164 |

HumanEval prefill across the actual tasks averaged 765.70 tok/s and pooled at 782.62 tok/s.
Published pooled rates are estimates reconstructed from each task’s rounded speed and token count. PP2048 is a separate prefill probe.

| Custom Strata + Dari BF16 compared with | Mean speed change | Faster tasks | More tasks passed |
|---|---:|---:|---:|
| RTX 3060 | +89.35% | 163/164 | -4 |
| RTX 5070 | +52.56% | 159/164 | -6 |
| RTX 4070 Ti | +18.32% | 134/164 | -3 |
| RTX 3080 Ti | +9.76% | 112/164 | -4 |

**HumanEval pass@1** 146/164 (89.02%). One completion per task. Grading ran after shutdown; timeouts and restricted operations count as unsuccessful.

## Betelgeuse | GSQ comparison in tokens per second

| Workload | Local mean | Local pooled | Local peak | Published mean | Published peak or single | Mean change | Peak change |
|---|---:|---:|---:|---:|---:|---:|---:|
| Prose 1024 / 128 | 353.50 | 338.95 | 416.10 | 146.20 | 149.08 | +141.79% | +179.11% |
| Quicksort 230 / 128 | 337.87 | 319.57 | 413.70 | 188.96 | 195.33 | +78.81% | +111.80% |
| 16,384 prefill | 2,185.85 | 2,185.83 | 2,186.00 | 2,316.85 | 2,325.30 | -5.65% | -5.99% |
| 8,000 / 96 (published 512K profile) | 357.30 | 357.28 | 357.30 | - | 128.90 | - | +177.19% |

## Supplemental workloads | tokens per second

| Prompt | Runs | Mean decode | Pooled decode | Peak decode | Mean prefill | Pooled prefill |
|---|---:|---:|---:|---:|---:|---:|
| q2_chat | 3 | 127.03 | 127.00 | 130.80 | 353.80 | 353.66 |
| q2_coding | 3 | 142.07 | 141.93 | 145.30 | 317.40 | 300.00 |
| q2_reasoning | 3 | 144.93 | 144.19 | 156.00 | 285.40 | 281.92 |
| q2_agent | 3 | 125.27 | 125.09 | 129.90 | 288.23 | 284.36 |
| held_chat | 3 | 130.23 | 129.74 | 138.70 | 396.47 | 396.43 |
| held_coding | 3 | 146.60 | 145.65 | 163.30 | 318.73 | 314.37 |
| held_reasoning | 3 | 156.90 | 156.86 | 161.50 | 301.43 | 298.13 |
| held_agent | 3 | 138.23 | 137.72 | 150.20 | 310.33 | 308.48 |
| gsq_4k | 2 | 374.90 | 373.18 | 400.30 | 2,209.55 | 2,209.58 |
| library_16k | 2 | 61.95 | 61.54 | 67.10 | 2,228.25 | 2,228.22 |
| library_8k | 1 | 449.00 | 448.97 | 449.00 | 2,260.80 | 2,260.80 |

## How to read the comparison

- Decode uses Strata’s native generated tokens and decode time. HTTP and prefill are excluded. Betelgeuse reads the same API timing field. qwen4_fast counts its first token in prefill, then times the remaining tokens.
- The mean weights each request equally. Pooled speed divides total native tokens by total server milliseconds and multiplies by 1,000. Peak is the fastest single request. Warmups are excluded.
- One fresh server serves all requests. Temperature 0, top_k 1, seed 42, thinking off, checkpoint writes off. Both the response and engine history must show zero prompt reuse.
- The eight Q2 and held-out prompts are separate from the GSQ headline tests. The library probes use 16,384 / 1 and 8,192 / 256. GSQ uses the authors’ technical sections and quicksort inputs. The 8K limit follows the published 96-token result.
- Custom Strata + Dari BF16 uses a 32,768-token context, 16,384 resident KV tokens, automatic expert sizing and a 384 MiB reserve. Published results include different hardware, cache sizes, PLE and KV formats, shorter contexts and server restarts.
- HumanEval uses the qwen4_fast non-thinking template, assistant Python fence and 512-token cap. PP2048 uses a reconstructed repeated storage sentence with matching reference continuation IDs at 2K and 8K. The reference uses NOSPEC. Treat this probe as approximate.
- GPU samples are taken during streamed output. Peaks between samples and during silent prefill may be missed. Grading uses restricted Python subprocesses with a five-second limit.

Sources include [HumanEval](https://github.com/openai/human-eval), [qwen4_fast protocol](https://github.com/chenwainuo/qwen4_fast/blob/main/tools/eval_accuracy.py), [per-GPU logs](https://github.com/chenwainuo/qwen4_fast/tree/main/benchmarks/multi_gpu), [Betelgeuse Q2](https://github.com/Betelgeuse-AI/Betelgeuse/blob/main/research/qwen4/bench_q2.py), [GSQ driver](https://github.com/Betelgeuse-AI/Betelgeuse/blob/main/tests/release-qualification/repro-gsq.py), [GSQ results](https://github.com/Betelgeuse-AI/Betelgeuse/blob/main/research/qwen4/q3.21-gsq-optimisation.md) and [8K results](https://github.com/Betelgeuse-AI/Betelgeuse/blob/main/research/qwen4/q3.20-gsq-rco-peak.md).
