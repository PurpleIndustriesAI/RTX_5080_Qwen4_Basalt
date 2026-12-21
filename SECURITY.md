# Security

This repository provides setup and release documentation and a public artifact lock. The Windows release requires the patched build and native acceptance tests. Do not install a stock build as a substitute for the reviewed dependency closure, suppress a dependency check, or reuse credentials to get a smoke test to pass.

For a future candidate, verify artifact identity using the publisher's authenticated source and its manifest/signature where available. A SHA256 match establishes byte equality to the published pin. Verify signatures and current security advisories separately. Preserve upstream licensing and attribution. Compare the complete linked codec and native runtime inventory to current public advisories before tagging any build.

Keep a test listener bound to loopback. Leave remote access and telemetry off unless reviewed separately. Keep API secrets in a protected file outside the repository and never put them in command arguments, logs, manifests, issues, or screenshots. Verify rejection without authentication and success with authorized authentication before recording an inference receipt. See the [upstream API configuration reference](https://github.com/jesdga95/basalt/blob/main/docs/configuration/index.md) for documented controls and confirm those controls on the exact candidate, not by assuming the current upstream defaults.

Never attach private logs, account details, machine names or user paths to a public issue. If this repository has a private vulnerability reporting channel, use it for sensitive security reports. For an upstream component, use its documented private disclosure channel.
