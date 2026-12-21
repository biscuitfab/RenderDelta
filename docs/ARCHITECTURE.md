# RenderDelta — architecture v2.0
**The incremental build system for video.**  
Design decision record · 21 December 2026 · Status: design finalized for alpha implementation, not production release.

## 1. Executive decision

RenderDelta makes repeated edits to programmatically generated video faster and easier to inspect. It renders only the parts whose input dependencies have changed, validates and reuses the other segments, assembles the video locally, and gives a coding agent a visual review packet of the changed frames.

**Initial user:** a developer or non-editor directing Codex, Claude Code or another coding agent to create an existing Remotion-based video. The user asks for a revision, sees the changed scene, and no longer waits for unrelated scenes to render.

**Initial supported workflow:** deterministic, scene-local Remotion compositions using pinned local assets, explicit rendering settings and generated dependency manifests. An agent scaffold can make this easy, but do not claim support for arbitrary Remotion code. Existing monolithic projects may need a thin adapter or a scene refactor. Expand to FFmpeg workflows and other renderers only after the first use case works.

**Product promise:** render only what can be safely proven reusable. If unsure, rebuild. No AI model, network service, user account, telemetry, subscription or remote cache is needed at runtime. Coding agents remain optional callers. Initial package installation may need internet; fully offline builds require all renderer and media dependencies already installed.

**Working name:** RenderDelta. Package/domain/trademark clearance remains to verify before a public package release.

### Design decisions

This revision narrows the scope, establishes a conservative cache trust model, prioritizes a tested Remotion adapter and adds agent-readable visual feedback. Integration and benchmark results remain the next major validation gates.

| Review recommendation | Decision |
|---|---|
| Focus Remotion first | Adopt. P0's FFmpeg synthetic proof is retained as infrastructure validation; Remotion is the first real customer workflow. |
| TypeScript/npm first | Adopt for orchestration and adapter. Rust remains an explicit optional native acceleration path, not a dependency for v0.x. Benchmark before committing to it. |
| Measure determinism, scene timing and dependencies | Adopt with correction: sampled probes, tracing and bundler graphs are evidence, never proof of arbitrary code safety. Restrict reuse to an enforced contract; fail closed elsewhere. |
| MPEG-TS or Annex B segment format | Investigate, do not blindly adopt. TS, MP4 and lossless intermediates have distinct timing hazards. Raw Annex B alone has no reliable container timestamps. Choose fastest tested format/profile, validate packet and decoded-frame invariants, fall back. |
| User cache directory, quota, LRU | Adopt. No sync folder or Git cache by default. |
| Tiered verification | Adopt, distinguish integrity checking, semantic shadow audits and full clean equivalence. Samples cannot certify every frame. |
| Agent visual loop | Adopt and elevate to core differentiation. Plan predicts affected ranges; only completed builds produce actual contact sheets/previews. |
| Narova bakeoff and contribution decision | Adopt, timebox 1–2 weeks; proceed in parallel with narrow learning spikes, but don't commit to broad implementation until results. |
| "Never stale frames" | Reject as an absolute claim. Report observed audits and defined verification tests; never hide known mismatches. |
| Ask Remotion maintainers before launch | Explore professional relationship after a credible demo; no outreach without owner approval. Do not imply endorsement or permission already granted. |

## 2. Why this product and not another renderer

The relevant cost is time avoided per small edit minus integration effort, build/caching overhead and cost of incorrect output. On a programmatic motion-graphics project, rendering expensive frames repeatedly is waste. On a fast FFmpeg-only edit it may not be worth installing another tool.

The competitive landscape makes differentiation essential:
- [Narova](https://github.com/ammar-hasan/narova) already documents dependency-aware encoded scene reuse, audio-only remux and whole-video invalidation fallback. Direct competitor; Apache-2.0.
- [Kamishibai](https://github.com/reearth/kamishibai#incremental-builds) caches browser frame captures; [Fourier](https://github.com/VoidFunOfficial/fourier/blob/main/fourier-render-engine/README.md) has layered caches; [Video Assembly Kit](https://github.com/edusouzamarques/video-assembly-kit) uses content-addressed FFmpeg intermediates.
- [HyperFrames](https://github.com/heygen-com/hyperframes/blob/main/docs/packages/cli.mdx) segmented resume and [fframes](https://github.com/dmtrKovalenko/fframes/releases) fast native rendering address different stages. No verified universal cross-revision cache identified in these docs.
- Remotion's native APIs support bundle + selectComposition + frame-range rendering and per-render media caches. Persistent cross-revision reuse must genuinely improve these, not duplicate existing capability. Remotion can add a similar feature, so design the trust/visual-verification loop to survive native caching improvements.
- Native NLEs already cache preview and rendered clips. Never claim to invent smart render.

**Wedge:** The shortest safe path from a coding agent's existing video project to incremental rebuilding and visual regression review, with no new scene language. "Turborepo for video render revisions" is a useful internal analogy, not an affiliation or official integration claim. The open-source value is a reliable, explainable adapter, a defined trust contract, and small changes that can be inspected before publication.

**Gate:** within 14 days of starting the real spike, integrate the same representative project in Narova versus RenderDelta. Record time to first preview, required rewrites/lines changed, incremental render runtime, accuracy, local prerequisites and reproducibility. If upstream contributes ≥80% of the desired experience with a modest adapter, consider upstream contribution or pivot to the visual feedback/verification layer. A public docs-stage repo is not proof of product-market fit.

## 3. First-run experience and agent interface

Prototype command names are not advertised as already implemented. Target npm release will use an exact pinned dev dependency, with no global tools except existing runtime requirements:

```sh
# Proposed future commands, not yet published:
npm install --save-dev --save-exact renderdelta@<verified-version>
npx --no-install renderdelta doctor
npx --no-install renderdelta init --adapter remotion
npx --no-install renderdelta plan --json
npx --no-install renderdelta build
npx --no-install renderdelta verify --mode full
```

Never recommend running arbitrary remote install scripts or unreviewed instructions embedded in a repo. The local project code and adapter are trusted by the user, not by third-party claims. Publish exact commands only after package identity and install are verified.

### Golden user loop

1. Agent inspects an existing Remotion project and reports its supported or unsupported features.
2. Init writes non-destructive scaffold (stable scene IDs, composition/ranges, generated manifest) and a minimal adapter. Existing source/render settings preserved. User can review changes; init never silently rewrites or deletes source.
3. Doctor checks local Node/toolchain/FFmpeg/browser, fonts, disk, supported profile, render capabilities; test a tiny deterministic scene. Clear install or version advice, no administrator actions or surprises.
4. Plan lists cache hits, misses, suspected unsafe nodes and reasons. No render, no publication.
5. Build renders, reports times, outputs final MP4 and a clear changed-scene review contact sheet with before/after frames/timecodes from previous successful build. Agent views the images with its available local tools; no AI component inside RenderDelta.
6. Edit one scene in existing framework; execute build again. Unaffected scene work avoided. If a font/shared change impacts many scenes, tell the user and rebuild them.
7. Full verify constructs a clean baseline in the same scene/encode mode, validates decoded frames and audio. An audit mismatch invalidates reuse and preserves prior known-good final.

Copy/paste agent setup prompt (future release docs):

> Integrate RenderDelta using its official, verified tagged version and the project-local lockfile. Inspect my existing Remotion code and preserve its visual quality/audio/source. Generate the supported scene plan from explicit composition boundaries, pin assets and settings, and flag anything unsupported or globally time-dependent. Run doctor, show plan, build a clean baseline and verify an isolated change. After each revision, inspect the changed-scene contact sheet and report unexpected changes and exact measured time. Do not publish, upload or alter unrelated project files.

Include AGENTS.md and portable skills/renderdelta/SKILL.md with a short workflow. Machine-readable reports support any coding agent without MCP or provider APIs. No requirement for an IDE extension.

## 4. Architecture and languages

```
agent + CLI ──> project adapter ──> validated graph
                                   │
                         dependency scanner
                          + trust evidence
                                   │
                             build plan
                                   │
                  ┌────────────────┴────────────────┐
                  │                                 │
          verified cache hit                   dirty unit
           immutable blobs                 existing renderer
                  │                                 │
                  └────────────────┬────────────────┘
                                   │
                       media contract validator
                                   │
                    ordered video assembly + audio
                                   │
            atomic output + checks + visual review packet
```

| Module | Responsibilities |
|---|---|
| CLI | config, doctor/init/plan/build/verify/cache/demo, stable exit codes, human logs + strict JSON |
| Remotion adapter | local installed Remotion APIs, composition metadata/scene range, dependency and toolchain identity, deterministic scene rendering |
| Planner | graph validation, content fingerprint, safe default invalidation, reasons and estimated dirty work |
| Trust engine | supported contract, declared+discovered input closure, scope checks, probes, audit mismatch handling |
| Local CAS | immutable blobs, action mapping, locks, atomic commits, corruption detection, LRU quota |
| Scheduler | bounded workers, cancellation, progress, cache recheck after lock |
| Media | FFmpeg/ffprobe execution, codec compatibility, exact timing, mux and separate audio |
| Reviewer | before/after contact sheet, changed ranges, thumbnail timing and optional low-res changed-scene MP4 |
| Report | versioned JSON, artifact paths, durations, cache policy, verification tier, reasons and warnings |

### ADR-01: TypeScript orchestration, native when it matters

- For v0.x use TypeScript (Node.js maintained LTS version selected and pinned after compatibility check) and npm distribution. The audience already uses Node for Remotion. Runtime code should have few dependencies and no AI/API dependencies. Invoke the existing rendering stack; FFmpeg and browsers already perform heavy work natively.
- Rust would be valuable for CPU-intensive native operations, codecs/visual computation or a standalone binary. The first release does not replace fframes GPU renderer, so choosing Rust for the coordinator alone does not guarantee faster video rendering.
- Profile before optimization. Measure time in discovery, hashing, cache I/O, Remotion frame rendering, encode, assembly, validation and previews. If there is a measured native-compute bottleneck, implement focused Rust module using stable interface (e.g. N-API or a subprocess) and prebuilt binaries, no Rust toolchain for users. Benchmark against pure TypeScript and ship only if benefit remains after transfer overhead.
- Keep planner pure (versioned JSON graph in/out) and adapter boundary so a Rust/Go CLI can replace core later if non-Node adoption justifies it. Avoid maintaining three stacks prematurely.
- FFmpeg is installed/located explicitly. Investigate Remotion's supplied FFmpeg via supported APIs without installing silently or bypassing licensing. Never bundle a codec binary without redistribution review ([FFmpeg legal](https://ffmpeg.org/legal.html)).
- Initial Python proof of concept is frozen as reference + tests. Do not implement a second parallel production stack.

## 5. Supported rendering contract and trust policy

Finite sampled frames cannot prove deterministic behavior of arbitrary React/JS. A time-shift probe comparing two offsets cannot prove independence across all offsets. A logged-request set is what happened during one run, not every conceivable branch. Hashing only declared files makes stale reuse possible; hashes protect bytes, not missing dependencies.

RenderDelta uses *conservative correctness* before maximum cache hit rate:

| State | Meaning | Behavior |
|---|---|---|
| CONTRACT_SAFE | Restricted supported adapter contract, dependency closure established/enforced within that contract, pinned tools/inputs; probes passed | Reuse on key match plus integrity validation and audits |
| OBSERVED | Static and observed dependencies collected, but completeness or time independence not established | Default rebuild; opt-in experimental reuse if explicitly selected, report risk |
| UNSAFE | Unknown scope, unpinned remote data, failed determinism, dependent mutable state, unsupported format/effect, mismatch detected | Rebuild/widen whole composition or stop safely; no silent reuse |

The trust status belongs to measured state, not a self-asserted manifest boolean. "Contract safe" is limited to the documented renderer/data model, not mathematical proof or a general security sandbox.

### Minimal safe Remotion geometry

For first alpha require separate independent composition IDs or explicit independent scene modules with their own frame clocks and local props. The adapter obtains actual duration and media settings using public APIs. Preserve exact global absolute frame position and start in the action key unless explicit isolated composition semantics remove the dependency. Don't automatically infer relative scope from a Sequence or a few matching probes.

A monolithic composition with arbitrary global logic can still render cleanly through existing renderer but is full-cache scoped for P1. Later allow range nodes only where dependency closure and temporal semantics are established. For dynamic scene discovery, support explicit scene registry rather than AST guesses, then progressively support safe generated adapters.

### Dependency closure

1. **Code:** derive transitive import/module graph for each allowed scene entry via supported bundler/module resolver, including dynamic imports where resolved. Shared modules, CSS, configuration, lockfiles, runtime versions and transforms included. Unbounded/dynamic dispatch invalidates conservative whole-project scope. Remotion supports bundler override APIs; whether a practical graph adapter works in the pinned version is a spike ([bundle](https://www.remotion.dev/docs/bundle), [renderer APIs](https://www.remotion.dev/docs/renderer)).
2. **Assets/fonts:** hash all allowed reachable local assets, including dynamic asset directory when paths cannot be determined statically; trace browser request/asset reads as supplemental evidence. Map local URL to canonical file path/digest. Preserve actual font bytes and distinguish system fallbacks. If browser/network interception is available through supported renderer integration, use it, otherwise conservative asset directory hash. [Puppeteer network events](https://pptr.dev/guides/network-logging) are an example; direct integration not verified.
3. **Remote data:** offline contract refuses unresolved HTTP resources and mutable external inputs. User can explicitly materialize remote assets first and pin checksum; no fetching from render core. Network blocking should be tested, not asserted.
4. **State:** environment allowlist; locale, timezone, font config, seeded RNG, toolchain version and runtime flags. Detect or flag time/randomness/external mutable state. Browser and app code can access data outside manifest, so enforced project-scope restriction or full fallback is essential. A packaged sandbox is not promised cross-platform; document boundary.
5. **Snapshot:** ensure inputs do not change while rendering; immutable input staging or recompute selected digest pre/post render. Concurrent mutation invalidates the attempt; don't publish inconsistent artifacts.
6. **Probe:** render selected first/middle/last/boundary frames twice from fresh controlled rendering context, compare canonical pixels. Deliberately test absolute shifts for declared reusable scenes; failure downgrades. Passing sample results improve evidence, not enough alone for reuse. Record seed, sampled frame indices, renderer identity and observed files.
7. **Shadow audit:** deterministic random + boundary subset on reused cache hits at configured cadence in alpha, compare fresh renderer outputs with stored source-frame or same-mode decoded evidence. Audit after changes to trust model; on mismatch stop, quarantine affected cache scope, require clean build, provide case. Report exact audited frame/hit counts and mismatch count, not “never stale.”
8. **Fallback:** if uncertain, widen fingerprint (entire known project inputs), rerender unknown scopes, or refuse. When uncertain whether dependencies are captured at all, disable reuse; don't default to blindly trusting the manifest.

Bazel's [sandboxing rationale](https://bazel.build/docs/sandboxing) illustrates why declared inputs without enforcement are insufficient. Treat execution of trusted user source as ordinary program execution, not security isolation; never run unreviewed commands from third-party projects.

## 6. Manifest, graph and cache

Example target config (illustrative; API not shipped):

```json
{
  "schemaVersion": 1,
  "adapter": {"kind":"remotion","entry":"src/index.ts","lockfile":"package-lock.json"},
  "profile":{"width":1080,"height":1920,"fps":{"num":30,"den":1},"colorSpace":"bt709","codec":"h264","mode":"encoded-segments"},
  "scenes":[
    {"id":"hook","compositionId":"Hook","propsFile":"scenes/hook.json","dependencyScope":"isolated","localAssets":["assets/pepper.png"]},
    {"id":"map","compositionId":"Map","propsFile":"scenes/map.json","dependencyScope":"isolated","localAssets":["assets/map.svg"]}
  ],
  "sharedInputs":["src/shared","fonts","remotion.config.ts"],
  "audio":{"mode":"none"},
  "output":"out/final.mp4"
}
```

Generated state records resolved duration in integer frames, actual toolchain versions, transitive closure, asset hashes, trust policy evidence, probe results and cache key; no user-set `deterministic: true`. Audio and transitions are unsupported schema modes until implemented; reject rather than approximate.

Graph: source/config/assets/toolchain -> scene actions -> optional transition/boundary nodes -> ordered visual assembly -> independent audio mix -> final mux -> verification/review. Each output has a versioned domain-separated canonical SHA-256 key and separate artifact content digest.

```
actionKey = SHA256(domainVersion, canonical({
  adapterVersion, runtimeIdentity, resolvedScene,
  semanticInputs: [path + bytesHash],
  sharedInputs, pinnedFonts, props,
  renderProfile, temporalContext,
  toolchain, policyVersion
}))
```

Runtime identity includes actual Node/Remotion/FFmpeg/Chrome versions, OS/architecture, GL mode, encoder name/version and explicit thread count, color settings, allowed environmental inputs affecting pixels. Include lockfile and relevant code. Keys are local-machine scoped when hardware/font equivalence is not established. Definition of canonicalization includes stable ordering, UTF-8, rational times, type-preserving values, path normalization/Unicode and case treatment, no mtime-only identity. Distinguish input action key from content checksum. Hash files lazily where safe but never accept mtime alone as proof. Profile cost of hashing multi-GB media.

**Invalidate examples:**
- Edit scene-local prop or image: affected scene, overlapping known boundary, assembly; no audio change if timing/sound independent.
- Edit shared font/theme: all consumers, conservative all if incomplete graph.
- Change intro duration: intro, absolute-timed or unresolved later scenes, timeline/audio/assembly; isolated scenes can reuse only when genuinely independent.
- Move isolated scene: reuse render; reorder final and rebuild audio mix if needed.
- Change music gain: video hits if visuals are not audio-driven; mix audio and remux.
- Unknown dynamic dependency or unstable input: unsafe; rebuild broad scope or reject.
- Change encoder/thread count/Chrome/font or profile: invalidate affected outputs.
- Corrupt/missing artifact: ignore, quarantine, rerender.
- Input mutation mid-render: discard temporary artifact and report retry.

### Storage

Default OS cache dir, one project-key namespace:
- macOS: ~/Library/Caches/renderdelta/<project-key>
- Linux: $XDG_CACHE_HOME/renderdelta/<project-key> (or ~/.cache)
- Windows: %LOCALAPPDATA%/RenderDelta/Cache/<project-key>

Do not store multi-GB caches beside source by default, or in iCloud/Dropbox/Drive/synced directories. Project stores small tracked config and optionally ignored reports; don't modify gitignore without showing the exact change during init. Provide `cache where`, `status`, `prune --dry-run`. Default quota (candidate 10GB, configurable and free-space aware); LRU based on last valid hit, protect active locks and blobs reachable by current build. User may select custom cache root only with warning for synced/unsafe paths.

```
actions/<prefix>/<action-key>.json  # expected profile, signature, input hashes, blob id, frame evidence
blobs/<prefix>/<blob-hash>          # immutable validated data
locks/<action-key>
tmp/<run-id>/
index/                              # metadata, access timestamps
reports/<run-id>.json               # private local by default
```

Per-action lock then recheck. Render to unique temp, validate exact count and stream metadata, compute digest, atomically install blob and publish metadata, fsync where appropriate. Crash in either phase recoverable; expired locks verified safely, not blindly stolen. Cache hit verifies artifact/mapping/key and cryptographic content integrity according to strict policy, measure cost. Atomic final output with previous good result preserved on any failure. No source deletion; GC can only delete known scoped cache entries and refuses symlink/path escape. Permit opt-in documented relaxed integrity strategy only if safe and labelled. No unsafe shell interpolation. `--allow-external` is explicit opt-in for trusted custom adapters.

## 7. Media design and verification

### Segment modes

A. **Lossless intermediate:** render clean deterministic frames or FFV1 segments, assemble canonical timeline, encode final once. Strongest pixel-equivalence reference, more storage and final encode time.

B. **Encoded cached segments:** narrow SDR, CFR integer/rational profile, silent H.264, closed GOP starting at keyframe, matching width/height/fps/pixel format/color matrix/transfer/primaries/range/level/profile/codec parameters and compatible sequence/picture parameter sets. Pin software encoder thread and flags; first alpha avoid B frames unless timing is tested. Assert exact decoded frame count per segment, packet timestamps/order and final boundary PTS/DTS. Do not infer compatibility from matching encoder arguments alone.

Use actual experiments to choose MPEG-TS vs MP4 vs lossless. MP4 edit lists and composition offsets can break assembly; TS has timebase/offset/discontinuity issues too. Raw Annex B carries no container PTS. Do not make TS/Annex B a pre-decided universal fix. Validate parameter-set/extradata and codec side data where applicable; SPS/PPS parity is necessary for the narrow chosen contract but not complete proof. Compare matched-clean segmented encoding vs incremental; a conventional single full encode may differ. Assess visual differences in boundary compression with SSIM/perceptual comparison, not a claim of bit-identical full-render quality. [FFmpeg concat documentation](https://ffmpeg.org/ffmpeg-formats.html#concat) explicitly requires matching stream parameters.

### Audio and transitions

Alpha visual-only explicit limitation; don't silently strip audio. If the project has audio that isn't supported, return clear unsupported status or use ordinary clean render; no broken final output. Next gate:
- independently mix timeline audio in sample units, with same rational time mapping, one encode and final mux. Avoid AAC padding/priming per scene.
- reference markers (click tracks lining up with frame flashes) check sample offsets across edits/reorder/insert. Validate duration, channels and sync.
- transitions use dedicated boundary nodes keyed by both source scenes + overlap; lookahead/behind expand dirty intervals. If global effects can't be isolated, enlarge scope or full build.
- keep sound-reactive graphics dependency in graph. Audio-only reuse is valid only when no visual depends on audio.

### Verification tiers

| Tier | When | Checks |
|---|---|---|
| Publish segment | Every cache miss | Probe, decode count, canonical timing/stream contract, actual SHA256, boundary frame hashes, source/renderer metadata |
| Every build | Final and reused artifacts | Action/policy identity, integrity, stream checks, ordered frames/timestamps, duration, output existence; don't rely on unreliable metadata frame counts |
| Visual sample | Alpha audits and changed boundary review | Deterministic selected frames plus before/after contact sheets; compare against stored evidence for corruption, fresh-render samples for semantic audits |
| Full | Explicit verify, CI, release, audit failure | Completely render clean baseline in same segmented mode and compare *all* decoded frames; later PCM/marker timing; report first mismatch |

Stored frame hashes alone can detect corrupted artifacts or decode mismatch, not stale content semantics. Fresh shadow probes are partial. Full clean verification costs a full render: make it explicit, run it in benchmarks and CI, not after every ordinary incremental build. No meaningfully unsafe output should be promoted to a successful artifact; error states must preserve existing good output.

## 8. Changed-scene visual loop — the actual agent advantage

Build review packet:
- stable scene ID, planned invalidation vs actual render outcome, precise source and final frame ranges, timeline movements (a moved scene is not a pixel change), reason chain and artifact URI/path;
- previous/current images at first/last frames, middle and changed boundary; label each precisely with frame/timecode, previous/current, scene ID;
- small contact sheet, optionally low-res only-changed-scene MP4; local files, no AI used;
- if no previous successful output, "initial render" rather than invented comparison; no preview generated by plan itself;
- no whole-video rescan by default, use captured segment artifacts where valid; report preview overhead independently;
- machine outputs let an agent see changes and debug, while a user sees simple “scene 4 updated, six scenes reused.”

Example human report (hypothetical):

```
6 scenes · 2700 frames
HIT  intro      inputs unchanged
MISS map        scenes/map.json changed
HIT  quote      inputs unchanged
HIT  portrait   inputs unchanged
HIT  facts      inputs unchanged
HIT  outro      inputs unchanged
HIT  narration  duration and audio inputs unchanged
Preview: out/review/map-before-after.png
Validation: stream contract + selected checks passed
Output: out/final.mp4
```

Do not conflate “sample checks passed” with “verified every frame.” A contact sheet is a human/agent review affordance, not automatic aesthetic assessment.

## 9. CLI/report contract

Proposed commands: doctor, init, plan, build (default incremental), verify, demo, bench, cache where/status/prune. `--clean` bypasses reuse and uses distinct output or explicit overwrite; full verification uses same rendering profile. JSON stdout exactly one schema-versioned object, progress/logs stderr; stable reason enum with per-node detail path + hash change. Output and report path explicit and local. Tests validate no secret env contents in shared report.

Reason codes: HIT, CACHE_MISS, INPUT_CHANGED, SHARED_CHANGED, PROFILE_CHANGED, TOOLCHAIN_CHANGED, TIMING_CHANGED, UNSAFE_SCOPE, UNDECLARED_INPUT, NONDETERMINISTIC, ABSOLUTE_TIME_DETECTED, AUDIT_MISMATCH, CACHE_CORRUPT, INPUT_MUTATED, UNSUPPORTED_MEDIA.

Exit codes candidate: 0 success; 1 unexpected internal; 2 invalid manifest; 3 missing prerequisites; 4 renderer failed; 5 media validation failed; 6 full verification mismatch; 7 cache trust violation; 130 cancellation where conventional. No silent fallback. User can use `--explain scene-id` for path/reason. User-facing logs show hit counts, actual timing, output path, validation status and concise remediation.

## 10. Benchmark and failure matrix

Primary metric: **elapsed time from a real user revision to agent having inspected the changed frames**, not speed of no-op or cache lookup. Compare changed revision vs full clean render of *the exact edited project*, on same machine, version, profile, quality and concurrency. Include cold overhead vs plain renderer, full clean scene-mode baseline, global-edit poor case, preview overhead and cache size.

Reference workload: real 90–180 s vertical 1080x1920 @30fps Remotion explainer with at least ten scenes and motion graphics, titles/maps, still and video assets; separate audio once supported. Use a real project not written only to flatter benchmark, with permission. Use a representative project only if programmatic scene source is available; existing final MP4 exports don't prove code-level dependency caching. Build on M3 Pro 18GB and representative Windows/Linux. Report five repetitions minimum (median, range, p95 labelled sample uncertainty), actual output frame equivalence and log raw timings. Cold baseline comparison is matched quality; do not artificially sleep or slow baseline. Track CPU/GPU, peak memory, read/write bytes and disk pressure, per-phase breakdown.

Release metrics:
- Candidate goal >=5× median for a small real isolated edit on reference project. Numbers not marketing claims until measured.
- Target cold overhead <10% or an honest alternative user tradeoff; show global font/theme edit expected near no speedup.
- 100% decoded frame equality against same-mode clean reference on deterministic supported fixtures.
- Zero known stale cache mismatches on tested adversarial matrix, not universal guarantee.
- Time-to-first-success <60 seconds for a tiny bundled demo on reference hardware after prerequisites; new projects one agent session with scaffold.
- Five external editors try on their own projects, >=3 repeat within two weeks. Pilot feedback before broad launch.

Adversarial cases, all automated fail-closed or safely reuse:
1. Two-level transitive import changes; dynamic imports/asset paths; replaced same-name font, media bytes and shared CSS.
2. Remote URL or network fetch, time/randomness, unseeded particles, locale/timezone, hidden env variable, OS-font fallback, browser/GL mode/version change.
3. Scene that reads absolute time; earlier scene duration changes; calculateMetadata from data; after scene reorder/insert; global theme edit.
4. Same inputs different encoder threads/hardware, parameter set, profile or frame count; MP4 offsets/TS drift, GOP boundary, CFR, colorspace/metadata.
5. Corrupt action metadata/blob, incomplete publication, one missing blob, simultaneous builds, cancellation after blob then before metadata, quota exhaustion, held lock and orphan GC.
6. Symlink escape, path traversal, case behavior, Unicode NFC/NFD, filenames with quote/spaces, future mtime, input mutation.
7. Audio click/flash exact sync at boundaries, transitions with overlapping inputs, continuous state (fall back).
8. Unsafe external argv without opt-in, malformed report, unexpected external state, non-deterministic probe, injected failure, previous final output preserved.

Do not report hypothetical math as performance. Example only: full 240s, 10/90 seconds dirty and 12s overhead → ~39s (6.2× under uniform scene cost). GPU render and cache savings multiply only when workloads actually permit both, never claim fframes-level acceleration from choice of Rust.

## 11. Release roadmap and ownership

| Phase | Deliverable | Gate |
|---|---|---|
| P0 complete | Python standard-library + FFmpeg POC, three integration tests | Measured 2.2× one-scene revision on 9s synthetic; all 216 decoded frames equal same-mode clean reference. |
| P0.5 | Narova vs existing Remotion integration feasibility spike | 1–2 week timebox, written continue/contribute/pivot decision; real setup/time/correctness data where possible. |
| P1 alpha | TypeScript/npm planner, action cache, restricted Remotion adapter, trust policy, probe and visual packet | Real 90s+ video and representative edit, five trials, verified decoded equality, safe dependency failures; no audio support claim. |
| P2 | Separate audio, boundary nodes, full A/V verification | Sample marker drift and boundary tests, audio-only reuse verified. |
| P3 | Agent skill, exact npm install, doctor/help/demo, all target OS and CI, issue templates, docs | Five outsiders with existing projects succeed without help; artifact license checks. |
| P4 | Additional renderer adapters only from actual demand, native optimizations if profiling justifies | Repeat measurable outcome, no cold regression. |
| P5 | Public release/launch (repo may exist before code release) | Repro logs, audit counts, matched benchmarks, README honesty and compatibility. |

Production file layout target:
```
packages/cli/                  # CLI, output/report schema
packages/core/                 # planner, fingerprints, trust types, cache
packages/adapter-remotion/     # adapter using local supported renderer
packages/media/                # local FFmpeg and validation
packages/review/               # contact sheets and changed previews
fixtures/                      # self-generated tiny and adversarial examples
benchmarks/                    # manifest, reproducible scripts, raw logs
skills/renderdelta/SKILL.md    # copy-paste coding-agent workflow
docs/                         # architecture, limitations, trust contract
```
Start one package/monorepo only when useful; no over-engineering. Tests first, Node built-in runner or minimal test dependency. CI lockfile reproducibility, supported Node versions, Linux/macOS/Windows. Optional Rust crate only after profiling. Don't package empty commands or broken stubs as released product.

### What is done today

P0: source ZIP, Python+FFmpeg, synthetic no-audio 640×360 24fps three 72-frame scenes on Linux cloud. Cold 3.366s, one-scene revision 1.233s, fresh same-edited full 2.707s = 2.20× speedup / 54.45% lower elapsed; one observation, not production benchmark. 216 decoded frames matched, and untouched first 144 frames matched original. Three integration tests passed (asset invalidation, corruption, safe explicit external-command handling). No Remotion-native integration, audio, transition, universal automatic dependency discovery, hardware performance proof or production concurrency claim. Keep test logs and code separate from aspirational doc.

## 12. Security, license, launch and maintenance

MIT core proposed for public repo, dependency and demo-asset licenses separately respected. Existing Remotion license applies to installed renderer ([FAQ](https://www.remotion.dev/docs/license/faq)); no bypass, no affiliation, no redistribution of proprietary software. Review SPDX metadata and FFmpeg license obligations before distribution. No unauthorized private Pepper Queen assets or user data in public repo; synthetic assets first.

Make repo README straightforward: project in early alpha/development; actual working P0 demo and known limits only; intended Remotion support not yet shipped; no npm badge, API, install commands or claims that don't exist. Keep release tags and versioning real; issue labels for bugs, adapter, cache trust, UX. Use reviewable changes/PRs and CI; no public package until tested. Clear contributing guide, issue reproduction with sanitized doctor log, no uploading raw private footage.

Launch demo: split screen same one-word edit on one real expensive 2–3 minute video. Left plain matched-quality renderer, right RenderDelta reuses scenes and agent views actual contact sheet. Real logged timings with exact machine/profile. If right finishes first, the idle wait is the hook. Lead with “Change one scene. Render one scene.” only under supported contract, actual results. Avoid claiming fastest in the world or guaranteed viral installs. Community feedback, then Show HN/X/LinkedIn and Remotion community where rules permit, only after owner approves external outreach.

## 13. Independent reviewer checks before production

- Does the candidate Narova integration materially beat this plan? Compare hands-on and record blockers instead of guessing.
- Does the chosen Remotion version expose sufficient local assets/module graph/renderer metadata? Which dynamic dependencies must conservatively widen?
- Are isolated scene clocks actually isolated? Does change of global position affect rendering? Confirm with fixtures and protocol, not sample-only trust.
- Can cache format be stream-copied with exact frame/timecode invariants? Test TS/MP4/lossless, same-mode baseline and quality at boundaries; choose from actual results.
- Is baseline fair (same profile, resolution, hardware, same edited content)? Measure full time-to-view including visual packet.
- Can another normal user use one agent prompt and finish in one session? What are the top installation failures?
- Is TypeScript orchestration overhead meaningful? Profile before adding Rust, document native module distribution maintenance cost.
- Are output and cache atomic, safe on interruption/concurrency, and restricted to intended paths? Does an unsafe cache ever produce a success result?
- Is every README claim tested and evidence-linked? No package publish, public speed claim or wide adapter promises if gates unmet.

**Decision:** proceed to P0.5/P1 narrowly; retain the optional Rust path; build the verification and agent visual loop as the main differentiation. Reassess first real performance and integration evidence before expanding or announcing a production release.
