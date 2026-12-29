# Hi, I'm Pengfei He 👋

M.S. student at UESTC and AI Infra Intern at Enflame Technology&nbsp;<a href="https://www.enflame-tech.com/"><img src="./assets/enflame-logo.svg" height="20" alt="Enflame Technology logo"></a>.

I focus on LLM inference and agentic RL.

## Open Source Contributions

**[sglang-plugin-FL](https://github.com/flagos-ai/sglang-plugin-FL)**
- Added SGLang 0.5.18 compatibility for the Enflame GCU backend. [#210](https://github.com/flagos-ai/sglang-plugin-FL/pull/210)

**[kvcached](https://github.com/ovg-project/kvcached)**
- Fixed a SGLang 0.5.15 scheduler crash during idle Mamba checks and added cross-version regression tests. [#806](https://github.com/ovg-project/kvcached/pull/806)

**[AReno](https://github.com/inclusionAI/AReno)**
- Shared prompt KV across rollout samples to reduce repeated prefill and memory usage. [#702](https://github.com/inclusionAI/AReno/pull/702)
- Added a Gymnasium interface for multi-turn rollouts. [#706](https://github.com/inclusionAI/AReno/pull/706)
- Fused vocabulary projection and log-probability computation to reduce training memory usage. [#701](https://github.com/inclusionAI/AReno/pull/701)

**[Mooncake](https://github.com/kvcache-ai/Mooncake)**
- Added a fragmentation benchmark for the Mooncake Store memory allocator. [#2340](https://github.com/kvcache-ai/Mooncake/pull/2340)

**[InfiniTensor / Learning-CUDA](https://github.com/InfiniTensor/Learning-CUDA)**
- Implemented MXFP8/NVFP4 quantization and dequantization, with CPU references and GPU kernels. [#82](https://github.com/InfiniTensor/Learning-CUDA/pull/82)

## Selected Projects

- **[LLM-Serve](https://github.com/HGinkgo/LLM-Serve)**\
  A single-node LLM inference runtime with paged KV cache, continuous batching, and experimental prefill/decode separation.

- **[EchoBench](https://github.com/HGinkgo/EchoBench)**\
  Request recording, replay, and benchmarking for vLLM and SGLang, including multi-turn and controlled prefix-cache workloads.

- **[SeedVR2-ncnn](https://github.com/HGinkgo/SeedVR2-ncnn)**\
  C++/ncnn/Vulkan inference for image and video enhancement, with custom Vulkan operators and DiT memory optimizations. [Technical report](https://github.com/Tencent/ncnn/discussions/7004)

- **[HunyuanOCR-ncnn](https://github.com/HGinkgo/HunyuanOCR-ncnn)**\
  C++/ncnn inference for HunyuanOCR 1.5, supporting CPU and Vulkan backends. [Technical report](https://github.com/Tencent/ncnn/discussions/6808)

More projects · [LLM-Kernels](https://github.com/HGinkgo/LLM-Kernels) · [RISC-V memcpy/memset](https://github.com/HGinkgo/riscv-memcpy-memset-opt)
