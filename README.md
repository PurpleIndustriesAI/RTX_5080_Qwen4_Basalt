# RTX 5080 Qwen4 Basalt

This repository provides the exact public Qwen4 NVFP4 model link, a Windows preparation guide, and release verification steps for the RTX 5080. **The model can be downloaded and verified now. The Windows installer has not been published.**

## Downloads

| Item | Link | Status |
| --- | --- | --- |
| Qwen4 35B A3B NVFP4 model | [Download the pinned model](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/resolve/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0/Qwen4-35B-A3B-NVFP4.basalt) · [Publisher file page](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/blob/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0/Qwen4-35B-A3B-NVFP4.basalt) | 34,384,266,513 bytes. Check it against [the model lock](MODEL_LOCK.json). |
| Windows x64 installer for this project | [Project releases](https://github.com/PurpleIndustriesAI/RTX_5080_Qwen4_Basalt/releases) | **Publication pending.** The installer will appear here after the patched Windows build and native acceptance tests pass. |
| Upstream Basalt Windows packages | [Publisher release assets](https://github.com/jesdga95/basalt/releases/expanded_assets/v0.10.0) | **Upstream reference.** Use the project installer once its verified Windows dependencies and native tests are complete. |

**Model SHA256:** `09bc931b1a7b8e2544fcc2b9d8c567f72e778fd4b4cbad0d7c21f7a74e3d07c0`

## Get ready on Windows

You can check the GPU, choose a drive, download the model, and verify its bytes now. Those checks do not install Basalt or test inference.

1. **Check the hardware.** This guide targets Windows on an x64 PC with a desktop GeForce RTX 5080. NVIDIA specifies [Blackwell and 16 GB GDDR7](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5080/) and [compute capability 12.0](https://developer.nvidia.com/cuda/gpus). Windows on ARM, the RTX 5080 Laptop GPU, other GPU models, Linux, and macOS are not covered by this package target. An external GPU enclosure is a separate test case. Driver recognition alone does not establish enclosure stability.
2. **Check that Windows sees the card.** With the NVIDIA driver installed, open PowerShell and run the commands below. Confirm the system type is x64 and the reported GPU is the intended card. Make a note of the installed driver version. Compare it with the requirements for the exact future package. The [NVIDIA driver site](https://www.nvidia.com/Download/index.aspx) is the official driver source. The CUDA version displayed by [NVIDIA SMI](https://docs.nvidia.com/deploy/nvidia-smi/) describes driver capability, not proof that a matching toolkit or application runtime is installed.
3. **Choose the download drive.** One model copy requires 34,384,266,513 bytes, about 32.02 GiB. Allow more free space for incomplete downloads, cache, and future package extraction. If two full copies share a drive, they need about 64.05 GiB before adding working space. No exact installer space or system RAM requirement has been measured. Use a volume that supports a file of this size. FAT32 cannot store it. See [Windows file system limits](https://learn.microsoft.com/en-us/windows/win32/fileio/filesystem-functionality-comparison).
   
   ~~~powershell
   (Get-CimInstance Win32_ComputerSystem).SystemType
   nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
   Get-Volume | Select-Object DriveLetter,FileSystem,SizeRemaining
   ~~~
   
   [Microsoft Get Volume reference](https://learn.microsoft.com/en-us/powershell/module/storage/get-volume). Disk space, system RAM, and VRAM are different. The model file is larger than RTX 5080 VRAM; the file size does not determine the actual allocation or measured speed.

## Download and verify the model

1. Use **Download the pinned model** above, not a URL ending in the moving publisher branch name. Save the file to the drive you checked. You do not need to download an upstream Windows installer to verify the model.
2. Save a copy of [MODEL_LOCK.json](MODEL_LOCK.json) using the **Raw** view on GitHub. Put it beside the model, keep the original filename, and open PowerShell in that folder.
3. Run the following check. It reads the existing file. It makes no network requests and starts no runtime.

   ~~~powershell
   $ErrorActionPreference = 'Stop'
   $lock = Get-Content -Raw -LiteralPath './MODEL_LOCK.json' | ConvertFrom-Json
   $model = Get-Item -LiteralPath $lock.file
   if ($model.PSIsContainer -or $model.Length -ne [int64] $lock.size_bytes) {
       throw 'Model size does not match the public pin.'
   }
   $hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $model.FullName).Hash
   if ($hash.ToLowerInvariant() -cne $lock.sha256) {
       throw 'Model SHA256 does not match the public pin.'
   }
   'Model size and SHA256 match the public pin.'
   ~~~

   Hashing reads the whole model and can take a while. The result establishes file integrity only. It does not verify runtime compatibility, security, speed, or a successful model load. See [Microsoft Get File Hash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) and the [publisher metadata](https://huggingface.co/api/models/jesdga/Qwen4-35B-A3B-Basalt/tree/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0).

## What you can install

**This project has not published a Windows installer or beta ZIP.** Repository source ZIPs are copies of documentation and configuration. They are not installable builds. An upstream archive is a publisher reference, not this project's patched Windows package. Do not substitute it for the verified package.

Once [Project releases](https://github.com/PurpleIndustriesAI/RTX_5080_Qwen4_Basalt/releases) lists an actual Windows x64 installer, check that the release describes the exact GPU and driver requirements, dependency inventory, signature verification and rollback. Follow the instructions for that exact artifact only. Compare its checksum and verify its publisher signature before running it. Until those materials exist, stop after verifying the model. The [upstream release manifest guide](https://github.com/jesdga95/basalt/blob/v0.10.0/docs/release-manifest.md) explains the difference between an upstream signature and a SHA256 check.

| Check | Status |
| --- | --- |
| Public model identity | Publisher revision, file size and SHA256 verified in the publisher metadata |
| Windows package and linked dependency inventory | Patched build and signed installer pending |
| RTX 5080 model load and one authenticated response | Native acceptance pending |
| VRAM use, system RAM, throughput, eGPU recovery and rollback | Not measured or verified for a released package |

## Troubleshooting

| If you see this | What to do |
| --- | --- |
| The GPU is missing or another card is listed | Stop at the hardware check. Review Device Manager and [NVIDIA driver support](https://www.nvidia.com/Download/index.aspx). If using an enclosure, check the enclosure maker's compatibility and connection instructions. Do not infer that another GPU is equivalent. |
| Download fails on a drive with free space | Check its file system and your browser's download and temporary folders. The 32.02 GiB model cannot fit on a FAT32 volume. A partial copy is not a model. |
| The size or hash differs | Do not load it. Make sure you saved the actual binary from the immutable link, not the file page, a pointer file, or a different revision. Download again from the pinned source and repeat both checks. |
| GitHub offers only source code or upstream assets | There is no verified install here. Use the source for review and check this project's release page later. |
| A future package reports a driver or memory error | Record the driver version and the selected GPU without sharing account or computer details. Follow the package's exact driver and rollback instructions. Do not disable authentication or dependency checks. |

## More information

1. [Release gates and limitations](RELEASE_STATUS.md)
2. [Security](SECURITY.md)
3. [Exact public model lock](MODEL_LOCK.json)
4. [Qwen 4 35B implementation and verification instructions](QWEN4_IMPLEMENTATION.md)
5. [HTML index](INDEX.html) · [Mind map](MINDMAP.html) · [LLM wiki](WIKI.md)

## Attribution and rights

Basalt is the [upstream Basalt project](https://github.com/jesdga95/basalt). The model is the Basalt maintainer's NVFP4 conversion of Qwen4 35B A3B, from the [publisher model repository](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt). The model publisher identifies its applicable upstream model terms in that repository. Model weights, bundled runtime files, NVIDIA redistributables, and third party dependencies remain subject to their own terms. Nothing here adds permission to redistribute them. The documentation was drafted and expanded with gpt-6.2-astra.
