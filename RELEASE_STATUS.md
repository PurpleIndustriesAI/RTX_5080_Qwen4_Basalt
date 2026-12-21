# Release status

| Area | Evidence | Status |
| --- | --- | --- |
| Public model identity | Immutable publisher tree metadata includes byte count and LFS SHA256 | Pin verified; model bytes not downloaded here |
| GPU target | NVIDIA documents Blackwell, 16 GB and compute capability 12.0 | Specification only; no target benchmark |
| Basalt source | [Upstream dependency and native image fix](https://github.com/jesdga95/basalt/commit/709fb5ca2d3234f30a9f01b84123f81e82a93a6e) | Upstream source for review |
| Patched Windows dependencies | Full compatible wheel and linked codec inventory required; see [OpenJPEG advisory](https://ubuntu.com/security/CVE-2026-107080) for one upstream issue | Patched Windows build not completed |
| Windows package | Build, linked codec inventory, approved publisher signature, clean Windows x64 install and rollback | No public package or evidence receipt |
| Paired connection | Authenticated host and authorized client complete one correlated request, with denied access checks | Separate release check; the combined package requires a real, independently accepted Core Bot or Linger connection |
| Recipient RTX 5080 | Exact physical GPU selected, pinned model file loaded and one authenticated response | Awaiting recipient test |

## Windows package checks

1. Freeze exact public source and toolchain identities. Retain the provenance, patched source inputs, exact Windows Python ABI, compiled dependencies, linked codec inventory and third party notices. Use the [Basalt release manifest documentation](https://github.com/jesdga95/basalt/blob/v0.10.0/docs/release-manifest.md) to verify applicable upstream assets. A later source commit is not evidence that an older release binary contains its changes.
2. In a disposable Windows x64 workspace, verify dependency imports and ordinary image codec round trips, including the patched dependency paths. Verify clean install, launch, reopen, and rollback, including preservation of unrelated files. Check the compiled CUDA target and document the exact build’s driver requirements using the [NVIDIA toolkit release notes](https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html). Record what the host actually executes. A fixture or different GPU cannot establish physical RTX 5080 behavior.
3. Verify the exact installer inventory and publisher signature under an approved key. Require independent verification, reproducible Windows evidence, rollback instructions and archive content review before publication. For a package that includes paired access, retain the separate [paired connection checks](README.md#verify-and-roll-back). The combined package requires a real, independently accepted Core Bot or Linger connection. Synthetic fixtures and a local reply are not paired acceptance. Record the route and test environment without disclosing device identities. No claim of macOS, Linux, ARM64 or mobile support follows from this Windows target.

Documentation, build, signature and Windows install checks do not require the recipient’s physical RTX 5080. Keep each result separate. Do not label the package **RTX 5080 verified** until you have a passing [recipient agent checklist](RECIPIENT_ACCEPTANCE.md) receipt for the exact candidate. eGPU and paired operation on that hardware are separate outcomes, not implied by a successful local reply. No installer is published by this documentation.

Provenance: GPT 6.2 Astra. Category: release verification. Tags: Windows, package, paired connection, recipient test.
