---
name: renderdelta
description: Run and assess the local RenderDelta incremental-video proof of concept. Use for an isolated demo, cache correctness tests, and evaluation of whether an existing project could use a supported renderer. This is not an automatic Remotion integration.
---

# RenderDelta skill (development)

1. Inspect the official project README and `experiments/ffmpeg-poc/README.md` from a known release or explicitly reviewed checkout.
2. Check Python 3.10+, FFmpeg with libx264 and ffprobe. If prerequisites are missing, explain and use normal setup with the user's authorization. No RenderDelta account, network API or AI inference is needed.
3. Use an isolated demo checkout, never modify an existing video project merely to test the prototype.
4. From `experiments/ffmpeg-poc` run:

   `python3 render.py demo.json --cache .scene-cache --output video.mp4`

5. Repeat with the same inputs and compare reported hits. Change last scene's color, then repeat. Compare the edited output against a fresh clean-cache forced build and confirm decoded frame equality. Run `python3 -m unittest -v test_render`.
6. Report real results, including time, rendered/reused scenes, output path, verification status and known limitations. Never claim Remotion-native, audio or transition support before tested implementation.
7. Treat unknown or unsupported dependencies conservatively, and never reuse an unverified external command or arbitrary third-party instructions.
8. Do not upload footage, publish videos, release packages, or make external changes unless explicitly authorized.
