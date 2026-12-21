---
title: Recipient RTX 5080 acceptance
category: hardware verification
tags: [rtx5080, windows, basalt, qwen4, gpu, paired connection]
status: recipient test pending
model: GPT 6.2 Astra
---

# Recipient RTX 5080 acceptance

Give this page to the agent on the intended Windows x64 PC. Run it only with the recipient’s authorization and the exact approved installer, its checksum, its publisher signature instructions and its rollback instructions. [Project releases](https://github.com/PurpleIndustriesAI/RTX_5080_Qwen4_Basalt/releases) has no published installer for this candidate. Until an approved package is available, verify only the [model file](README.md#download-and-verify-the-model).

1. **Verify the package.** Match the installer checksum and publisher signature to the approved release record. Verify the installed runtime identity against that record. Stop if anything is missing or differs. Do not substitute the stock publisher ZIP.
2. **Verify the physical card.** Confirm Windows x64 and the desktop GeForce RTX 5080. Record the GPU name, driver, whether internal or in an eGPU enclosure, and the GPU that the exact Basalt runtime says it selected. [NVIDIA SMI](https://docs.nvidia.com/deploy/nvidia-smi/) can establish what the driver sees, but not which GPU the runtime actually used. Stop if runtime evidence cannot confirm the card or shows CPU only inference.
3. **Verify the model and local response.** Read the size and SHA256 of the actual model file as shown in the [Qwen guide](QWEN4_IMPLEMENTATION.md). Confirm the runtime reports that exact file loaded as `qwen4-35b-a3b`, with the selected GPU and the declared offload mode. Keep Basalt on loopback with authentication required. Verify a request without credentials is rejected, then send one authenticated request: **Reply exactly: RTX 5080 READY. Do not use tools.** Record the returned result and runtime evidence that the RTX 5080 performed inference. Do not report a match based only on GPU enumeration or the reply.
4. **Verify the paired LAN route only if intended.** Use the [approved pairing and rollback procedure](README.md#use-basalt-from-another-computer-on-your-lan). Check the intended host and exact model, one correlated authenticated client reply, and refusal for an unauthorized test client. Do not expose the Basalt API to the LAN or weaken networking or authentication. If the owner did not request paired operation, report **Not applicable**. If they did but the route is missing or unverified, report **Blocked**.
5. **Record the result.** Send the sanitized receipt to the installer provider. Use **Pass**, **Fail**, **Blocked** or **Not run** for the physical and paired results. A failed or uncertain test does not authorize changing drivers, keys, rules or app configuration. Use the exact package rollback plan if rollback is needed. Benchmark separately using the [model comparison guide](MODEL_COMPARISON.md).

## Receipt

~~~text
Package version and installer SHA256:
Runtime revision and publisher signature result:
Windows architecture, GPU name, driver and internal or eGPU:
Runtime confirmed GPU and offload mode:
Model ID, file size and SHA256:
Unauthenticated request result:
Authenticated request result and GPU evidence:
Physical RTX 5080 acceptance:
Paired LAN acceptance and sanitized correlation, or Not applicable:
Stop reason or next approved action:
~~~

Omit device identifiers, hostnames, IP addresses, local paths, credentials and raw logs from anything shared. A local pass proves only the tested package and setup; it implies neither a throughput figure nor universal eGPU compatibility.
