---
title: Muse Glimmer 1.5 30B compared with Qwen4 35B A3B
category: Local inference benchmark research
tags: [Muse-Glimmer, Qwen4, Basalt, DFlash2, eGPU, RTX5080, quantization, measurement]
date: 2026-12-25
model_author: OpenAI assistant with Astra review
status: source research, no physical benchmark
---

# Muse Glimmer 1.5 30B and Qwen4 35B A3B

Independent educational research notes, not endorsed by the model developers or source creator.

## Report from Threads

[Original public post](https://www.threads.com/@aeonfxphoto/post/DhXeJgmFBbh), read December 25, describes a single HTML snake game task. The caption provides these three distinct configurations; the associated screenshots were obscured by a login overlay and not independently examined.

| Reported configuration | Avg tokens/s | Peak tokens/s | Wall time | Output lines |
| --- | ---: | ---: | ---: | ---: |
| llama.cpp, Muse Glimmer 1.5 30B IQ3 variant | 31 | 32 | 150 s | 292 |
| llama.cpp with DFlash2 | 61 | 75 | 84 s | 340 |
| Basalt with DFlash2, Muse Glimmer 1.5 30B Unbound STQ 3.00bpw attention 3.50 | 125 | 242 | 85 s | 636 |

Arithmetic from the caption only: 61/31 = 1.97x and 125/31 = 4.03x on reported average generation rate; 125/61 = 2.05x. Relative to 150 seconds, 84/85 seconds is about 44%/43% shorter. The Basalt run used almost the same time as the second run with about 1.87x as many lines. Lines are not correctness or model quality. The author mentioned a differing reasoning setting; hardware, token counts, engine versions, draft acceptance, memory, context, quantization equivalence and actual program quality are unknown. None of these figures establish RTX 5080, eGPU or Qwen4 performance.

## Published model comparison

| Attribute | Muse Glimmer 1.5 30B | Qwen4 35B A3B |
| --- | --- | --- |
| Architecture | Dense, approximately 29.6B including vision, 52 layers | Mixture of experts, approximately 35B with ~3B activated plus separately described ngram embedding and MTP, 256 routed experts |
| Context | Developer reports 1M+ | Developer reports 1,048,576 |
| Terms | Apache 2.0 model card | Apache 2.0 model card |
| Local artifact | Basalt maintainer's standard STQ 3.00 text pack 10.47 GiB, full pack 13.86 GiB with draft and vision included | Existing pinned NVFP4 pack 34,384,266,513 bytes; maintainer describes expert spill to host RAM on 16 GB |
| Evidence | Standard pack metadata, not the exact modified variant in the social post | Repository publisher pin, physical hardware result pending |

Primary sources: [Meta model card](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B), [Qwen exact model card](https://huggingface.co/Qwen/Qwen4-35B-A3B), [Basalt Muse documentation](https://github.com/jesdga95/basalt/blob/main/docs/models/museglimmer.md), [Qwen Basalt model card](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt), and [Basalt Qwen documentation](https://github.com/jesdga95/basalt/blob/main/docs/models/qwen4-35b-a3b.md).

Meta's published xhigh comparison reports Muse vs Qwen4 results of 74.1 vs 63.0 (DeepSWE v1.1), 26.2 vs 16.1 (FrontierCode AA 2.0), and 34.9 vs 21.2 (Terminal Bench 4.1). These are developer reported, not an evaluation of the low precision local packs. Reported output tokens per task were 66.2K vs 205.1K. Do not extrapolate this to all tasks or hardware. The standard Muse pack includes roughly 1.74 GiB DFlash2 and 1.61 GiB vision weights; the maintainer describes a 16 GB configuration, but disk size is not measured peak VRAM and cache/offload/vision change actual requirements. Model-specific draft compatibility must be independently checked; [Meta draft documentation](https://dev.meta.ai/docs/muse-glimmer/spec-decode).

My research takeaway: Muse looks like a worthwhile benign coding candidate to evaluate alongside the locked Qwen baseline, especially on constrained VRAM. Its documented standard smaller pack may reduce offload pressure; the actual quantized quality and speed are not established. Keep Qwen4 as the current default until a controlled comparison passes.

## Controlled native/eGPU comparison

Only prepare an authorized local test with exact admitted artifacts and safe storage; no download, install, driver change or test has been performed here. Compare the same physical card in each available configuration rather than treating a different GPU as equivalent. Record card, host RAM, CPU, OS, driver, connection protocol and negotiated link width/speed, runtime, model and draft digests, quantization, context and KV cache settings, reasoning budget, sampler, prompt and output token count, warm/cold state. Use the same benign coding exercise set, tests and outcome rubric across models, with at least three repeated runs per condition. Report time to first token, prefill and decode separately, end-to-end wall time, peak VRAM and host RAM, accepted speculative tokens and functional test pass rate. Distinct tokenizers and longer programs make raw token rate and line counts insufficient by themselves. Keep actual native and eGPU result rows empty until independently measured.

## Qwen 4 35B implementation guidance

Keep the existing Qwen pin unchanged. Before any future experiment, identify exact model/draft/engine versions and preserve rollback. Use fictional tasks with no private data, harmful requests or external actions. Return a per-configuration receipt with exact hardware and metadata, actual numeric measurements, correct program/test results, source links, missing evidence and next action. Do not convert a community caption, model card score, disk size or synthetic test into native hardware acceptance.
