# Zihan Xu · 徐子涵

Software engineering undergraduate (Class of 2028) interested in **GPU computing, AI infrastructure, and high-performance software systems**. I build reproducible experiments and tools to understand how computation, scheduling, and data movement affect performance.

软件工程本科生（2028 届），关注 GPU 并行计算、AI 基础设施与系统性能优化。

**Certification:** AMD ROCm™ Certified Associate

## Featured Project

### [VPO · Volumetric Projection Operators](https://github.com/zihanxu330/vpo-ops)

An open-source CPU/CUDA/HIP operator library for detecting unintended voxel intersections across independent exposures in a discrete 3D projection model.

| Validated backend | Median latency: 131 calls → 1 batch | Same-device speedup |
| --- | ---: | ---: |
| [AMD Radeon Cloud (gfx1100) · HIP (experimental) · Linux](https://github.com/zihanxu330/vpo-ops/blob/26458e02b90344e15406479e9e9f8c1e465058dc/docs/radeon.md) | 21.445 → 4.490 ms | **4.78×** |
| [NVIDIA RTX 4060 Laptop · CUDA · Windows](https://github.com/zihanxu330/vpo-ops/blob/26458e02b90344e15406479e9e9f8c1e465058dc/docs/validation.md) | 21.031 → 7.399 ms | **2.84×** |

Each reported run used 100,000 synthetic targets across 131 exposures, with 101 timed samples per path. Both execution paths matched all 608 expected ghosts in their correct exposures. Measurements cover the detector call, not the complete projection pipeline or physical display frame rate. Compare each backend with its own baseline.

[Validated snapshot](https://github.com/zihanxu330/vpo-ops/tree/rocm-validation-2026-12-26) · [Run the CPU demo](https://github.com/zihanxu330/vpo-ops/tree/rocm-validation-2026-12-26#try-it-on-a-cpu) · [Raw HIP timings](https://github.com/zihanxu330/vpo-ops/blob/26458e02b90344e15406479e9e9f8c1e465058dc/docs/hip-gfx1100.json) · [Raw CUDA timings](https://github.com/zihanxu330/vpo-ops/blob/26458e02b90344e15406479e9e9f8c1e465058dc/docs/cuda-sm89.json)

## Other projects

- [Enterprise Dispatch Platform](https://github.com/zihanxu330/enterprise-dispatch-platform) — order lifecycle, scheduling decisions and transactional worker assignment with Node.js, Express and MySQL.
- [Quant Research & Backtesting](https://github.com/zihanxu330/intelligent-data-analysis-platform) — factor research, matched-control backtests, transaction-cost analysis and an offline synthetic-data demo.
- [AI Enterprise Assistant](https://github.com/zihanxu330/ai-enterprise-assistant) — inspectable TF-IDF and keyword retrieval, source citations, a FastAPI interface and an offline mock demo.

## Areas of interest

GPU kernels · CUDA / HIP / ROCm · LLM inference and scheduling · performance measurement · reproducible research
