# Contributing

RenderDelta is in its early architecture and research phase. Start with [the architecture](docs/ARCHITECTURE.md), especially the supported-scope, cache-trust, rendering and verification sections.

Good initial contributions:
- Reproducible real Remotion fixture with isolated compositions and a small local edit.
- Conservative dependency-tracking or cache correctness tests.
- Frame-count, stream-compatibility, boundary-timestamp or audio-sync tests.
- Evidence about whether a different existing open-source project already addresses the same workflow.

When submitting a bug, include platform and renderer versions, a minimal sanitized project, exact command, expected and observed behavior, and full clean-vs-incremental comparison if available. Do not include credentials, private footage, proprietary data, or unrelated files.

A performance claim needs comparable cold and incremental runs on the same content, renderer, settings, hardware and quality; report total elapsed time and verification outcome. An optimization that can silently produce stale frames is not acceptable.

Keep changes small and testable. New adapters or native components must first establish a supported rendering contract, explain failure cases and include reproducible tests. Review third-party licenses before adding dependencies.

This project does not require an AI provider, internet service, account or telemetry. Do not add mandatory external API dependencies.
