# RTX 5080 Qwen4 Basalt

This repository provides the exact public Qwen4 NVFP4 model link, a Windows preparation guide, and release verification steps for the RTX 5080. **The model can be downloaded and verified now. Windows installer publication is pending. Physical RTX 5080 acceptance is a separate test for the recipient.**

## Original repositories and downloads

- **Basalt:** [Original repository](https://github.com/jesdga95/basalt) · [Stock release v0.10.0 and source archive](https://github.com/jesdga95/basalt/releases/tag/v0.10.0) · [Stock Windows x64 ZIP](https://github.com/jesdga95/basalt/releases/download/v0.10.0/basalt-v0.10.0-windows-x64.zip). The publisher provides a [release manifest](https://github.com/jesdga95/basalt/releases/download/v0.10.0/release.json), a [Minisign signature](https://github.com/jesdga95/basalt/releases/download/v0.10.0/release.json.minisig) and [verification instructions](https://github.com/jesdga95/basalt/blob/v0.10.0/docs/release-manifest.md). Use these stock files as publisher references. This project's Windows installer and the recipient's RTX 5080 test have separate release checks.
- **Qwen4 model:** [Publisher repository](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) · [Download the pinned model](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/resolve/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0/Qwen4-35B-A3B-NVFP4.basalt) · [Size and checksum](MODEL_LOCK.json). Download this model data file and verify its size and checksum.
- **Core Bot:** [Public source repository](https://github.com/PurpleIndustriesAI/Core_Bot) · [Source prerelease v0.6.0](https://github.com/PurpleIndustriesAI/Core_Bot/releases/tag/v0.6.0) · [Original OpenMausBot upstream](https://github.com/milind-soni/OpenMausBot). These public links provide source code for review. A signed Windows installer is a separate deliverable. The original Core Bot code is all rights reserved; OpenMausBot and retained excerpts have their own terms. See the [Core Bot notices](https://github.com/PurpleIndustriesAI/Core_Bot/blob/b654dcc3cd9aa7644dcc62f744fdb1140a52aeb1/THIRD_PARTY_NOTICES.md) before redistribution.
- **Linger:** [Original repository](https://github.com/simplexai-labs/linger) · [Official desktop beta downloads](https://github.com/simplexai-labs/linger/releases/tag/desktop-v0.2.7). The publisher identifies the Windows installer as unsigned. The links provide stock Linger. Managed bridge and package testing are separate.
- **Optional desktop and device tools:** [Sunshine source](https://github.com/SunshineStream/Sunshine) and [downloads](https://github.com/SunshineStream/Sunshine/releases) for the streaming host; [Moonlight source](https://github.com/moonlight-stream/moonlight-qt) and [downloads](https://github.com/moonlight-stream/moonlight-qt/releases) for its client; [KDE Connect desktop source](https://invent.kde.org/network/kdeconnect-kde) and [official downloads](https://kdeconnect.kde.org/download.html) for device features such as clipboard and file transfer. The custom RAC paired AI relay is a separate component.

## Downloads

| Item | Link | Status |
| --- | --- | --- |
| Qwen4 35B A3B NVFP4 model | [Download the pinned model](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/resolve/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0/Qwen4-35B-A3B-NVFP4.basalt) · [Publisher file page](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/blob/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0/Qwen4-35B-A3B-NVFP4.basalt) | 34,384,266,513 bytes. Check it against [the model lock](MODEL_LOCK.json). |
| Windows x64 installer for this project | [Project releases](https://github.com/PurpleIndustriesAI/RTX_5080_Qwen4_Basalt/releases) | **Publication pending.** Build, signature, Windows install and rollback checks are separate from physical RTX 5080 acceptance. See the [release gates](RELEASE_STATUS.md). |
| Upstream Basalt Windows packages | [Publisher release assets](https://github.com/jesdga95/basalt/releases/expanded_assets/v0.10.0) | **Upstream reference.** Use only an approved installer that matches the [release gates](RELEASE_STATUS.md). |

**Model SHA256:** `09bc931b1a7b8e2544fcc2b9d8c567f72e778fd4b4cbad0d7c21f7a74e3d07c0`

## Qwen4 and GLM 5.3 Flash

Keep Qwen4 35B A3B as the Basalt default for routine work, private records and chat compaction. For a hard reasoning or coding task, try GLM 5.3 Flash as an optional second opinion using only approved, nonsensitive input. Use a separate approved GLM service for that comparison.

The desktop RTX 5080 has 16 GB of VRAM. At a uniform four bits per parameter, each model’s full weights exceed that capacity before overhead. See the [model comparison and benchmark plan](MODEL_COMPARISON.md) for calculated weight sizes, dated hosted prices, published quality scores and how the recipient can measure performance on the physical card.

## Get ready on Windows

You can check the GPU, choose a drive, download the model, and verify its bytes now. Installation and inference have separate checks.

1. **Check the hardware.** This guide targets Windows on an x64 PC with a desktop GeForce RTX 5080. NVIDIA specifies [Blackwell and 16 GB GDDR7](https://www.nvidia.com/en-us/geforce/graphics-cards/50-series/rtx-5080/) and [compute capability 12.0](https://developer.nvidia.com/cuda/gpus). Windows on ARM, the RTX 5080 Laptop GPU, other GPU models, Linux, macOS, and external GPU enclosures need separate verification. Test enclosure stability separately from driver detection.
2. **Check that Windows sees the card.** With the NVIDIA driver installed, open PowerShell and run the commands below. Confirm the system type is x64 and the reported GPU is the intended card. Make a note of the installed driver version. Compare it with the requirements for the exact future package. The [NVIDIA driver site](https://www.nvidia.com/Download/index.aspx) is the official driver source. The CUDA version displayed by [NVIDIA SMI](https://docs.nvidia.com/deploy/nvidia-smi/) describes driver capability. Confirm the toolkit and application runtime separately.
3. **Choose the download drive.** One model copy requires 34,384,266,513 bytes, about 32.02 GiB. Allow more free space for incomplete downloads, cache, and future package extraction. If two full copies share a drive, they need about 64.05 GiB before adding working space. Exact installer space and system RAM requirements await measurement. Choose a volume that supports a file of this size. The FAT32 file size limit is about 4 GiB. See [Windows file system limits](https://learn.microsoft.com/en-us/windows/win32/fileio/filesystem-functionality-comparison).
   
   ~~~powershell
   (Get-CimInstance Win32_ComputerSystem).SystemType
   nvidia-smi --query-gpu=name,driver_version,memory.total --format=csv
   Get-Volume | Select-Object DriveLetter,FileSystem,SizeRemaining
   ~~~
   
   [Microsoft Get Volume reference](https://learn.microsoft.com/en-us/powershell/module/storage/get-volume). Disk space, system RAM, and VRAM are different. The model file is larger than RTX 5080 VRAM; measure memory allocation and speed with the actual runtime.

## Download and verify the model

1. Use **Download the pinned model** above to retrieve the exact publisher revision. Save the file to the drive you checked. Verify the model with the lock file and the command below.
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

   Hashing reads the whole model and can take a while. The result verifies the file's size and checksum. Runtime compatibility, security, performance, and model loading each need separate checks. See [Microsoft Get File Hash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash) and the [publisher metadata](https://huggingface.co/api/models/jesdga/Qwen4-35B-A3B-Basalt/tree/9d50f2fabe6d78389e9ad26c013ac9d2bb45edd0).

## What you can install

**Project installer and beta ZIP publication are pending.** GitHub source ZIPs provide documentation and configuration for review. Stock archives serve as publisher references. For this project's install, use only the verified package from Project releases.

Once [Project releases](https://github.com/PurpleIndustriesAI/RTX_5080_Qwen4_Basalt/releases) lists an actual Windows x64 installer, check that the release describes the exact GPU and driver requirements, dependency inventory, signature verification and rollback. Follow the instructions for that exact artifact only. Compare its checksum and verify its publisher signature before running it. Until those materials exist, stop after verifying the model. The [upstream release manifest guide](https://github.com/jesdga95/basalt/blob/v0.10.0/docs/release-manifest.md) explains the difference between an upstream signature and a SHA256 check.

| Check | Status |
| --- | --- |
| Public model identity | Publisher revision, file size and SHA256 verified in the publisher metadata |
| Windows build, signature, install and rollback | Build, signature, install and rollback receipts pending |
| Paired connection included in the package | A real, independently accepted Core Bot or Linger paired connection is required for the combined package |
| Physical RTX 5080 model load and one authenticated response | Recipient test pending |
| VRAM use, system RAM, throughput and eGPU recovery | Measurements pending on the recipient’s hardware |

Give the [recipient agent checklist](RECIPIENT_ACCEPTANCE.md) to the agent on the intended PC. It distinguishes verification of the Windows package from evidence that it uses the physical RTX 5080. Use the intended physical RTX 5080 for that hardware test.

## Use Basalt from another computer on your LAN

The inference host runs Basalt and holds the verified model. The second computer runs the agent. Remote Access Core (RAC) desktop control is optional for managing the host. Verify model access separately from remote desktop, clipboard, and file transfer. For Core Bot, use the separate RAC paired AI channel over your trusted LAN.

| Role | Verified design | Ready here? |
| --- | --- | --- |
| Windows x64 RTX 5080 inference host | Basalt serves the approved model on host loopback at `127.0.0.1:8080/v1`. Do not bind this API to the LAN. | Windows installer publication pending. Physical RTX 5080 acceptance is a separate recipient check. |
| Windows Core Bot client | The reviewed Core Bot route uses its own RAC client loopback connector at `127.0.0.1:18080`. The relay authenticates both devices with TLS and Core Bot verifies the pinned host and exact model. | [Core Bot source](https://github.com/PurpleIndustriesAI/Core_Bot/tree/b654dcc3cd9aa7644dcc62f744fdb1140a52aeb1) and [source release](https://github.com/PurpleIndustriesAI/Core_Bot/releases/tag/v0.6.0) are public. The release contains source code. A separate [Core Bot test receipt](https://github.com/PurpleIndustriesAI/Core_Bot/blob/b654dcc3cd9aa7644dcc62f744fdb1140a52aeb1/Docs/windows-launch-and-basalt.md) records one isolated paired text test. The combined RTX 5080 package and native tools require their own checks. |
| Public Linger client | Stock Linger documents an OpenAI Chat connection to an approved HTTPS endpoint. This is separate from the Core Bot RAC AI channel. | [Official Linger desktop beta](https://github.com/simplexai-labs/linger/releases/tag/desktop-v0.2.7) is available from its publisher. The Windows installer is unsigned. Use an independently approved existing installation. Linger integration testing for this RTX 5080 package is pending. |

### Pair the inference host and client

Use these steps only after you have reviewed host and client packages for your exact devices. To follow the Core Bot route today, use the published source guide and an independently reviewed RAC AI relay and connector you already have. Obtain those components separately.

1. **On the AI host**, verify the model file as above, then use the instructions for the exact approved Basalt build. Keep the API on host loopback port `8080` and keep any separate dashboard on loopback too. Require an API key from a protected file owned by the service user. Do not paste the key into prompts, URLs, command arguments or logs. Wait until the dashboard or an authorized read shows that the model is loaded. Use the [Basalt reference for listener and key settings](https://github.com/jesdga95/basalt/blob/709fb5ca2d3234f30a9f01b84123f81e82a93a6e/docs/configuration/index.md#server).
2. **Pair the devices through RAC.** Verify the intended host certificate against a trusted value, then grant only the named client device access to this model using the approved AI pairing controls. Do not reuse a different device's grant or key. Confirm the relay uses the reviewed port `18443/TCP` for this Core Bot route. Enable remote inference only in the intended client's approved profile. The [Core Bot pairing and key guide](https://github.com/PurpleIndustriesAI/Core_Bot/blob/b654dcc3cd9aa7644dcc62f744fdb1140a52aeb1/Docs/REMOTE_BASALT_SECURITY.md) documents the exact opt in `CORE_BOT_BASALT_MODE=rac_remote` and the supported per device grant.
3. **Scope Windows Firewall to the relay.** On the inference host, an authorized administrator may allow inbound TCP `18443` for only the approved relay executable on the intended trusted LAN interface and Private profile. Restrict the source to the approved client address when stable, or the specific trusted subnet if the reviewed setup requires it. Leave all other inbound traffic blocked. Do not open `8080` or `18080` to the network, forward the relay port on the router, or loosen the firewall on a Public network. Use the [Microsoft firewall rule reference](https://learn.microsoft.com/en-us/powershell/module/netsecurity/new-netfirewallrule). Verify the certificate and authenticated model access separately from port reachability.
4. **On the client**, use the approved RAC connector and select **Basalt via RAC** in the reviewed Core Bot route. The authenticated model catalog must contain exactly `qwen4-35b-a3b`. Do not enter the host IP as a generic OpenAI compatible endpoint in Core Bot. For the distinct stock Linger route, follow the HTTPS gateway section below. Remote desktop may remain available for management but must not be used as evidence that the agent has inference access.

### Use stock Linger through a private HTTPS gateway

Use this separate HTTPS gateway route for stock Linger. Keep the Core Bot connection on its paired relay. Keep Basalt on loopback. Only proceed if you already have an approved TLS gateway on the inference host and a reviewed stock Linger installation. RAC desktop management can still be used independently.

1. Have the administrator bind the gateway only to the intended private LAN interface. Limit its inbound firewall rule to the gateway process, approved client addresses and the trusted Private profile. Use a DNS name and certificate that the Linger client already trusts. Configure the gateway to authenticate the client, retain the upstream credential only on the host, and forward only model listing and chat completion to the approved loopback Basalt service. Deny the dashboard, administration, credential routes and arbitrary destinations. Do not forward a port from the router or bypass a certificate warning.
2. In stock Linger, open **Settings → Models → BYOK**. Use the **Pi** runtime with **OpenAI Chat**, and enter the full gateway chat URL, for example `https://inference.example.com/v1/chat/completions`. The example uses a reserved hostname; replace it with your approved gateway DNS name. Enter that client's key through the masked field. Select **List models**, choose the live `qwen4-35b-a3b` ID, then select **Test**. Save and switch only when there is no active work to interrupt. See the [upstream Linger settings reference](https://github.com/simplexai-labs/linger/blob/3d216230219f17a85984cb6fbbc70405b3dc19f9/.agents/skills/verify-linger/features/local-models-and-byok.md#settings--models-master-test-matrix-permanent-case-ids).
3. If the route, certificate, credential or model is refused, leave the previous profile in place and record the reason. Do not change the browser or Windows trust policy to force the connection. The published stock client follows this procedure. A managed Linger bridge with a fixed model list has its own setup. Do not relabel another model or remove its checks to make a mismatch pass.

### Verify and roll back

1. With both devices on the intended LAN, an optional Windows diagnostic is `Test-NetConnection -ComputerName YOUR_APPROVED_HOST -Port 18443`. Replace the placeholder with the approved host name. [Microsoft TCP test reference](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection). A successful result only proves TCP reachability.
2. In the authorized client, verify the live catalog and send one neutral request, such as **Reply exactly: LAN READY. Do not use tools.** Confirm an actual returned reply in that client, the expected model ID, and that the same request reached the intended host. Record only the version, route, model, outcome and a sanitized correlation reference. Do not record the key, certificate private material, host address, or prompt body in public issues.
3. In a disposable test profile, an unpaired device, a revoked test grant or a missing gateway credential must fail without returning a model response. A mismatched host certificate or unexpected model catalog must also fail. If a reply is missing, check the existing host and client receipts before retrying. Do not switch to an unapproved endpoint. Timing, load, eGPU, and Linger all have separate acceptance tests.
4. To revert your test, disable the new client profile or stop its connector, revoke only the new RAC AI grant through the supported owner controls, and remove only the named firewall rule you added for this test. For the Linger route, select the previous model profile and revoke only the test gateway credential and rule. Leave the prior configuration, unrelated device pairings and desktop management untouched. See [Microsoft firewall rule removal](https://learn.microsoft.com/en-us/powershell/module/netsecurity/remove-netfirewallrule). A stopped or revoked client must no longer get a response. If you need to restore a prior Basalt build, follow that build's separately verified rollback plan.

## Troubleshooting

| If you see this | What to do |
| --- | --- |
| The GPU is missing or another card is listed | Stop at the hardware check. Review Device Manager and [NVIDIA driver support](https://www.nvidia.com/Download/index.aspx). If using an enclosure, check the enclosure maker's compatibility and connection instructions. Do not infer that another GPU is equivalent. |
| Download fails on a drive with free space | Check its file system and your browser's download and temporary folders. Choose a volume whose file size limit exceeds 32.02 GiB, then verify the completed download against the lock file. |
| The size or hash differs | Do not load it. Save the actual model binary from the link pinned to the publisher revision. Download again from the pinned source and repeat both checks. |
| GitHub offers only source code or upstream assets | Use the source for review. Check this project's release page for the verified installer when published. |
| A future package reports a driver or memory error | Record the driver version and the selected GPU without sharing account or computer details. Follow the package's exact driver and rollback instructions. Do not disable authentication or dependency checks. |

## More information

1. [Release gates and limitations](RELEASE_STATUS.md)
2. [Security](SECURITY.md)
3. [Exact public model lock](MODEL_LOCK.json)
4. [Qwen 4 35B implementation and verification instructions](QWEN4_IMPLEMENTATION.md)
5. [Use Basalt from another computer on your LAN](#use-basalt-from-another-computer-on-your-lan)
6. [Model comparison and benchmark plan](MODEL_COMPARISON.md)
7. [Recipient agent checklist](RECIPIENT_ACCEPTANCE.md)
8. [HTML index](INDEX.html) · [Mind map](MINDMAP.html) · [LLM wiki](WIKI.md)

## Attribution and rights

Basalt is the [upstream Basalt project](https://github.com/jesdga95/basalt). The model is the Basalt maintainer's NVFP4 conversion of Qwen4 35B A3B, from the [publisher model repository](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt). The model publisher identifies its applicable upstream model terms in that repository. Model weights, bundled runtime files, NVIDIA redistributables, and third party dependencies remain subject to their own terms. Check each component's terms before redistribution. The documentation was drafted and expanded with gpt-6.2-astra.

## New model research

[Muse Glimmer 1.5 and Qwen4 comparison](MUSE_GLIMMER_COMPARISON.md): developer evidence, unverified community speed claims and a controlled native/eGPU benchmark plan. Qwen baseline and model pin remain unchanged.
