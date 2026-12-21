# RenderDelta

**Render only what changed.**

RenderDelta is an experimental, local-first incremental build system for programmatic video. It is designed for people creating videos with coding agents and frameworks such as Remotion.

Instead of rendering a whole video every time you edit a scene, RenderDelta aims to reuse unchanged, validated segments, rebuild affected ones, and assemble the result. It also aims to hand your coding agent a small visual review packet of the changed scenes.

No AI model, API key, hosted render service, account or subscription is required by the renderer itself.

> **Development status:** early proof of concept. The core FFmpeg experiment is working; native Remotion integration, automated dependency tracing, audio, transitions, package distribution and cross-platform validation are under development. This is not yet a production-ready video rendering tool.

## Why

Change one title. Don't render the scenes you didn't touch.

```text
Before                      After
[Intro][Map][Quote][Outro]  [Intro][Map*][Quote][Outro]
         full render          hit  build  hit    hit
```

The important part is *trust*. A scene with unknown or changed dependencies must be rebuilt rather than silently reuse stale frames. Faster does not matter if the output is wrong.

## What works today

The initial experiment uses local Python and FFmpeg to render independent, silent video scenes, hash their dependencies, reuse compatible encoded segments, verify their integrity and assemble a final video.

A nine-second synthetic fixture (three scenes, 640×360 at 24 fps) ran on Linux with Python 3.12 and FFmpeg 7.1.6:

| Operation | Wall time |
|---|---:|
| Cold render | 3.366 s |
| Unchanged rebuild | 0.690 s |
| One changed scene | 1.233 s |
| Clean render of the edited video | 2.707 s |

**One-scene edit: 2.20× faster** than the clean edited reference in that single observed run. All 216 decoded frames matched exactly. Three integration tests passed.

The benchmark is intentionally small and synthetic. It is evidence of the cache approach, not a claim about real Remotion projects or guaranteed speed. See the runnable [proof of concept and test log](experiments/ffmpeg-poc/README.md) and [architecture benchmark plan](docs/ARCHITECTURE.md#10-benchmark-and-failure-matrix).

## Where we are headed

- A small TypeScript/npm-first integration for existing Remotion projects.
- Cache invalidation from generated dependency manifests, scoped assets and safe rendering contracts.
- Local, content-addressed scene artifacts with explicit cache-hit and rebuild reasons.
- Changed-scene contact sheets and timecodes that a human or coding agent can inspect.
- Separate audio and transition handling, clean-vs-incremental verification.
- Native optimization only where profiling proves it is worthwhile.

RenderDelta is not a new editing app, an AI video generator or a replacement for existing renderers. We're building the incremental build and review layer.

## Architecture

[Read the design and review gates →](docs/ARCHITECTURE.md)

```text
Project → plan → cache hits + dirty scenes → validate → assemble → review
```

The first supported adapter will be a narrow, reproducible Remotion scene workflow. Projects with uncertain dependencies or unsupported effects must fall back to safe rebuilding. Finite sampled probes are evidence, not a guarantee of determinism.

## Project status

- [x] Local synthetic cache/assembly proof of concept
- [x] Architecture, correctness and benchmark acceptance criteria
- [ ] Real Remotion adapter and comparative benchmark
- [ ] Dependency scope enforcement, cache trust audits, changed-scene previews
- [ ] Audio and transition correctness
- [ ] Tested install, agent skill and cross-platform build
- [ ] First tagged public release

The project is intentionally starting small. Exact install instructions will be added when an actual release exists.

## Contributing

If you build videos programmatically, we would value reproducible reports about slow revisions, unexpected cache invalidation and existing render workflows. The architecture includes the scope and acceptance criteria. Please avoid including private media or credentials in issues.

## License

MIT. Third-party renderers and codecs retain their own licenses.
