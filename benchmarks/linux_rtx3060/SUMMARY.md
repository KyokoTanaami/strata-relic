# Linux, RTX 3060 12 GB, 16 GB RAM

Ryzen 5 5500, 16 GB DDR4, SATA SSD, desktop session open. Patched `v0.2.37` (engine `0.1.89`, [Linux build](../../patches/LINUX.md)) against the
released Strata `0.2.44`. **The baseline is a newer upstream release, not stock `v0.2.37`**, so these are not the gains of the patch over its own base.

Decode tok/s, timed by the client, mean of 4 runs (6 for the middle column, 2 of them started through a different launcher). Temperature 1.0,
top-p 0.95, top-k 20, up to 1,024 tokens (512 after the long prompt), 65,536 context, no prompt cache hits.

| Workload | Patched, Dari | Strata 0.2.44, its default DFlash2 | Strata 0.2.44, Dari |
|---|---:|---:|---:|
| Code | 127.8 | 119.4 | 121.7 |
| Story | 104.7 | 100.0 | 96.9 |
| Explanation | 111.2 | 106.0 | 105.8 |
| Those three pooled | **113.5** | 107.8 | 107.1 |
| Edit (return a file with one name changed) | **337.7** | 182.4 | 180.5 |
| After a 19.9K-token prompt | 96.3 | 94.8 | 92.8 |
| Time to first token, same prompt | 11.4 s | 9.8 s | 10.2 s |
| Least VRAM free | 248 MiB | 649 MiB | 649 MiB |

A 12-task Python test with hidden checks, four rounds, high effort: patched 38 of 48, Strata 0.2.44 (default DFlash2) 41 of 48. The difference is
within chance (Fisher's exact test, p = 0.59); a test of this size would miss a small quality loss.

**Differences from the Windows profile.** `configs/rtx3060-12gb-best.json` with `--max-context 65536`, `--ple-ram-heads 0`, the draft vocabulary
`draft_vocab_latin.bin`, ISTA-DASLab's `GSQ-RCO IQ3_XXS` trunk (not the SC117 variant) and the Engram table from Unsloth's `UD-Q6_K_XL` (not `Q5_1`).
Dari was packed with Q8_0 weights and BF16 selector books for the patched engine, and Q4_0 weights with BF16 books for 0.2.44. The patched profile
keeps KV in Q4_0 and the 0.2.44 runs in INT8. Its verify windows reach 64 rows and those of 0.2.44 reach 8, which is probably most of the edit gain.
