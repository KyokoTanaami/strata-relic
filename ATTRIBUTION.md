# Attribution

I based the engine, launcher model reader, WebUI and API server on [Niko1221/Strata v0.2.47](https://github.com/Niko1221/Strata/tree/03bfd7fa6b43cb5cde8f060b01ffb526eda0d7b3). I modified cache sizing, verification, prefill settings and local startup. The upstream MIT text follows below.

## Engineering credits

- I adapted the paired Q6_K partial reduction and Q8_0 row scheduling ideas from [@Dawn-horn](https://github.com/Dawn-horn), [#12484](https://github.com/Niko1221/Strata/pull/12484) and [#12482](https://github.com/Niko1221/Strata/pull/12482). The guarded SM 86 dispatch differs from the original Ada work.
- I adapted the GDN dispatch from [@klosixgaming-arch](https://github.com/klosixgaming-arch), [#11831](https://github.com/Niko1221/Strata/pull/11831).
- [@sudoingX](https://github.com/sudoingX/llama.cpp/commit/8326b562193de2755c46e908ac4809fec089aa58) inspired the few-column reuse experiments. I wrote the kernels for Strata.
- [@muazkadan](https://github.com/muazkadan) contributed the earlier Linux GCC fix, build notes and RTX 3060 results.
- I included [@VitalyAnkh's streaming changes, #10915](https://github.com/Niko1221/Strata/pull/10915) in the portable server. They enable TCP_NODELAY, drain queued speculative tokens and combine the last SSE frames. I kept the v0.2.47 HTTP/1.1 chunked framing.

## Models and runtime

I tested Qwen4-35B-A3B with SC117's prepared trunk, ISTA-DASLab GSQ-RCO quantization, Unsloth Q5_1 Engram and the dari-ai DFlash2 drafter. The optional download uses my Universal Stage 1 pack. Qwen, RadixArk, Inco AI and Quadrillion contributed to the underlying model ecosystem. Weights are separate and retain their own licenses.

I bundle CPython 3.12.10, Jinja2 3.1.6, MarkupSafe 3.0.3, regex 2026.9.10, psutil 7.2.2 and NVIDIA cuBLAS for CUDA 13 in the Windows archive. The Python and dependency license notices are under `python/`. NVIDIA's [CUDA Toolkit license](https://docs.nvidia.com/cuda/eula/index.html) applies to its runtime components. The MIT terms below cover Strata.

## Strata license

MIT License

Copyright (c) 2026 Niko1221 and the Strata contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
