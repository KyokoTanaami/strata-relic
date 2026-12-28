# Qwen4-35B-A3B on an RTX 3060

One Windows 11 session on a GeForce RTX 3060 12 GiB, Ryzen 5 3600, 24 GiB DDR4 and TEAM T253X2256G SATA SSD. The controlled comparison uses the same model files, direct SSD reads and zero resident Engram heads on all three engines. Each row comes from a new process. Only the control rows support a same-settings comparison.

## Matched 32K comparison

T1 is Tundra v0.1.0. S1 is Strata v0.2.44 with its official 0.1.94 Qwen4 engine. R0 is the published Relic patch on v0.2.37, engine 0.1.89, with zero RAM heads. R1 is the published best profile, which selects RAM heads automatically.

| Metric | T1 | S1 | R0 | R1 |
| --- | ---: | ---: | ---: | ---: |
| Scored tokens | 7044 | 7168 | 7164 | 7098 |
| Pooled tok/s | 119.79 | 117.29 | 158.01 | 163.37 |
| Excluding copy | 109.30 | 107.71 | 130.76 | 135.35 |
| Code | 125.75 | 110.89 | 150.54 | 158.68 |
| Prose | 97.18 | 98.11 | 119.15 | 121.70 |
| Research | 107.70 | 115.72 | 126.44 | 130.22 |
| Copy | 166.71 | 159.98 | 420.93 | 422.23 |
| Prefill tok/s | 1,055.03 | 1,152.44 | 1,171.51 | 1,226.27 |
| ms/step | 21.076 | 21.702 | 17.949 | 17.953 |
| Accepted/step | 1.525 | 1.545 | 1.836 | 1.933 |
| GPU expert slots | 6220 | 6220 | 6749 | 6749 |
| Engram heads in RAM | 0 | 0 | 0 | 6 |
| Reused tokens | 0 | 0 | 0 | 0 |

With all 16 heads on the SSD, Relic measured +31.90% over Tundra and +34.71% over stock Strata pooled. Excluding copy, the differences were +19.64% and +21.40%. Tundra had faster code and copy decode than stock. Stock led Tundra on prose, research and prefill. These are single-pass rates.

The first three columns use the same command arguments apart from Relic’s explicit zero-head selector. Each engine uses its own implementation and defaults. Relic also uses the environment switches in the published profile. The matched command fixes PCIe fraction at 0, and both Tundra alternatives report 0.40 with automatic placement. No expert count is forced. All three request Dari BF16 at 0.45 and copy windows up to 64. The Tundra prebuilt clamps the lookup window to eight. Its runtime confirms that cap, and the tagged build guide describes 64 as a separate build option. No replacement Tundra build was used. The copy column includes all four copy prompts, regardless of the actual width used. R1 is a separate system configuration.

| Relative change | Pooled | Excl. copy | Code | Prose | Research | Copy | Prefill | ms/step | Accepted/step |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| R0 vs T1 | +31.90% | +19.64% | +19.71% | +22.60% | +17.40% | +152.49% | +11.04% | -14.83% | +20.42% |
| R0 vs S1 | +34.71% | +21.40% | +35.75% | +21.45% | +9.27% | +163.12% | +1.65% | -17.29% | +18.81% |
| S1 vs T1 | -2.09% | -1.45% | -11.82% | +0.95% | +7.44% | -4.04% | +9.23% | +2.97% | +1.36% |
| R1 vs R0 | +3.40% | +3.51% | +5.41% | +2.15% | +2.99% | +0.31% | +4.68% | +0.02% | +5.28% |
| R1 vs S1 | +39.29% | +25.66% | +43.10% | +24.05% | +12.53% | +163.93% | +6.41% | -17.27% | +25.08% |
| R1 vs T1 | +36.38% | +23.83% | +26.19% | +25.24% | +20.91% | +153.27% | +16.23% | -14.82% | +26.78% |

Changes use the second arm as the denominator. Lower step latency is better. The other speed columns are in tokens per second. Accepted drafts per step is a diagnostic, not throughput.

### Fixed-length cross-check

The common full-length subset keeps 15 of 16 requests (6,656 scored tokens per engine). It omits a request for everyone if any engine stopped early. The primary table retains all requests.

| Matched requests | T1 | S1 | R0 | R1 |
| --- | ---: | ---: | ---: | ---: |
| Pooled | 121.79 | 119.25 | 163.15 | 168.73 |
| Excluding copy | 110.79 | 109.02 | 133.12 | 138.17 |
| Code | 125.75 | 110.89 | 150.54 | 158.68 |
| Prose | 98.36 | 98.69 | 122.33 | 126.13 |
| Research | 107.70 | 115.72 | 126.44 | 130.22 |
| Copy | 166.71 | 159.98 | 420.93 | 422.23 |
| Prefill | 1,075.66 | 1,177.49 | 1,194.05 | 1,252.49 |

### Sampling profiles

| Metric | T1 | S1 | R0 | R1 |
| --- | ---: | ---: | ---: | ---: |
| Mode 1 | 126.41 | 111.14 | 161.39 | 163.58 |
| Mode 2 | 120.33 | 115.14 | 153.84 | 159.29 |
| Mode 3 | 111.44 | 120.44 | 160.87 | 165.25 |
| Mode 4 | 121.40 | 122.25 | 157.69 | 166.14 |

## Tundra settings check

The [release recipe](https://github.com/alesha-pro/Tundra/blob/v0.1.0/configs/prepare.py) uses an 8,192-token context, INT8 KV and the full n-gram table in RAM. The [experimental 12 GiB entry](https://github.com/alesha-pro/Tundra/blob/v0.1.0/downstream/profiles/ampere-matrix.json) uses 4,096 tokens and has no validation record. The [Qwen4 draft settings](https://github.com/alesha-pro/Tundra/blob/v0.1.0/terminal/strata_control/drafting.py) select six rows and 0.35 confidence. The separate large-Ampere switches in engine/include/strata/program/ampere_q4.hpp require at least 68 SMs. The RTX 3060 has 28. No larger-card identity was forced.

T2 keeps 32K and 16K resident Q4_0 KV. It uses the author’s [Q4_0 selector pack](https://huggingface.co/alesha-pro/Qwen4-35B-A3B-GSQ-RCO-Uncensored-GGUF/blob/029c75da9a01cdffd7fe3146d24bc28c05737813/dflash2-q4_0-sel4.pack), six rows, 0.35 confidence, and engine-selected PCIe and adaptation defaults. T3 tests the shorter experimental context with INT8 KV. Across Tundra runs, T3 has the highest pooled and prefill rates, but T1 wins on code. T3 prefills faster than R0 at a much shorter context ceiling. R1 has the fastest full-suite prefill. Both alternate profiles preserve the shared trunk, Q5_1 table, 2,048 prefill, direct reads and 480 MiB reserve. These are adaptations to the test PC. They do not reproduce the author’s full model stack. Replacing the target and table would change the model. At T1 startup Windows had 17.17 GiB available. Loading the 14.31 GiB Q5_1 table in RAM alongside the 5.29 GiB expert allocation alone would exceed that capacity.

| Metric | T1 | T2 | T3 |
| --- | ---: | ---: | ---: |
| Scored tokens | 7044 | 7100 | 7073 |
| Pooled tok/s | 119.79 | 116.52 | 123.07 |
| Excluding copy | 109.30 | 104.98 | 111.43 |
| Code | 125.75 | 114.51 | 121.96 |
| Prose | 97.18 | 92.66 | 102.42 |
| Research | 107.70 | 109.89 | 111.09 |
| Copy | 166.71 | 172.80 | 177.78 |
| Prefill tok/s | 1,055.03 | 1,156.28 | 1,195.70 |
| ms/step | 21.076 | 21.990 | 21.302 |
| Accepted/step | 1.525 | 1.562 | 1.622 |
| GPU expert slots | 6220 | 6382 | 6466 |
| Engram heads in RAM | 0 | 0 | 0 |
| Reused tokens | 0 | 0 | 0 |

| Relative change | Pooled | Excl. copy | Code | Prose | Research | Copy | Prefill | ms/step | Accepted/step |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| T2 vs T1 | -2.73% | -3.95% | -8.94% | -4.65% | +2.03% | +3.65% | +9.60% | +4.34% | +2.46% |
| T3 vs T1 | +2.73% | +1.95% | -3.01% | +5.39% | +3.15% | +6.64% | +13.33% | +1.07% | +6.35% |

## Plain decode

The smoke runs use the original warmup and all four full-length Mode 1 requests. No drafter or MTP weights were supplied. The native interface needs a two-row allocation for this pack. Suffix lookup and chaining were disabled. The three receipts show zero accepted and offered drafts. TP, SP and RP denote Tundra, Strata and Relic, all with direct SSD reads and zero RAM heads.

| Metric | TP | SP | RP |
| --- | ---: | ---: | ---: |
| Scored tokens | 1536 | 1536 | 1536 |
| Pooled tok/s | 83.97 | 83.17 | 85.99 |
| Excluding copy | 83.86 | 82.83 | 85.84 |
| Code | 82.58 | 81.75 | 84.60 |
| Prose | 85.43 | 83.95 | 87.33 |
| Research | 83.61 | 82.82 | 85.64 |
| Copy | 84.33 | 84.22 | 86.42 |
| Prefill tok/s | 1,075.83 | 1,115.03 | 1,060.83 |
| ms/step | 11.908 | 12.023 | 11.630 |
| Accepted/step | 0.000 | 0.000 | 0.000 |
| GPU expert slots | 6812 | 6817 | 7059 |
| Engram heads in RAM | 0 | 0 | 0 |
| Reused tokens | 0 | 0 | 0 |

Relic had the highest plain decode rate. Strata had the highest plain prefill rate, followed by Tundra and Relic. These are four-request smoke checks and carry less weight than the 16-request comparison.

| Relative change | Pooled | Excl. copy | Code | Prose | Research | Copy | Prefill | ms/step | Accepted/step |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| RP vs TP | +2.40% | +2.37% | +2.44% | +2.23% | +2.43% | +2.48% | -1.39% | -2.34% | n/a |
| RP vs SP | +3.38% | +3.63% | +3.48% | +4.03% | +3.40% | +2.62% | -4.86% | -3.27% | n/a |

## Request and timing checks

The reference suite uses seed 73140, an eight-token warmup and 16 requests with up to 7,168 scored tokens. All GEN lines match the original harness. Each uses ckpt=0. Native DONE prompt counts, accepted counts, output hashes and reuse were checked against the recorded stream. The identical no-head 32K runs also serve as full-length SSD tests. There is no privileged OS cache flush. Direct I/O bypasses the Windows file cache for the Engram table only. All three CLI help outputs specify the same bounded default row cache of 1,048,576 recently fetched rows. Zero resident heads means no full Engram heads are preloaded. The engines can cache fetched rows, and other files may remain in the OS cache. Startup and warmup are excluded.

Pooled speed is the total generated tokens divided by the sum of native decode times. Each category pools the same way. Prefill uses prompt tokens divided by total prompt seconds. Steps follow the published receipt and equal generated tokens minus accepted drafts. The JSON stores the raw DONE lines and per-request hashes. Durations are reported at the precision printed by each engine.

### Natural stops

| Arm | Mode | Task | Scored | Limit | Reason |
| --- | ---: | ---: | ---: | ---: | ---: |
| T1 | 4 | Prose | 388 | 512 | stop |
| R0 | 4 | Prose | 508 | 512 | stop |
| R1 | 4 | Prose | 442 | 512 | stop |
| T2 | 4 | Prose | 444 | 512 | stop |
| T3 | 4 | Prose | 417 | 512 | stop |

### First stock pass and repeat

The first stock pass returned all 16 DONE records, scored 117.79 tok/s and exited with code 0. The counter query failed during teardown after the last response. Its last successful sample already showed GPU memory being released. The first pass is recorded as arm-S1 and excluded from ranking. Starting with arm-S1-repeat, the monitor takes a post-response sample, closes its handle and then sends QUIT. The repeat produced 117.29 tok/s. Only 2 of 16 generated-token hashes matched across those stock runs. A fixed seed does not guarantee the same output stream. Treat these as observations from one pass per setting, with no confidence intervals or claims of significance.

## 512K filled-context check

Tundra used Dari at 0.45, a 524,288-token allocation, 20,480 resident Q4_0 KV cells, direct SSD reads and zero RAM heads. The original long prompt contains two unique codes at approximately 25% and 75% depth. The same token IDs and greedy request settings were reused from the long-context experiment. This checks capacity and one retrieval example. It does not measure 512K accuracy in general.

| Engine | Fresh prompt | Reused | Output | Prefill tok/s | Prefill s | Decode tok/s | Decode s | KV hit % | Exact codes |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Tundra | 511995 | 0 | 256 | 1,030.59 | 496.799 | 65.78 | 3.892 | 85.46 | 2/2 |

Measured peak system usage was 18.49 GiB of physical RAM and 31.96 GiB of commit. The `context` entry in [comparison.json](comparison.json) records both matches, token depths and the answer hash.

## Safety and reproducibility

All attempts are retained below in run order. D and E are the maximum cumulative demoted and evicted bytes from per-process Windows graphics counters. Reported samples include startup. The local budget margin is the minimum measured budget minus committed local bytes. A registration failure is counted separately from fatal out-of-memory errors. NVML link state is recorded during the scored window.

| Folder | Use | Slots | RAM heads | Samples | Min MiB | D | E | CUDA | Host reg. | OOM lines | New 153 | Exit |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| arm-T1 | scored | 6220 | 0 | 654 | 546.9 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-S1 | excluded | 6220 | 0 | 672 | 234.3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-S1-repeat | scored | 6220 | 0 | 755 | 227.7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-R0 | scored | 6749 | 0 | 922 | 202.5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-R1 | scored | 6749 | 6 | 988 | 212.1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-T2 | scored | 6382 | 0 | 657 | 559.8 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-T3 | scored | 6466 | 0 | 725 | 514.2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-TP | scored | 6812 | 0 | 480 | 577.2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-SP | scored | 6817 | 0 | 481 | 567.3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-RP | scored | 7059 | 0 | 794 | 608.7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| arm-TL | scored | 5555 | 0 | 2482 | 186.3 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

All sampled request intervals reported PCIe Gen4 x16.

New System Event 153 records over the whole session were 0. The final process check found no Tundra or Strata engine left running. [Metrics](metrics.csv) includes a complete field to filter attempts. [Comparison](comparison.json) contains command lines, per-arm environment overrides, sample summaries, inputs, timings, the stop reason for each request and the two binary identities for stock Strata.

### Build and package identity

The [Strata v0.2.44 feed](https://github.com/Niko1221/Strata/releases/download/v0.2.44/strata-feed.json) points to the v0.2.42 assets for engine 0.1.94. The generic executable reports flash_next under --geometry. The installer maps the Qwen4 GGUF to the q4_lite package and its strata.exe reports q4_lite. Only the latter was used for timing. On the 12 GiB Windows path the setup defaults are a 960 MiB reserve, 4,096 prefill, INT8 KV and automatic expert cache. The [setup comparison](comparison.json) (`default_audit`) found the same 15 selected constants and function bodies in v0.2.37 and the control package for v0.2.44. No separate stock-default timing was needed.

The [Tundra release](https://github.com/alesha-pro/Tundra/releases/tag/v0.1.0) reports version 0.1.0 and native engine 0.1.95. Its tagged [CUDA build rules](https://github.com/alesha-pro/Tundra/blob/v0.1.0/engine/cmake/strata_gpu_engine.cmake) request fast math for some kernels. The distribution lacks a per-unit command log, so the precise count for the prebuilt is unknown. The tagged source specifies FILE_FLAG_NO_BUFFERING for the Windows direct reader. T1 uses direct I/O without a RAM-head selector. S1 uses the same approach. Their zero heads follow from the direct mode and lack of a partial-head option. Relic reports the number loaded explicitly.

Relic was rebuilt in this folder from upstream 7c98495a367b22cd968bb46f0a474058dbaf377b. Applying the published patch to an independent Git index and comparing the compiled source tree passed. The Release build used CUDA 13, sm_86, /fp:precise and zero fast-math options across 68 CUDA commands. This is a fresh build. Its binary differs from the historical executable hash bc5d7280da5de43a4aab1f853582c56a59f859b9179510b13f757031ad001de2. All timings here are from the new run. The prebuilt CUDA toolchains differ, so this is an engine-package comparison, not a compiler-controlled ablation.

### SHA-256

| Artifact | SHA-256 |
| --- | ---: |
| [Tundra v0.1.0 archive](https://github.com/alesha-pro/Tundra/releases/download/v0.1.0/tundra-0.1.0-windows-x86_64-cuda12.8.zip) | `53a6e716aebe5dd1ef1023a91d25272ed6c7faa8c525d38ee123ae42dfb457cd` |
| Tundra v0.1.0 executable | `a0c9731412cf0ef5225ceeaecdb2f2727039cb0df8573c196c75d454f8aaf47b` |
| [Strata 0.1.94 Qwen4 archive](https://github.com/Niko1221/Strata/releases/download/v0.2.42/strata-q4-lite-0.1.94-windows-x86_64-cuda-cuda12.tar.gz) | `4200544aaef46b9e4d78bda8d009ee45d5b27ef7a0c440228ad6e711e1bb5e3d` |
| Strata 0.1.94 Qwen4 executable | `5764d03ec3e5075c7d2f4fdad059e1781838bfd20c558f68d7fb48c5ecf35a45` |
| [Strata 0.1.94 generic, identity check only archive](https://github.com/Niko1221/Strata/releases/download/v0.2.42/strata-engine-0.1.94-windows-x86_64-cuda-cuda12.tar.gz) | `3d0649e9920bba023ca6d1244aa2f9fbef4b75775e4e7978a2dcf14f6b73ea6a` |
| Strata 0.1.94 generic, identity check only executable | `f6129c443d50df586c516907ac49b5272b1d42c33849a4162eb4fc3e31ac7995` |
| Relic executable | `f99fe5767bad71ac48436e1ec86ec30f9cc4553408293eb067707f716137e255` |
| v0.2.44 feed | `b657d116fea77605b67358cf10badbcb31df589480b30be5f1157124e29a5564` |
| Strata control | `cd2e3e106de2966cc3253ea78a8e2ef0875873ea7d688e53c040b566c0d47a21` |
| Relic patch | `6c8a13c6dc7b1cb0e5fb96a21c52584feddedcb348ac7570cb3864cbb8fa5c9c` |
| Dari BF16 | `71c2288fc8921399ba69dec7d9134a86a8a431ceb32ca655146e7cee4ab655d8` |
| Tundra Q4_0 sel4 | `5998c27230a728413d0011a3f9522ea9f856b1ccd8d7f078c4a3335b62ff008b` |
| SC117 GSQ-RCO IQ3_XXS | `3a80ab5c29961ece42feb7f2af9d7376acaf13263105174161f0f2c771bd32e9` |
| Q5_1 table | `00cb6246372f4365b26eeda2fbda9c73f3a4292477e856be90e61aaf5759d0ae` |
| Expert profile | `0e0001755c0483faeab341816dbc47e98e0cfc465b4e1d64530f6e43b8b5a628` |
| Suite | `2eb853d14d39db421c71ef4092a9a35702c519af2ce8db7074c981812da3a095` |
| 512K token IDs | `d4a743d024190df93fb9f5f761b301f14614e9489d53eca0392149c098003b59` |
| Original configuration | `f31e2144a4f5b61e83fe368498a1164303408f6a9f47e51e80a8cbc5f97423d2` |

### Commands with path placeholders

Environment overrides, runtime DLL folders, process IDs and timestamps are in [comparison.json](comparison.json). I replaced local paths with placeholders and converted timestamps to UTC. Substitute your own paths before using these commands. The test harness sends token IDs over standard input. The final long-context request uses a separate prompt file.

#### T1

~~~text
<TUNDRA_EXE> --serve --draft dflash2 --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --lookup-max-t 64 --ple-io direct --prefill 2048 --suffix-draft 4 --lookup-sizes 4,8,12,16,32,64 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --spec 8 --draft-cap 64 --draft-model <DARI_BF16_PACK> --draft-fallback none --mtp-draft-vocab <draft_vocab_file> --draft-conf 0.45 --draft-tap block-input --lookup-chain 0 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts
~~~

#### S1

~~~text
<STRATA_QWEN4_EXE> --serve --draft dflash2 --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --lookup-max-t 64 --ple-io direct --prefill 2048 --suffix-draft 4 --lookup-sizes 4,8,12,16,32,64 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --spec 8 --draft-cap 64 --draft-model <DARI_BF16_PACK> --draft-fallback none --mtp-draft-vocab <draft_vocab_file> --draft-conf 0.45 --draft-tap block-input --lookup-chain 0 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts
~~~

#### R0

~~~text
<RELIC_EXE> --serve --draft dflash2 --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --lookup-max-t 64 --ple-io direct --prefill 2048 --suffix-draft 4 --lookup-sizes 4,8,12,16,32,64 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --spec 8 --draft-cap 64 --draft-model <DARI_BF16_PACK> --draft-fallback none --mtp-draft-vocab <draft_vocab_file> --draft-conf 0.45 --draft-tap block-input --lookup-chain 0 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts --ple-ram-heads 0
~~~

#### R1

~~~text
<RELIC_EXE> --serve --draft dflash2 --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --lookup-max-t 64 --ple-io direct --prefill 2048 --suffix-draft 4 --lookup-sizes 4,8,12,16,32,64 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --spec 8 --draft-cap 64 --draft-model <DARI_BF16_PACK> --draft-fallback none --mtp-draft-vocab <draft_vocab_file> --draft-conf 0.45 --draft-tap block-input --lookup-chain 0 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts --ple-ram-heads auto
~~~

#### T2

~~~text
<TUNDRA_EXE> --serve --draft dflash2 --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --lookup-max-t 64 --ple-io direct --prefill 2048 --suffix-draft 4 --lookup-sizes 4,8,12,16,32,64 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --spec 6 --draft-cap 64 --draft-model <TUNDRA_SELECTOR_PACK> --draft-fallback none --mtp-draft-vocab <draft_vocab_file> --draft-conf 0.35 --draft-tap block-input --lookup-chain 0 --vram-reserve-mib 480 --resident-experts
~~~

#### T3

~~~text
<TUNDRA_EXE> --serve --draft dflash2 --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv int8 --max-context 4096 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --lookup-max-t 64 --ple-io direct --prefill 2048 --suffix-draft 4 --lookup-sizes 4,8,12,16,32,64 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --spec 6 --draft-cap 64 --draft-model <TUNDRA_SELECTOR_PACK> --draft-fallback none --mtp-draft-vocab <draft_vocab_file> --draft-conf 0.35 --draft-tap block-input --lookup-chain 0 --vram-reserve-mib 480 --resident-experts --cvec-mode project --cvec-dir per-layer
~~~

#### TP

~~~text
<TUNDRA_EXE> --serve --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --ple-io direct --prefill 2048 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts --spec 2 --suffix-draft 0 --lookup-max-t 0 --lookup-chain 0
~~~

#### SP

~~~text
<STRATA_QWEN4_EXE> --serve --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --ple-io direct --prefill 2048 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts --spec 2 --suffix-draft 0 --lookup-max-t 0 --lookup-chain 0
~~~

#### RP

~~~text
<RELIC_EXE> --serve --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 32768 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 16384 --ple-io direct --prefill 2048 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts --ple-ram-heads 0 --spec 2 --suffix-draft 0 --lookup-max-t 0 --lookup-chain 0
~~~

#### TL

~~~text
<TUNDRA_EXE> --serve --draft dflash2 --pack <MODEL_PACK_DIR> --native <MODEL_GGUF> --native-dense-gguf <MODEL_GGUF> --ple-gguf <ENGRAM_Q5_1> --expert-profile <EXPERT_PROFILE> --kv q4_0 --max-context 524288 --conversation-cache-min-tokens 1024 --conversation-cache-mib 0 --expert-cache auto --kv-resident 20480 --lookup-max-t 64 --ple-io direct --prefill 2048 --suffix-draft 4 --lookup-sizes 4,8,12,16,32,64 --conversation-cache-min-free-mib 1024 --conversation-cache-slots 2 --prompt-cache 6 --spec 8 --draft-cap 64 --draft-model <DARI_BF16_PACK> --draft-fallback none --mtp-draft-vocab <draft_vocab_file> --draft-conf 0.45 --draft-tap block-input --lookup-chain 0 --pcie-frac 0 --pcie-mode kernel --vram-reserve-mib 480 --adapt-every 2 --adapt-swaps 192 --adapt-decay 0.92 --adapt-async 0 --resident-experts
~~~
