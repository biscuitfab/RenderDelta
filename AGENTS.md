# RenderDelta contributor guidance

RenderDelta is an early local-first incremental build system for programmatic video. Read `README.md`, `docs/ARCHITECTURE.md`, and `CONTRIBUTING.md` before changes.

## For coding agents

- The runnable code lives in `experiments/ffmpeg-poc`; it is a Python/FFmpeg proof of concept with silent isolated scenes, not a finished Remotion or npm package.
- Run `cd experiments/ffmpeg-poc && python3 -m unittest -v test_render`. Use a clean temporary/cache path for experiments. Preserve source assets and existing output on failure.
- Cache correctness takes priority over hit rate. Unknown global, time, media, or runtime dependencies must rebuild or fail closed. Sampled checks are evidence, not proof of arbitrary determinism.
- Preserve integer frame counts, stream compatibility, exact timing and reproducible clean-vs-incremental comparisons.
- Keep dependencies minimal and pinned; no credentials, mandatory AI services, telemetry, external uploads, hidden shell commands, or unsupported marketing claims.
- A performance claim must compare the same edited project, quality/profile and hardware; separate synthetic evidence from real production tests. Report failures and limitations explicitly.
- Do not publish packages, release, or post externally from contributor tasks.
