# CONTEXT.md — 08 Make the Carousel and Pin

Last updated: 2026-11-23

## Stage Contract
1. **Inputs:** `04_expert-reviews-it/output/<slug>/approved.md`, `_shared/client.json` (business name, brand colors, fonts),
   `references/slide-rules.md`.
2. **Process:** a script copies up to 7 key lines from `approved.md` word for word into `slide-spec.json` (one line per slide,
   first slide = the title, last slide = the call line and phone), then renders the stills with Adam's existing
   `graphics.py stills` (no Remotion: its license is paid above 3 people).
3. **Outputs:** `output/<slug>/slide-spec.json`, `output/<slug>/slide-1.png` … `slide-7.png` (1080×1350),
   `output/<slug>/pin.png` (1000×1500).
4. **Human check:** Adam looks at all 8 images. Yes = `review.md` says `reviewed`. Then rooms 09 and 12 may use them.

## L3 / L4 folders
- `references/`: constraints. `slide-rules.md` (slide count, max words per slide, which lines may be used), later `run.py`.
- `output/<slug>/`: material. The spec and the images.

## Bucket: 60% SCRIPT
Choosing lines by rule and drawing text on a background is deterministic. No model writes anything here.

## Script vs. AI
- Script: pick lines, write the spec, render the stills, check sizes.
- AI: nothing. Lines are copied, never rewritten.

## Status
Card only. `references/run.py` is not built yet.

## Never do this
- Never reword, shorten or invent a line. Every slide line must appear in `approved.md` exactly.
- Never run unless room 04 is `reviewed` for this slug.
- Never use a stock photo of a person or any client or patient image.
- Never let a slide state a result or a promise that the article does not state.
