---
title: Recipient RTX 5080 acceptance
category: hardware verification
tags: [rtx5080, windows, basalt, qwen4, gpu, paired connection]
status: recipient test pending
model: GPT 6.2 Astra
---

# Recipient RTX 5080 acceptance

Give this page to the agent on the intended Windows x64 PC. Run it only with the recipient’s authorization and the exact approved installer, its checksum, its publisher signature instructions and its rollback instructions. [Project releases](https://github.com/PurpleIndustriesAI/RTX_5080_Qwen4_Basalt/releases) has no published installer for this candidate. Until an approved package is available, use the read only checks below.

## Read only readiness check

On the intended Windows PC, open PowerShell and run the checks below. They report Windows architecture, system RAM, the NVIDIA cards and driver, and free bytes on the volumes you actually intend to use. Use a private terminal. For each volume, enter a full path to an existing ordinary file in the intended folder. Use the actual model file if it is already there. Use a different file for package staging if it is on a different volume. The output includes no paths. If either volume cannot be resolved, record it as **Unknown** rather than checking an unrelated drive.

~~~powershell
$system = Get-CimInstance Win32_ComputerSystem -Property SystemType,TotalPhysicalMemory
$os = Get-CimInstance Win32_OperatingSystem -Property OSArchitecture
[pscustomobject]@{
    WindowsArchitecture = $os.OSArchitecture
    SystemType = $system.SystemType
    SystemRAMBytes = [uint64]$system.TotalPhysicalMemory
} | Format-List
$nvidiaSmi = Get-Command nvidia-smi.exe -CommandType Application -ErrorAction SilentlyContinue | Select-Object -First 1
if ($nvidiaSmi) {
    & $nvidiaSmi.Source '--query-gpu=name,driver_version,memory.total' '--format=csv'
    if ($LASTEXITCODE -ne 0) { 'NVIDIA enumeration: Unavailable' }
} else {
    'NVIDIA enumeration: Unavailable'
}
foreach ($role in 'Model', 'Staging') {
    $probe = Read-Host "Existing file on the ${role} volume"
    try {
        $file = Get-Item -LiteralPath $probe -ErrorAction Stop
        if ($file.PSIsContainer -or $file.Attributes -band [IO.FileAttributes]::ReparsePoint) {
            throw 'Use an ordinary file.'
        }
        $volumes = @(Get-Volume -FilePath $file.FullName -ErrorAction Stop)
        if ($volumes.Count -ne 1 -or $null -eq $volumes[0].SizeRemaining) {
            throw 'Volume unavailable.'
        }
        [pscustomobject]@{ Role = $role; FreeBytes = [uint64]$volumes[0].SizeRemaining } | Format-List
    } catch {
        [pscustomobject]@{ Role = $role; FreeBytes = 'Unknown' } | Format-List
    }
}
'Inference: Not run'
~~~

Check for Windows x64 and the desktop GeForce RTX 5080. Driver enumeration does not confirm runtime GPU selection. System RAM and GPU memory are separate; report each without applying an unverified minimum.

A new model copy needs exactly **34,384,266,513 bytes**. If the model is already present, use the [read only size and SHA256 check](README.md#download-and-verify-the-model) against [MODEL_LOCK.json](MODEL_LOCK.json). Allow separate space for temporary download files, installer staging, extracted runtime, and rollback. If those use the model volume too, count them on that volume. Use the exact future package instructions for setup space; this guide sets no install space threshold. [Microsoft Get Volume reference](https://learn.microsoft.com/en-us/powershell/module/storage/get-volume).

**Inference: Not run.** Readiness does not run an installer or a model. For an eGPU, compare PCIe link generation and width only during an approved later inference test. [NVIDIA documents](https://docs.nvidia.com/deploy/nvidia-smi/#gpu-link-information) that current link values can drop while the GPU is idle.

## Verify the approved package and inference

Proceed only once the exact approved package and its verification and rollback instructions are available.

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
