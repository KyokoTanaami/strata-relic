# Attribution

The engine patch derives from [Niko1221/Strata](https://github.com/Niko1221/Strata/tree/v0.2.37) under the [MIT license](LICENSE). Upstream copyright and license terms remain in effect. The patch modifies the Windows CUDA build, inference, cache placement and drafting code.

- [Qwen](https://huggingface.co/Qwen/Qwen4-35B-A3B) published the target model. [SC117](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-Strata) provided the prepared variant used in the tests.
- [ISTA-DASLab](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) published GSQ-RCO quantization results. [Unsloth](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/blob/main/engram/README.md) measured Engram formats.
- [RadixArk](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2) published the original drafter. [dari-ai](https://huggingface.co/dari-ai/Qwen4-35B-A3B-DFlash2-Agent) provided the fine-tuning base. [Inco AI](https://huggingface.co/incoai/Qwen4-35B-A3B-DFlash2) provided the screening comparison. Thanks also to Quadrillion.
- The training methods draw on [TVP](https://arxiv.org/abs/2611.00588), [D-PAL](https://arxiv.org/abs/2610.28355), [D-REAL](https://arxiv.org/abs/2611.10432) and [the strict selector proposal](https://github.com/vllm-project/speculators/pull/1217).

Model weights are distributed separately under their own licenses. Training examples came from [shisuiki/Qwen4-35B-A3B-Traces](https://huggingface.co/datasets/shisuiki/Qwen4-35B-A3B-Traces).
