# Release status

| Area | Evidence | Status |
| --- | --- | --- |
| Public model identity | Immutable publisher tree metadata includes byte count and LFS SHA256 | Pin verified; model bytes not downloaded here |
| GPU target | NVIDIA documents Blackwell, 16 GB and compute capability 12.0 | Specification only; no target benchmark |
| Basalt source | [Upstream dependency and native image fix](https://github.com/jesdga95/basalt/commit/709fb5ca2d3234f30a9f01b84123f81e82a93a6e) | Review reference, not a built release |
| Patched Windows dependencies | Full compatible wheel and linked codec inventory required; see [OpenJPEG advisory](https://ubuntu.com/security/CVE-2026-107080) for one upstream issue | Patched Windows build not completed |
| Windows installer and rollback | No native build, signed package, verified hardware run, or rollback rehearsal | Not available |

## Acceptance required before calling a package usable

1. Freeze exact public source and toolchain identities. Retain the provenance, patched source inputs, exact Windows Python ABI, compiled dependencies, linked codec inventory and third party notices. Use the [Basalt release manifest documentation](https://github.com/jesdga95/basalt/blob/v0.10.0/docs/release-manifest.md) to verify applicable upstream assets. A later source commit is not evidence that an older release binary contains its changes.
2. In a disposable Windows x64 workspace, verify dependency imports and ordinary image codec round trips, including the patched dependency paths, without sharing private files or using exploit fixtures. Confirm the intended CUDA target and driver are actually selected on the machine; use the [NVIDIA toolkit release notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html) for driver requirements of the exact build.
3. Verify the model file against [MODEL_LOCK.json](MODEL_LOCK.json). Start only the reviewed runtime with loopback binding and required auth. Verify missing credentials are rejected, the expected model reports loaded, and one neutral authenticated generation succeeds. Confirm safe stop, restart, and rollback. Record whether the GPU was attached through an eGPU enclosure if that setup is being claimed.
4. Publish an installer only after independent verification, a signed release manifest under an approved publisher key, dependency inventory, reproducible acceptance evidence, rollback instructions and an archive content review. No claim of macOS, Linux, ARM64 or mobile support follows from this Windows target.
