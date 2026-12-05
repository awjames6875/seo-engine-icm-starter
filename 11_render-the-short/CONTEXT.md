# CONTEXT.md — 11 Render the Short

Last updated: 2026-11-23

## Stage Contract
1. **Inputs:** `09_write-the-short-and-captions/output/<slug>/script.json`, `10_make-the-voice-and-sound/output/<slug>/word-times.json`
   and `mix.wav` (rooms 09 and 10 `reviewed`), `references/scene-rules.md`.
2. **Process:** a script builds the scenes (simple stick-figure characters, on-screen captions timed to the words),
   renders a vertical MP4 locally as a preview, and only renders the final on AWS after Adam says yes to the cost.
3. **Outputs:** `output/<slug>/short.mp4` (1080×1920, 30 fps, H.264, 20–40 seconds) and `output/<slug>/render-log.md`
   (how it was rendered, time, cost).
4. **Human check:** Adam watches `short.mp4` with sound. Yes = `review.md` says `reviewed`. Then room 12.

## L3 / L4 folders
- `references/`: constraints. `scene-rules.md` (look, caption size and safe zone, character set), later `run.py` and the scene files.
- `output/<slug>/`: material. The video and the log.

## Bucket: 60% SCRIPT
Timing and drawing are driven by word times, so they are deterministic. The model does not design scenes per run.

## Script vs. AI
- Script: scenes, captions, preview render, final render, size and length check.
- AI: nothing.

## Never do this
- Never start a paid AWS render without telling Adam the estimated cost and getting a yes, every time.
- Never run unless rooms 09 and 10 are `reviewed` for this slug.
- Never show a real person, a client, or any patient image. Characters are simple drawn figures only.
- Never put any text on screen that is not in `script.json`.
- Never use Remotion (paid license over 3 people).
