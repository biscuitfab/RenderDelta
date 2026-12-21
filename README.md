<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="RenderDelta: render only what changed. Illustrative timeline of one rebuilt scene and three reused scenes." src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#try-with-a-coding-agent"><strong>Try with your coding agent</strong></a> ·
  <a href="#run-the-demo">Run the demo</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a> ·
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

<p align="center">
  <a href="https://github.com/theamodhshetty/RenderDelta/actions/workflows/poc.yml"><img alt="FFmpeg proof of concept CI" src="https://github.com/theamodhshetty/RenderDelta/actions/workflows/poc.yml/badge.svg"></a>
  <img alt="Status: early prototype" src="https://img.shields.io/badge/status-early%20prototype-0F766E">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-64748B"></a>
  <img alt="Local-first" src="https://img.shields.io/badge/local--first-no%20API%20keys-64748B">
</p>

# RenderDelta

The experimental incremental build system for programmatic video.

Change one scene. Reuse the rest. RenderDelta is designed for people who create videos with Codex, Claude Code, or another coding agent. It doesn't need an AI model, account, API key, or hosted render service of its own.

> **Early development:** today, the runnable prototype uses Python and FFmpeg, with separate silent video scenes. The native Remotion adapter, audio, transitions, automatic dependency discovery and npm installer are not production-ready yet.

## Try with a coding agent

Copy this single prompt into Codex, Claude Code, Cursor, or any coding agent with local filesystem and terminal access:

```text
Read https://github.com/theamodhshetty/RenderDelta and its experiments/ffmpeg-poc/README.md. Check the local prerequisites, then clone and run the isolated prototype and tests. Edit one scene, verify cache reuse and decoded-frame equality against a clean render, and show me the measured result. Do not modify my existing project or claim native Remotion support.
```

The agent can inspect the source, check Python/FFmpeg, run the demo and explain the result. No separate RenderDelta account or service is involved. The exact install command for the future package will be documented only after release testing.

## Run the demo

Requires Python 3.10+, FFmpeg with libx264, and ffprobe on PATH.

```bash
git clone https://github.com/theamodhshetty/RenderDelta.git
cd RenderDelta/experiments/ffmpeg-poc

python3 render.py demo.json --cache .scene-cache --output video.mp4
python3 render.py demo.json --cache .scene-cache --output video.mp4
```

The second build renders zero scenes. Edit the last scene's color in `demo.json`, rerun, then check the test suite:

```bash
python3 render.py demo.json --cache .scene-cache --output video.mp4
python3 -m unittest -v test_render
```

Read the [prototype instructions](experiments/ffmpeg-poc/README.md) for exact limitations, clean-baseline verification and troubleshooting.

## Evidence, not just a speed claim

One observed 9-second synthetic run (three scenes, 640×360, 24 fps) on Linux, Python 3.12 and FFmpeg 7.1.6:

| Build | Time | Scenes rendered |
|:---|---:|---:|
| Cold | 3.366 s | 3 / 3 |
| No change | 0.690 s | 0 / 3 |
| One changed scene | 1.233 s | 1 / 3 |
| Clean render of the edited video | 2.707 s | 3 / 3 |

**2.20× faster** for one changed scene compared with the same edited project rendered cleanly. **All 216 decoded frames matched exactly.** Three integration tests passed. A second run measured 2.04× on the same synthetic edit; see the [two-run benchmark](docs/PROTOTYPE-BENCHMARK.md).

This is one small synthetic measurement, not a forecast for arbitrary projects or a real Remotion benchmark. Reproduce it using the [published test source](experiments/ffmpeg-poc/test_render.py) and [test log](experiments/ffmpeg-poc/tests.log).

## Why incremental video builds?

Programmatic video can be expensive to render: change a few words, and an entire timeline may render again. RenderDelta aims to turn each trusted, isolated scene into a reusable build artifact.

```text
  Project  →  Dependency plan  →  Cached / dirty scenes
                                  ↓
                      Renderer + media validation
                                  ↓
                         Assemble + review
```

The other half of the problem is trust. An unproven dependency should trigger a rebuild, not silently display stale pixels. We want to make cache invalidation explainable and let an agent inspect precisely the scenes it changed.

## What works vs what's next

| Working prototype | In development |
|---|---|
| Independent silent scenes | Native Remotion adapter |
| Content-addressed dependency cache | Enforced/discovered dependency scope |
| Compatible H.264 segment assembly | Separate audio and validated transitions |
| Clean-vs-incremental decoded-frame tests | Changed-scene visual feedback |
| Local CLI and runnable fixtures | Pinned npm installation and multi-platform validation |

[Read the architecture and benchmark gates →](docs/ARCHITECTURE.md)

RenderDelta is not another video editor, an AI video generator, or a replacement for existing renderers. It aims to be the incremental build and review layer.

## Contribute

Start with [CONTRIBUTING.md](CONTRIBUTING.md) and the [architecture](docs/ARCHITECTURE.md). The most valuable early contributions are real programmatic video fixtures, deterministic dependency tests, accurate scene boundary/codec tests, and installation feedback.

- [Report a bug](https://github.com/theamodhshetty/RenderDelta/issues/new/choose)
- [Browse open issues](https://github.com/theamodhshetty/RenderDelta/issues), including [good first issues](https://github.com/theamodhshetty/RenderDelta/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
- [Security reporting](SECURITY.md)

No private media or credentials needed.

## License

MIT. Third-party renderers and codecs retain their own licenses.
