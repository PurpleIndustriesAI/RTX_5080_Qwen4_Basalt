---
title: Qwen4 and GLM 5.3 Flash on RTX 5080
category: models and benchmark planning
tags: [qwen4, glm, basalt, rtx5080, benchmark, inference]
status: source comparison only
model: GPT Astra subagent
---

# Qwen4 and GLM 5.3 Flash on RTX 5080

**Use Qwen4 for routine work on Basalt.** Keep private records and chat compaction on your approved machine. Measure concurrency there rather than promising a capacity. Use GLM 5.3 Flash as an optional second opinion when a difficult coding or reasoning task needs independent review. Call a hosted model only by explicit choice, using approved nonsensitive material. Do not forward private records, full chat history, credentials or retrieved tools and files when you escalate. Review the provider’s retention and access terms separately.

## Hardware fit

The [Qwen publisher model card](https://huggingface.co/Qwen/Qwen4-35B-A3B) identifies the Apache 2.0 Qwen4 35B A3B release. [Z.ai’s model card](https://huggingface.co/zai-org/GLM-5.3-Flash) and [API guide](https://docs.z.ai/guides/vlm/glm-5.3-flash) identify GLM 5.3 Flash, its MIT model release, and the hosted route. Both are mixture of experts models: active parameter count describes which model weights are used for a token, not the complete set of weights the runtime must make available.

| Weight estimate, decimal GB | Qwen4 35B A3B | GLM 5.3 Flash |
| --- | ---: | ---: |
| Total and active parameters | 35B total, about 3B active | 320B total, about 18B active |
| BF16, two bytes per parameter | 70 GB | 640 GB |
| FP8, one byte per parameter | 35 GB | 320 GB |
| Uniform 4 bit, half a byte per parameter | 17.5 GB | 160 GB |

These are calculations from rounded parameter counts, not actual downloads or memory measurements. Decimal GB and binary GiB differ. The 4 bit rows are about 16.30 GiB and 149.01 GiB before scales, mixed precision tensors, runtime buffers and the attention cache. The [desktop RTX 5080](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5080/) has 16 GB of GDDR7. Neither estimated weight set fits entirely within its VRAM. The project’s exact Qwen4 [Basalt model file](MODEL_LOCK.json) is 34,384,266,513 bytes on disk, about 32.02 GiB; the file size is not its VRAM allocation. Qwen remains the smaller local candidate, with usable GPU offload, system RAM and concurrency still to measure. This project has not verified a GLM Basalt build, local GLM offload, or either complete model running on this RTX 5080 package.

## Hosted reference

Checked December 21, 2026. These are provider listings or published scorecards, not results from Basalt or a matched run.

| Published reference | Qwen4 35B A3B | GLM 5.3 Flash |
| --- | --- | --- |
| [OpenRouter comparison](https://openrouter.ai/compare/qwen/qwen4-35b-a3b/z-ai/glm-5.3-flash), USD per million input and output tokens | $0.020 input and $0.150 output | $0.042 input and $0.184 output |
| Artificial Analysis Intelligence Index | [24 with Xhigh effort](https://artificialanalysis.ai/models/qwen4-35b-a3b) | [26 with Max effort](https://artificialanalysis.ai/models/glm-5-3-flash) |

Prices vary by provider and configuration. The two scorecard entries use different effort settings; the difference is not a percentage or a forecast for your tasks. The OpenRouter comparison did not provide reproducible p50 latency or throughput values when checked, so no provider speed pair is quoted. Hosted context limits, provider tool support and the separate FlashX service do not establish what an approved Basalt build can do on this GPU.

## Recipient benchmark on the intended machine

The [recipient agent checklist](RECIPIENT_ACCEPTANCE.md) establishes hardware acceptance first. Benchmark only after that exact package passes the local RTX 5080 inference check. Windows package verification, a result from another GPU or a hosted API score does not substitute for either result.

1. Admit the exact Windows package and Qwen weight identity first. Record GPU, driver, system RAM, runtime revision, model digest, quantization, offload mode, cache and context limits. A GLM local row needs a separately checked artifact and backend; if it cannot load, report the exact refusal or resource limit. Report remote GLM in a separate API result table.
2. Use identical synthetic data, tool schemas, prompt and completion budgets where the tokenizers permit. Record actual token counts for each model, reasoning effort, context, batch and concurrency. Test representative routine chat, compaction, hard coding review, and structured output. Give tool tasks an inert fixture and score valid arguments, exact expected action, refusal when required, and task completion. Do not provide real tools or data.
3. Separate cold model load from warm inference. Record time to first token, prompt evaluation rate, steady output rate, peak VRAM and host RAM, and task pass rate. Run multiple trials, report sample count, median and tail, and note errors, timeouts, cache conditions and replays. For concurrency, record aggregate and individual latency separately. Do not infer speed from active parameter counts or theoretical weight size.
4. Compare only rows with the same route, hardware, runtime and test conditions. Keep elapsed time, model quality, measured local resource use and API billing in separate columns. Keep raw test inputs synthetic and omit private data, endpoints, credentials and provider tokens from receipts. See the [Qwen implementation guide](QWEN4_IMPLEMENTATION.md) and [release gates](RELEASE_STATUS.md).

**Status:** This comparison adds no model, runtime, installer, deployment or measured RTX 5080 result.
