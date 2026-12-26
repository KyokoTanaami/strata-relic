# Strata v0.2.37 performance patch

[Apply this patch](custom-strata-vs-v0.2.37.patch) to revision `7c98495a367b22cd968bb46f0a474058dbaf377b` (engine `0.1.89`). The patch changes 37 files (2,213 insertions and 295 deletions). I verified `git apply --check --whitespace=error` and compared every applied file byte for byte with the build tree.

## Universal engine improvements

- The CPU uses an AVX2 IQ3_S unpacker that preserves block order. The direct SSD reader prioritizes useful rows and detaches discarded buffers under its completion lock.
- The server checks a new copy match against draft tokens. A fully accepted match can extend to 64 tokens. A failed match forces a cooldown before another wide proposal.
- The drafter can index the resident Q6_K head and keep a compact copy of frequently used BF16 selector rows. It masks unused context IDs before top-k selection.
- On eligible compute capability 8.6 devices, `STRATA_DF2_NARROW_TREE=1` switches greedy DFlash2 requests to linear proposals. Eligible sampled requests use a conditional shortlist at temperature 1, top-p 0.95 and top-k 20 without penalties. Branches use the same random counter at the same token depth. The server estimates step costs from previous rounds to choose a prefix of up to eight rows. It starts the SSD read for the committed token immediately and waits for the selected prefix before requesting its remaining rows. Copy detection runs separately.
- CUDA builds use precise division for Q8 activation stores. The exact Q4 profile excludes the approximate router. Aligned activations can be shared across projections.
- On eligible compute capability 8.6 layouts, one kernel publishes the CPU input and plans resident groups for up to eight tokens. Wider graphs use the host plan. Both write GPU results to their final rows. The CPU writes only missing rows. Engram readiness has a separate signal.
- Eligible Windows runs can rank empty memory regions by measured read time, then recycle expert buffers by size. The probe uses available CPU concurrency without setting affinity. The timer request is scoped to the process.

For other supported NVIDIA devices, start with [the automatic profile](../configs/auto-any-gpu.json), which sizes both expert slots and RAM heads automatically at runtime. A native CUDA build targets the installed device.

## Test PC configuration

The test PC has an RTX 3060 12 GB, 24 GB DDR4, a Ryzen 5 3600 and a SATA SSD. The test profiles use direct Q5_1 Engram reads, a 480 MiB VRAM reserve, automatic expert placement, 2,048-token prefill and Dari BF16 with `--draft-conf 0.45`. The Windows loader checks the smaller of available physical memory and available commit, reserves 3.5 GiB for growth and verifies the full lock. No fixed processor mask or expert slot count is required.

| Profile | Context | Resident Q4_0 KV | RAM heads | Scope |
| --- | ---: | ---: | ---: | --- |
| [best](../configs/rtx3060-12gb-best.json) | 32,768 | 16,384 | auto | Full suite |
| [100pct-sata](../configs/rtx3060-12gb-100pct-sata.json) | 32,768 | 16,384 | 0 | SSD smoke |
| [512k](../configs/rtx3060-12gb-512k.json) | 524,288 | 20,480 | 3 | Settings only |

## Verification

The Windows Release build started from an empty directory. After the final source changes, Ninja rebuilt affected objects and relinked the executable with zero errors. MSVC used `/fp:precise`. I checked the generated Ninja file and all 173 expanded commands. None used `/fp:fast` or either spelling of `use_fast_math`. I compared the final diagnostics for each object to the saved upstream Release log. Counts group warnings by source file and message, ignoring line-number shifts.

| Check | Result |
| --- | --- |
| Compiler warnings | 2,233 in the patch build, 2,234 in the upstream build, 0 new |
| AVX2 IQ3_S | 32,768 bitwise matches, eight blocks per dot product |
| Direct SSD buffer retirement | 24,000 rows each with synchronous and worker-thread completion |
| Copy confirmation | Streak, partial acceptance, lost match, boundary, tree and cooldown cases passed. All 308,352 width checks passed. |

### Decode results

The suite uses one eight-token warmup, four sampling profiles, and four tasks per profile. Rates divide total generated tokens by total decode time; step time divides decode time by verifier steps. Copy includes all four copy requests across all window widths. All 16 requests reached their configured limits.

| Workload | Earlier 0.1.83 tok/s | Patched 0.1.89 tok/s | Change | Patched ms/step | Accepted drafts/step |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pooled | 157.96 | 160.83 | +1.82% | 18.01 | 1.897 |
| Excluding copy | 132.27 | 134.55 | +1.73% | 16.70 | 1.247 |
| Wide copy | 378.60 | 388.44 | +2.60% | 56.26 | 20.854 |
| Profile 1 | 166.93 | 163.11 | -2.29% | 17.37 | 1.834 |
| Profile 2 | 150.49 | 149.97 | -0.34% | 18.66 | 1.798 |
| Profile 3 | 161.95 | 165.31 | +2.08% | 17.94 | 1.965 |
| Profile 4 | 156.55 | 167.82 | +7.20% | 17.89 | 2.003 |

The patched `v0.2.37` build runs on the exact same upstream engine (`0.1.89`) as the [stock `v0.2.37` comparison](../benchmarks/stock_vs_custom/SUMMARY.md): **+57.2%** over stock RadixArk (`102.34 tok/s`) and **+40.4%** over matched-config stock Dari (`114.59 tok/s`). Because this build fits 144 more experts on GPU (`6,749` vs `6,605`) on engine `0.1.89` vs `0.1.83`, greedy continuations naturally branch on close logit ties as GPU and CPU experts round differently.

| Capture log | Widths above eight |
| --- | --- |
| Direct resident writes with CPU misses | 12, 16, 32, 64 |
| Shared expert in the resident launch | 12, 16 |
| Two-warp GDN pipeline (`STRATA_GDN_W64_PIPE=14`) | 12, 16, 32, 64 |
| Shared Q8 activation reuse | 12, 16, 32, 64 |

The test profiles enabled `STRATA_QFUSE=1` and `STRATA_ROUTE_WIN=1`. The capture log records the window router and the request for fusion. The table lists the paths observed at capture time. Shared-expert fusion applies only to eligible layers. At widths 32 and 64 the shared expert runs separately.

Copy averaged 56.26 ms across 82 steps. This includes short windows as well as full-width ones. The four copy requests used at least 27 windows from the 64-row path. A window of 32 rows can offer at most 31 drafts and a 64-row window at most 63. The lower bound sums the per-request excess above the 31-draft limit, divided by 32 and rounded up for each request. The sampled selector recorded 716 prefix decisions and 106 branches.

| Copy profile | Suffix windows | Offered drafts | Minimum windows above 32 rows |
| --- | ---: | ---: | ---: |
| 1 | 7 | 393 | 6 |
| 2 | 8 | 456 | 7 |
| 3 | 7 | 393 | 6 |
| 4 | 9 | 519 | 8 |

### Run integrity

Both processes ran on PCIe Gen4 x16 under load with zero memory demotions, zero evictions, zero failed host registrations, zero CUDA errors, and zero new disk retry events. The SSD smoke test covered Code and Prose in the first profile.

| Run | Scored tokens | RAM heads | Expert slots | Loaded observations | Minimum local budget margin | Decode tok/s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 7,168 | 7 | 6,749 | 197 | 210.1 MiB | 160.83 |
| SSD smoke | 768 | 0 | 6,749 | 24 | 256.1 MiB | 145.67 |

### SHA-256 receipts

| Input | SHA-256 |
| --- | --- |
| Patch | `6c8a13c6dc7b1cb0e5fb96a21c52584feddedcb348ac7570cb3864cbb8fa5c9c` |
| Local release executable | `bc5d7280da5de43a4aab1f853582c56a59f859b9179510b13f757031ad001de2` |
| Dari BF16 | `71c2288fc8921399ba69dec7d9134a86a8a431ceb32ca655146e7cee4ab655d8` |
| Full suite | `2eb853d14d39db421c71ef4092a9a35702c519af2ce8db7074c981812da3a095` |

<details>
<summary>Generated token receipts</summary>

Each hash covers the returned token IDs in order as little-endian unsigned 32-bit integers.

| Profile | Task | Tokens | Decode ms | Steps | SHA-256 |
| --- | --- | ---: | ---: | ---: | --- |
| 1 | Code | 384 | 2478.500 | 137 | `bcaaecd6b9681fe54a6579d74199d2e228d245802ad6d0f08d83e165364ef98b` |
| 1 | Prose | 384 | 2792.500 | 175 | `104fe83118c08a26f3ddfb240ccf98b4b2a7f10c54fd22c00e5fb54023c3e6e6` |
| 1 | Research | 384 | 3105.900 | 211 | `3764113203562e4b97459a41f98a00961b8ebc8a36fb6d7a9cdb37e85aaaa92c` |
| 1 | Copy | 384 | 1040.200 | 19 | `c2feccee7dbdde729f8645bc77692fca7fc41edabb6f3ac566f219ac627bba72` |
| 2 | Code | 512 | 3761.600 | 196 | `042683c3b225fd2e9b30828d6448a05b2df04f19cb7472a534bfa41be15e1b83` |
| 2 | Prose | 512 | 4128.800 | 247 | `c049f5d14d17ae464e942b609897f71f23a74fb06fba3b64327933d606ccee9d` |
| 2 | Research | 512 | 4161.500 | 246 | `455e41bf67de2e55475c2bb5dac9e4fa20ac2f43900c80b50972e8334ab3b77d` |
| 2 | Copy | 512 | 1603.900 | 43 | `afcab9d76aecea013872cfb2cf315f9bfb3b9083f06a904a6db10ccd14a9e3b3` |
| 3 | Code | 384 | 2272.900 | 110 | `64bcb534fa795ad8beb05f8575535f59452ef7d6e4f3819093a99802755a24cf` |
| 3 | Prose | 384 | 3319.500 | 229 | `ec30361caf0348aa319e7cb3b80cb64738ceda0cd744d8260cbde55ee03339c0` |
| 3 | Research | 384 | 2842.100 | 170 | `8fb781b4dc77be245c6ef91400c94d118c3a1087ac43d85b8ff8d44b1ce1dc93` |
| 3 | Copy | 384 | 857.200 | 9 | `1fa566e54c5cf5842b28475fea81eebe4740777e32db56f15e31c142b6221dd6` |
| 4 | Code | 512 | 2869.400 | 140 | `7b9ab79abad249ddfd60d683a1e9241f053ad1ed131b5e591956b2d7feaa0f58` |
| 4 | Prose | 512 | 4478.800 | 312 | `2503ad437cfd36778d046f9b104795af7e57bdd867b3a3e60f366b7070cc7fce` |
| 4 | Research | 512 | 3743.300 | 219 | `3e8826ee1dae75fabd5dab023fcbc07522a96c30257e171544342141d7b8c63a` |
| 4 | Copy | 512 | 1112.000 | 11 | `4a845d4585fb3ad998a1534ca0f0fae7ece9cc8fdb7bf20afe95508cb4e1a745` |
| SSD 1 | Code | 384 | 2541.300 | 137 | `bcaaecd6b9681fe54a6579d74199d2e228d245802ad6d0f08d83e165364ef98b` |
| SSD 1 | Prose | 384 | 2730.900 | 175 | `104fe83118c08a26f3ddfb240ccf98b4b2a7f10c54fd22c00e5fb54023c3e6e6` |

</details>

## Source coverage

<details>
<summary>Source comparison for the 37 modified files and 19 additions</summary>

The hashes are the first 12 digits of SHA-256 after CRLF normalization. The columns follow the original engine, the measured development tree and the clean target. A blank source is marked with a dot. Each row identifies one input by function and its corresponding file under `engine/` in the target. Multiple helpers can share a destination. Files marked as retained already exist in upstream and are absent from the patch.

| Input | Base 0.1.83 | Custom 0.1.83 | Base 0.1.89 | Target | Disposition |
| --- | --- | --- | --- | --- | --- |
| CUDA backend rules | `48d6eff1ae66` | `1378169792eb` | `77de7ad7fc62` | `cmake/backends/cuda.cmake` | Removed the fast math switch from both prefill targets. |
| GPU target rules | `74d77b640c68` | `27f8286ba625` | `5a9f5d5c326b` | `cmake/strata_gpu_engine.cmake` | Removed the adapter override and linked the Windows timer library on CUDA builds. |
| Proposal mixing | . | `dffc4472bed3` | . | `src/core/dflash2.cpp` | Rebuilds conditional proposal probabilities from the indexed shortlist. The measured run used one predictor. |
| Timing counters | . | `3fb38ee535c2` | . | `src/core/verify.cpp` | Diagnostic counters only. The release records dispatch choices during capture. |
| Proposal selection | . | `a8685662219e` | . | `src/program/generate.cpp` | Carries over single-predictor prefix selection and CPU miss scheduling. The second predictor was disabled. |
| Engram timing | . | `4784a0ec4b4a` | . | `src/core/verify.cpp` | Separated the first CPU completion from the signal that permits consumption of Engram rows. |
| Standalone decode formats | . | `2ad5e70067d3` | . | Unused | No include or build dependency from the measured engine. |
| Draft state | `1fd96f052bae` | `7bd3ef85a9ec` | `26e99e578809` | `include/strata/core/dflash2.hpp` | Owns the indexed target head and recent-token map for eligible serial requests. |
| Exchange storage | `77e2dc7cab63` | `cf2f61f43591` | `77e2dc7cab63` | `include/strata/core/exchange_storage.hpp` | Tracks free and assigned host buffers by expert byte size. |
| Expert interface | `ed7dc65fc2b1` | `5160e0da89d5` | `19ebcad107de` | `include/strata/core/expert_source.hpp` | Exposes shadow attachment, detachment and ownership to the server. |
| Copy completion | `85c6fab802f9` | `e7b87bc9ee33` | `5b9e121fa4c2` | `include/strata/core/flag_order.hpp` (retained) | Upstream already orders the host flag after the copy. CPU misses need no expert upload. |
| Q4 policy | `6b27b40f0999` | `c75fcd90fb3a` | `60f68dd54133` | `include/strata/core/q4_opt.hpp` | Exact mode excludes approximate routing and other lossy specializations. |
| Shared Q8 eligibility | . | `7c43a11cbc9b` | `7c43a11cbc9b` | `include/strata/core/sh_q8_reuse.hpp` (retained) | Identical header. The verifier checks whether a producer already emitted the required rows. |
| Draft kernel interface | `218904046024` | `d3edcb5425f6` | `9528b6b9f1e0` | `include/strata/kernels/dflash2.hpp` | Shares the BF16 book lookup between linear and tree decoding. |
| Matrix-vector interface | `315de8947961` | `b177db550869` | `9b654df9be8a` | `include/strata/kernels/native_mmvq.hpp` | Exposes indexed Q6_K dispatch and an eligibility check. |
| Engram interface | `c4e2ac1764f0` | `357741eed0e5` | `93a0fb937a3c` | `include/strata/kernels/ngram.hpp` | Accepts a head count or an automatic request and reports what actually loaded. |
| Q6_K tile contract | . | `a95ed60cebca` | `e33dc48caf4f` | `include/strata/kernels/q6k_tc_exact_contract.hpp` | Extends exact tile eligibility to eight columns when requested. |
| Q8 tile contract | . | `0924f9ce2ac0` | `0924f9ce2ac0` | `include/strata/kernels/q8_tc_exact_v2_contract.hpp` (retained) | Identical header, including the dispatch policy. |
| Direct reader interface | `d19b99a681a5` | `cea2737d4a92` | `ab5ae9ddfec7` | `include/strata/ngram/ple_reader.hpp` | Distinguishes an immediate hit from an outstanding read. |
| Suffix interface | `a2e797f5835b` | `9266fb69e7ce` | `4642539f9c19` | `include/strata/spec/suffix_drafter.hpp` (retained) | Upstream has the match state. The serving loop applies the extra confirmation rule. |
| Drafter | `9990618107cc` | `83aa7d74518f` | `3e0b0580a9fd` | `src/core/dflash2.cpp` | Indexes target rows, updates the recent-token set and keeps full selector tables accessible. |
| Expert source | `d8e50ec1e2b9` | `1e1486b805d3` | `5dba9ccf85f1` | `src/core/expert_source.cpp` | Registers ranked host pages, sizes exchange buffers and keeps CPU misses out of PCIe staging. |
| Memory probe | . | `02c399db1b74` | . | `src/core/ranked_host_memory.hpp` | Uses detected concurrency to read separate cache lines without processor affinity. |
| GPU defaults | `e64acb24d948` | `9f1a8e2a5d35` | `629277aed515` | `src/core/nv_defaults.cpp` | Keeps Q8 fusion and small unroll settings. Removed the two unused Ampere settings. |
| Verifier | `736cb8a90e1e` | `1d770f29cb2b` | `ff47d1e0b781` | `src/core/verify.cpp` | Overlaps CPU misses with resident GPU writes and samples branches by token depth. |
| Memory placement | . | `b34facb497a5` | . | `src/core/ranked_host_memory.hpp` | Selects host sections by read time within physical and commit budgets. No fixed DIMM layout. |
| CPU activations | `d4eac96e8152` | `3f371a412167` | `cc71ef6f1d22` | `src/kernels/cpu/iq_avx2.cpp` | Keeps the upstream packed byte sums and uses the shared IQ3_S unpacker. |
| CPU expert rows | `aa26e91cb2c6` | `b44d2ce457f7` | `61a79aae05d8` | `src/kernels/cpu/iq_avx2_rows.inl` | Specializes IQ3_S accumulation with the original block order and cacheable reads. |
| CPU worker pool | `5f865267f7d3` | `819610f98810` | `b5b68dd04f69` | `src/kernels/cpu/pool.cpp` (retained) | The last gate worker already quantizes input for the down projection and signals dependents. |
| Dense integer tiles | `974dabffef13` | `dddaa51ce555` | `654d00237b8c` | `src/kernels/cuda/dense_i8_tc.cu` (retained) | Target implementation covers the scheduled projection shapes. Extra logging was diagnostic. |
| Draft selection | `58080e2da1e7` | `36d81cc08dbf` | `45f3e4b7f628` | `src/kernels/cuda/dflash2.cu` | Excludes unused vocabulary rows and indexes both selector books. |
| Hyper-connections | `5b6d9f127ba8` | `e0ca64cd1992` | `9036c1165f4d` | `src/kernels/cuda/fused_gr.cu` | Pairs eligible down projections and uses the precise Q8 rounding path. |
| Routed experts | `288aa34c782f` | `b85eba25f870` | `81e80947e979` | `src/kernels/cuda/iq_kernels.cu` | Uses word-parallel sign expansion and extends shared-expert dispatch for aligned inputs. |
| BF16 projections | `25b41387d284` | `3af94b88defc` | `64170080c333` | `src/kernels/cuda/native_bf16.cu` (retained) | Retains the upstream small-row and auxiliary projection kernels. The added prints only traced dispatch. |
| Native matrix-vector | `c9a53a247c57` | `c7038d885e08` | `4b4abbcc55f5` | `src/kernels/cuda/native_mmvq.cu` | Adds indexed Q6_K, aligned Q8 pairs and the eight-column exact head option. |
| Q6_K tensor cores | . | `37134b157b7e` | `e80d7c789ada` | `src/kernels/cuda/q6k_tc_exact.cuh` (retained) | Uses the upstream exact tile with the widened eligibility contract. |
| Q8 tensor cores | . | `d92e42f8df09` | `d92e42f8df09` | `src/kernels/cuda/q8_tc_exact_v2.cuh` (retained) | Identical kernel header. Checked the multi-column dispatch separately. |
| Attention decode | `d2369c17045d` | `1d64cd48d97e` | `c6f455fb7621` | `src/kernels/cuda/qsa_decode_attn.cu` | Limits the optional prefetch path to exact mode on its supported device. |
| Prompt attention | `950c86d16ff4` | `71b49dc54ae5` | `44593f4a7975` | `src/kernels/cuda/qsa_prompt_attn.cu` | Removed the independent fast-division override. |
| Tree verification | `1cb186969a33` | `fc58436ad42c` | `1cb186969a33` | `src/kernels/cuda/tree_verify_kernels.cu` | Removed the fast-division override and shares the selector lookup. |
| Verification kernels | `c52c3ecdc9a3` | `b394c178b2e0` | `57f1f926cbed` | `src/kernels/cuda/verify_kernels.cu` | Uses precise activation division, aligned GDN pipelining and mapped row assembly. |
| Engram execution | . | `821674b41261` | . | `src/kernels/ngram.cpp` | Integrated priority reads, parallel row conversion and a wraparound RAM prefix into the existing translation unit. |
| SSD reader | `8da73eb35466` | `108dfa605d6a` | `79f687b3835d` | `src/ngram/ple_reader.cpp` | Keeps LRU, immediate hits and synchronized destination retirement. |
| Resident sort | `a53b8236e105` | `7f0dbb81ac2b` | `a53b8236e105` | `src/prefill/mmq_resident_sort.hpp` (retained) | Uses the tracked target header in place of a machine-specific include. |
| Device cache | `46d396a983bf` | `ad798e89752d` | `46d396a983bf` | `src/prefill/per_device_cache.hpp` (retained) | Uses the tracked target header directly. |
| Prompt processing | `ac79e0c5e850` | `59061d81ad19` | `b7485cf713c7` | `src/prefill/prefill.cpp` | Collects fused prompt routes by layer and seeds early cache adaptation. |
| Matrix instructions | `96867f1ca201` | `c39c4eacd542` | `96867f1ca201` | `src/prefill/wmma_gemm.h` (retained) | Uses the tracked target header directly. |
| Serving loop | `cba1f0701ba9` | `2d87d218f1b3` | `3a88836544b7` | `src/program/generate.cpp` | Selects prefix width by measured latency and connects prompt seeding, copy confirmation, shadow transfers and timer cleanup. |
| AVX2 dot products | . | `c018f9293975` | . | `src/quant/x86/iq3_s_avx2.inl` | Uses a shared exact unpacker without the disabled streaming prefetch. |
| Standalone CPU dots | `bad80159ee56` | `43d3b766546e` | `0df1928e4cb2` | `src/quant/x86/x86_dots.inc` | Calls the same AVX2 implementation as the expert path. |
| Suffix matching | `16d49fd82121` | `ecf70d2e33b6` | `ccf1ba5e2d5c` | `src/spec/suffix_drafter.cpp` (retained) | Uses the upstream index and applies the confirmation and cooldown policy in the server. |
| Device planning | . | `cbc234096996` | . | `src/kernels/cuda/mapped_expert_rows.cuh` | Fuses ID publication with resident grouping for up to 64 routes. |
| Mapped transfer | . | `cecee7d8bc29` | . | `src/kernels/cuda/mapped_expert_rows.cuh` | Copies missing rows from mapped RAM. Expert blob staging is inactive for CPU-only misses. |
| Two-head predictor | . | `5c2cb4aced80` | . | Unused | Unused by the single-head Q6_K reference. |
| Row completion | . | `c2fbc35caf3b` | . | `src/kernels/cuda/mapped_expert_rows.cuh` | Waits only for CPU work or the first host join and preserves resident results. |
| Timer management | . | `0c88f0aa2a41` | . | `src/program/generate.cpp` | Scopes the one-millisecond request to the Windows process and releases it at normal exit. |

</details>

## Build and launch

Use a fresh VS 2022 Developer PowerShell with CUDA 13, CMake, Git and Ninja on PATH. Run from the release root. `native` targets the installed GPU.

~~~powershell
$ErrorActionPreference = 'Stop'
$patch = (Resolve-Path 'patches/custom-strata-vs-v0.2.37.patch').Path
git -c core.autocrlf=false clone --branch v0.2.37 --depth 1 https://github.com/Niko1221/Strata.git upstream
if ($LASTEXITCODE) { throw 'Clone failed' }
if ((git -C upstream rev-parse HEAD) -ne '7c98495a367b22cd968bb46f0a474058dbaf377b') { throw 'Unexpected revision' }
git -C upstream apply --check --whitespace=error $patch
if ($LASTEXITCODE) { throw 'Patch check failed' }
git -C upstream apply --whitespace=error $patch
if ($LASTEXITCODE) { throw 'Patch failed' }
$env:CL = '/fp:precise'
cmake -S upstream/engine -B build -G Ninja `
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=native `
  -DSTRATA_ENABLE_CUDA=ON -DSTRATA_PORTABLE=ON -DSTRATA_GEOMETRY=q4_lite `
  -DSTRATA_WINDOW_MAX_T=64 -DSTRATA_BUILD_TESTS=OFF -DSTRATA_Q4S=ON `
  -DSTRATA_Q6K_EXPERTS=ON -DSTRATA_NATIVE_EXPERTS=ON `
  -DSTRATA_OWN_CPU_QUANT=ON -DSTRATA_WERROR=OFF
if ($LASTEXITCODE) { throw 'Configure failed' }
cmake --build build --target strata --parallel
if ($LASTEXITCODE) { throw 'Build failed' }
$commands = ninja -C build -t commands strata.exe
if ($LASTEXITCODE) { throw 'Cannot inspect commands' }
if ($commands -match 'use_fast_math|/fp:fast' -or (Select-String -Path build/build.ninja -Pattern 'use_fast_math|/fp:fast')) {
    throw 'Unexpected math option'
}
~~~

Select `configs/rtx3060-12gb-best.json` for the measured settings or keep the automatic profile below. Supply local paths to the prepared Qwen4 model, Engram table, expert profile, matching draft vocabulary, drafter pack and runtime. Use Dari BF16 to reproduce the checks. Start a new shell for each profile to avoid inherited switches.

~~~powershell
$ErrorActionPreference = 'Stop'
$c = Get-Content -Raw 'configs/auto-any-gpu.json' | ConvertFrom-Json
$paths = @{}
foreach ($item in @($c.dll) + @($c.env.PSObject.Properties.Value) + @($c.args)) {
    if ($item -match '^<.+>$' -and !$paths.ContainsKey($item)) {
        $paths[$item] = (Resolve-Path -LiteralPath (Read-Host $item)).Path
    }
}
foreach ($entry in $c.env.PSObject.Properties) {
    $value = $entry.Value
    if ($paths.ContainsKey($value)) { $value = $paths[$value] }
    [Environment]::SetEnvironmentVariable($entry.Name, $value, 'Process')
}
$env:PATH = $paths[$c.dll] + [IO.Path]::PathSeparator + $env:PATH
$engineArgs = foreach ($arg in $c.args) {
    if ($paths.ContainsKey($arg)) { $paths[$arg] } else { $arg }
}
& (Resolve-Path 'build/strata.exe').Path @engineArgs
~~~

The server accepts Strata protocol requests on standard input. Send `QUIT` to shut it down.
