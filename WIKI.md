---
title: RTX 5080 Qwen4 Basalt
category: release verification
tags: [basalt, qwen4, glm, benchmarks, windows, rtx5080, dependency review]
status: documentation only
model: GPT 6.2 Astra
---
# LLM wiki

Start at [README](README.md). The [model lock](MODEL_LOCK.json) records publisher metadata. The [Windows release gates](RELEASE_STATUS.md) cover package, signature, install and rollback evidence, and the separate paired connection check. The [recipient checklist](RECIPIENT_ACCEPTANCE.md) covers physical RTX 5080 inference and paired LAN on the intended setup if requested. Use the [Qwen implementation guide](QWEN4_IMPLEMENTATION.md) only after the prerequisites are met. [Security](SECURITY.md) describes admission and further disclosure. See the [mind map](MINDMAP.html) for the relationship among source, model, runtime and acceptance.

[Model comparison](MODEL_COMPARISON.md) separates the Qwen4 baseline, optional GLM review, estimated weight sizes, hosted references and the recipient benchmark after physical GPU acceptance.

[Muse Glimmer comparison](MUSE_GLIMMER_COMPARISON.md): public developer model cards, Basalt memory estimates, anecdotal speed, and separate local quality acceptance. No hardware measurements recorded.
