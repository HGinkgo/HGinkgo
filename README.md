# Hi, I'm Pengfei He 👋

<p align="justify">I am an M.S. student at the University of Electronic Science and Technology of China (UESTC), focused on LLM inference systems. I am currently an <strong>AI Infra Intern at Enflame Technology</strong>&nbsp;<a href="https://www.enflame-tech.com/"><img src="./assets/enflame-logo.svg" height="20" alt="Enflame Technology logo"></a>.</p>

## Work Focus

<p align="justify"><strong>LLM inference engine development</strong>, focused on runtime execution, serving, parallel inference, and performance optimization, with growing interests in RL infrastructure and agentic RL.</p>

## Selected Projects

| Project | Description |
| --- | --- |
| [LLM-Serve](https://github.com/HGinkgo/LLM-Serve) | A single-node LLM inference runtime exploring Paged KV Cache, continuous batching, chunked prefill, admission control, CUDA Graph, speculative decoding, AWQ quantization, and experimental dual-GPU Prefill/Decode separation with shared-KV transport. |
| [EchoBench](https://github.com/HGinkgo/EchoBench) | A production-traffic recorder, replay, and benchmarking tool for vLLM and SGLang, with multi-turn agent, tool-call, multimodal, and controlled prefix-cache workloads. |
| [HunyuanOCR-ncnn](https://github.com/HGinkgo/HunyuanOCR-ncnn) | A pure C++17 runtime for HunyuanOCR 1.5 using pnnx and ncnn, with dynamic vision input, KV-cache decoding, JSONL batching, CPU/Vulkan backends, and dimension-aware GEMM/GEMV routing. See the [public technical report](https://github.com/Tencent/ncnn/discussions/6808). |
| [SeedVR2-ncnn](https://github.com/HGinkgo/SeedVR2-ncnn) | Completed C++/ncnn/Vulkan implementation of SeedVR2 for image and video enhancement, including custom operators, staged graph execution, and fixed-shape GPU validation. See the [public technical report](https://github.com/Tencent/ncnn/discussions/7004). |
| [LLM-Kernels](https://github.com/HGinkgo/LLM-Kernels) | CUDA and Triton implementations of LLM inference operators with correctness tests, benchmarks, profiling, and optimization notes. |
| [riscv-memcpy-memset-opt](https://github.com/HGinkgo/riscv-memcpy-memset-opt) | RV64GC `memcpy` and `memset` optimizations using scalar unrolling, RVV 1.0, and Zicboz. |

## Open Source Contributions

| Community | Contributions |
| --- | --- |
| <img src="https://github.com/kvcache-ai.png?size=40" width="20" alt="Mooncake logo"> **[Mooncake](https://github.com/kvcache-ai/Mooncake)** | Contributed Mooncake Store allocator benchmarking work, including a [merged fragmentation benchmark](https://github.com/kvcache-ai/Mooncake/pull/2340). |
| <img src="https://github.com/InfiniTensor.png?size=40" width="20" alt="InfiniTensor logo"> **[InfiniTensor](https://github.com/InfiniTensor)** | Submitted MXFP8/NVFP4 quantization and dequantization implementations to [Learning-CUDA](https://github.com/InfiniTensor/Learning-CUDA), including CPU references and GPU kernels ([PR #82](https://github.com/InfiniTensor/Learning-CUDA/pull/82)). |
| <img src="https://github.com/Tencent.png?size=40" width="20" alt="Tencent logo"> **[ncnn](https://github.com/Tencent/ncnn)** | Developed [HunyuanOCR-ncnn](https://github.com/HGinkgo/HunyuanOCR-ncnn) and [SeedVR2-ncnn](https://github.com/HGinkgo/SeedVR2-ncnn), community implementations for deploying Tencent models through the pnnx/ncnn toolchain. See the [HunyuanOCR report](https://github.com/Tencent/ncnn/discussions/6808) and [SeedVR2 report](https://github.com/Tencent/ncnn/discussions/7004). |
