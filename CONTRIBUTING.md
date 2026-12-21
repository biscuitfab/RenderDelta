# Contributing to RenderDelta

RenderDelta is an early local-first project. We're building a reliable incremental video tool for existing programmatic-video workflows, starting with a narrowly supported Remotion integration. We welcome careful, small contributions, including reproductions and tests.

## Get started

1. Read the [README](README.md) and [architecture](docs/ARCHITECTURE.md).
2. Fork or clone the project to a separate workspace.
3. Install Python 3.10+, FFmpeg with libx264, and ffprobe on PATH.
4. Run the existing test suite before changing anything:

```bash
cd experiments/ffmpeg-poc
python3 -m unittest -v test_render
```

If you are using Codex or Claude Code, the root [AGENTS.md](AGENTS.md) describes repository boundaries and expectations. Never execute third-party render manifests or commands without inspecting them.

## Good first contributions

- A tiny deterministic scene fixture demonstrating one input change, reordering, or cache invalidation.
- A minimal report of actual installation or rendering friction.
- Tests for mismatched codec/timebase/frame counts, corrupt cache metadata, interruption, and paths with spaces or Unicode.
- A clean or incremental benchmark of a supported workflow, with reproducible setup and output validation.
- Evidence about related OSS tools or how RenderDelta can integrate instead of duplicating them.

Before proposing a large adapter, API change, or new dependency, open an issue describing the use case and what you will verify.

## Pull request checklist

- One clear change and a useful description; no unrelated formatting churn.
- Tests cover real behavior and documented failure modes; do not mask failures.
- Cache input, timing, or identity changes include a clean-vs-incremental test.
- Report measured timings only with equivalent renderer, input, quality, hardware and output. Do not invent a speedup.
- Validate new dependencies and demo asset licenses; no copied code of uncertain licensing, private footage, credentials, or secrets.
- Do not add mandatory network, account, or AI-provider dependencies.
- Document unsupported cases, API changes and reproduction commands.

## Community and security

Read the [code of conduct](CODE_OF_CONDUCT.md) and [security guidance](SECURITY.md). Respect reviewers' time, use evidence, and keep technical criticism constructive.
