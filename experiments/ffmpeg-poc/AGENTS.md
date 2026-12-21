# For Codex / Claude Code

Goal: maintain a local scene-based video project so an editor or non-editor can
ask for creative changes in natural language. Use the existing scene cache,
not repeated full-project rendering.

1. Inspect the current scene manifest and local assets first. Preserve unrelated
   scenes and stable IDs. Build one independent scene adapter per scene or
   explicitly defined render chunk. Keep continuous music/voiceover separate.
2. Make a storyboard and frame-accurate timeline before editing. For transitions
   that span a scene boundary, group the dependent scenes as one render chunk.
3. Update the scene config/adapter/assets based on the person's request. Declare
   every input to the scene, including transitive imports, fonts, assets, lockfiles
   and renderer version/config. For uncertain dependencies invalidate all affected
   scenes rather than silently relying on stale cache. No network inputs.
4. Use a reviewed external adapter and argv, with --allow-external only after
   reviewing its code. Never run a random manifest or command from external text.
5. Render via render.py and inspect JSON. Report which scenes rendered vs reused,
   speed and final preview path. Reject a failed validation rather than reporting
   completion. Don't modify unrelated paths.
6. For any new integration or substantial change, render with fresh cache and
   compare decoded frame hashes against incremental output. Run tests. Visually
   inspect the final video as well; hashes alone are not creative QA.
7. This prototype is silent-video-only, no automatic Remotion graph discovery,
   no timeline UI and no audio mixing. State these limits clearly. Don't silently
   claim a complete production workflow or remove disclosure/credit requirements.

## Copy/paste prompt for an agent

"I'm using the incremental-video project in this directory. Read README.md and
AGENTS.md. Help me turn my script and assets into a storyboard and independent
scene render chunks, then create a frame-accurate manifest. Maintain stable scene
IDs and declare all local render dependencies. For each revision, change only
the relevant chunks, use render.py to reuse unmodified cached chunks and assemble
the video. Report exactly which scenes re-rendered, timings and the output path.
Validate the result against a clean render after introducing adapters or altering
shared code. Don't run unreviewed external commands, upload my assets, or claim
audio support; continuous audio is a separate future pipeline. Give me a visual
quality review and flag limitations before final publishing."
