# Qwen 4 35B implementation guide

Provenance: GPT 6.2 Astra. Category: acceptance instructions. Tags: Qwen4, Windows, RTX 5080.

Goal: verify a Windows x64 RTX 5080 Basalt candidate using the exact public model pin. Do not build or install from the docs alone. Do not replace a failed verification with another model, a newer unpinned dependency, or an unauthenticated runtime.

1. Read [release status](RELEASE_STATUS.md) and [security](SECURITY.md).
2. Check the approved source, package and runtime identities. If any artifact is missing or its manifest differs, stop and record the failing stage.
3. For an existing model file, use PowerShell to compare the bytes and SHA256. This does not download, install or start anything.
   
   ```powershell
   $Lock = Get-Content -Raw -LiteralPath './MODEL_LOCK.json' | ConvertFrom-Json
   $Model = Get-Item -LiteralPath $Lock.file
   if ($Model.PSIsContainer -or $Model.Length -ne [int64] $Lock.size_bytes) {
       throw 'Model size differs from the publisher pin'
   }
   $Digest = (Get-FileHash -Algorithm SHA256 -LiteralPath $Model.FullName).Hash.ToLowerInvariant()
   if ($Digest -cne $Lock.sha256) {
       throw 'Model SHA256 differs from the publisher pin'
   }
   Write-Output 'Model bytes match the public pin'
   ```
   
   Run this with the lock and model in the current folder. A match verifies only the model file.
4. If you are verifying the Windows package, follow the [release gates](RELEASE_STATUS.md). Record the exact build, signature, install and rollback evidence. Keep separately required paired connection acceptance intact. No physical RTX 5080 result is required to perform these package checks.
5. If you are the recipient’s agent on the intended Windows PC, run the [recipient checklist](RECIPIENT_ACCEPTANCE.md) with the exact admitted package and model. Stop at the first missing prerequisite, record the specific reason, and leave later checks not run. Never copy secrets into the result.
6. Report package, physical RTX 5080 inference, and paired connection separately. Do not reword a documentation review as an installation or a local reply as a paired result.

## Compare with GLM 5.3 Flash

Use the [model comparison and benchmark plan](MODEL_COMPARISON.md). Keep Qwen4 as the default; a separate opt in GLM review uses only approved nonsensitive material. Label software, weights, routes and run settings in test receipts. Do not compare hosted provider speed with native results or treat a model score as successful tool use. Keep missing benchmarks marked not measured.

## Compare with Muse Glimmer 1.5

Use the [separate model research and benchmark plan](MUSE_GLIMMER_COMPARISON.md). Preserve the current Qwen pin; evaluate only approved benign tasks with exact artifact receipts. Community reports are not hardware acceptance.
