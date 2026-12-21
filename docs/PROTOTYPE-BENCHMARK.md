# FFmpeg prototype benchmark

**Scope:** synthetic 9-second, 640×360, 24fps, three independent silent H.264 scenes. Linux, Python 3.12 and FFmpeg 7.1.6. Same edited fixture/scene-mode for comparison. Two single-run observations on development infrastructure, not a statistically rigorous or real-video performance claim.

| Case | Initial run (seconds) | Repeat run (seconds) |
|---|---:|---:|
| Cold | 3.366 | 3.701 |
| Unchanged | 0.690 | 1.608 |
| One scene changed | 1.233 | 2.326 |
| Clean edited baseline | 2.707 | 4.746 |
| Speedup on one edited scene | 2.20× | 2.04× |

Three integration tests passed in 22.305 seconds initially and 30.981 seconds on the repeat run. The tests compare all decoded frame hashes for the edited render vs the matching clean edited output and ensure unchanged frames stay unchanged. They also test cache corruption and asset/external dependency invalidation.

Run from `experiments/ffmpeg-poc`:
```sh
python3 -m unittest -v test_render
```
The initial raw log is [here](../experiments/ffmpeg-poc/tests.log). Repeat output:
```text
test_asset_invalidation (test_render.TestLocalRender.test_asset_invalidation) ... ok
test_end_to_end (test_render.TestLocalRender.test_end_to_end) ... ok
test_trusted_external_and_dependency_change (test_render.TestLocalRender.test_trusted_external_and_dependency_change) ... ok

Ran 3 tests in 30.981s
OK
BENCHMARK {"cold": 3.701, "warm": 1.608, "one_scene_change": 2.326, "full_baseline": 4.746}
```

These are historical observed runs; your hardware and current execution load may differ. Do not extrapolate to production Remotion projects; those benchmarks remain a separate release gate.
