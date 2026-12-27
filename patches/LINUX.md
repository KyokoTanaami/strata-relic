# Building on Linux

Tested on CachyOS (kernel 7.3), GCC 16.2.1, CUDA 13.5, driver 620.85.02, RTX 3060 12 GB. The performance patch compiles unchanged. One line of
upstream `v0.2.37` does not: `attn_pf_dev()` names a kernel with one template argument missing (`<1, 8, false, 16>`; the launch in the same file
uses `<1, 8, false, false, 16>`), which GCC rejects. Upstream `v0.2.44` already has the corrected line.

```bash
git clone https://github.com/Niko1221/Strata.git upstream
git -C upstream checkout 7c98495a367b22cd968bb46f0a474058dbaf377b
git -C upstream apply "$PWD/patches/custom-strata-vs-v0.2.37.patch" "$PWD/patches/linux-gcc-build-fix.patch"
cmake -S upstream/engine -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=86 \
  -DSTRATA_ENABLE_CUDA=ON -DSTRATA_PORTABLE=ON -DSTRATA_GEOMETRY=q4_lite \
  -DSTRATA_WINDOW_MAX_T=64 -DSTRATA_BUILD_TESTS=OFF -DSTRATA_Q4S=ON \
  -DSTRATA_Q6K_EXPERTS=ON -DSTRATA_NATIVE_EXPERTS=ON \
  -DSTRATA_OWN_CPU_QUANT=ON -DSTRATA_WERROR=OFF
cmake --build build --target strata --parallel
```

These parts of the patch are Windows-only and do nothing on Linux: Engram heads in RAM (`--ple-ram-heads N` is refused for N above 0, so use `0`),
ranked host memory (`STRATA_RANKED_RAM`), the promotion and resident shadow buffers (`STRATA_PROMOTION_SHADOW`, `STRATA_RESIDENT_SHADOW_MB`) and
the timer request (`STRATA_SERVE_TIMER`).

Measurements: [benchmarks/linux_rtx3060](../benchmarks/linux_rtx3060/SUMMARY.md).
