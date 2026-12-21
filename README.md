# RTX 5080 Qwen4 Basalt

**Release status: documentation and model pin only. No Windows installer, runtime, or beta ZIP is available from this repository.** The patched Windows dependency build and native acceptance have not been completed. This repository documents a target, not a working installation.

## Downloads

| Item | Link | Status |
| --- | --- | --- |
| Qwen4 35B A3B NVFP4 model | [Download the pinned model](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/resolve/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0/Qwen4-35B-A3B-NVFP4.basalt) · [Publisher file page](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/blob/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0/Qwen4-35B-A3B-NVFP4.basalt) | 34,384,266,513 bytes. Check it against [the model lock](MODEL_LOCK.json). |
| Windows x64 installer for this project | [Project releases](https://github.com/PurpleIndustriesAI/RTX_5080_Qwen4_Basalt/releases) | **Not published.** Await the patched Windows build and native acceptance. |
| Upstream Basalt Windows packages | [Publisher release assets](https://github.com/jesdga95/basalt/releases/expanded_assets/v0.10.0) | **Reference only.** The stock package does not contain this project's verified Windows dependency closure. Do not use it as a substitute for the pending installer. |

**Model SHA256:** `09bc931b1a7b8e2544fcc2b9d8c567f72e778fd4b4cbad0d7c21f7a74e3d07c0`

The target is Windows x64, an NVIDIA GeForce RTX 5080, Basalt, and the publisher's Qwen4 35B A3B NVFP4 model. NVIDIA lists the RTX 5080 as [Blackwell with 16 GB GDDR7](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5080/) and [CUDA compute capability 12.0](https://developer.nvidia.com/cuda/gpus). The model artifact is 34.38 GB on disk. Model file size is not the same as VRAM usage, and we have not measured memory fit, offload, throughput, or eGPU stability on this target. Do not assume the entire model fits in 16 GB VRAM.

## Contents

1. [Release gates and limitations](RELEASE_STATUS.md)
2. [Security](SECURITY.md)
3. [Exact public model lock](MODEL_LOCK.json)
4. [Qwen 4 35B implementation and verification instructions](QWEN4_IMPLEMENTATION.md)
5. [HTML index](INDEX.html) · [Mind map](MINDMAP.html) · [LLM wiki](WIKI.md)

If you already have the exact public model artifact, use the size and SHA256 in the lock before moving it into a reviewed runtime. The lock points to the immutable publisher revision, not the moving main branch. The upstream artifact is not bundled and its presence does not demonstrate compatibility.

## Attribution and rights

Basalt is the [upstream Basalt project](https://github.com/jesdga95/basalt). The model is the Basalt maintainer's NVFP4 conversion of Qwen4 35B A3B, from the [publisher model repository](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt). The model publisher identifies its applicable upstream model terms in that repository. Model weights, bundled runtime files, NVIDIA redistributables, and third party dependencies remain subject to their own terms. Nothing here adds permission to redistribute them. The documentation was drafted with gpt-6.2-astra.
