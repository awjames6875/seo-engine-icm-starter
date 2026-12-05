# GSD brief: scripts for social rooms 08-12

Written 2026-11-23. Read `CLAUDE.md`, root `CONTEXT.md`, and each room's `CONTEXT.md` first. The cards are the contract.
Build ONE room at a time, in order, and stop after each so Adam can review.

## Rules for every script
- Same style as `04_expert-reviews-it/references/run.py` and `06_publish-to-the-blog/references/run.py`:
  Python, stdlib first, camelCase functions with verbs, `py` on Windows, one file at `<room>/references/run.py`,
  usage in the docstring, refuse with a clear message when a gate is not met, never overwrite an existing run folder.
- Gate: read `readReviewStatus` from `_shared/status.py`. A room runs only when the rooms its card names are `reviewed`.
- Write only to `<room>/output/<slug>/`. Write JSON and review files WITHOUT a BOM.
- No paid API call. The only paid step is the AWS render in room 11, and it needs an explicit `--aws` flag plus Adam's yes.
- Never commit secrets. Keys live in `.env.local`.
- Test every script on a `zz-` slug (copy the blind-spot `approved.md` into a zz- room 04 run), then delete the zz- runs.
- Keep it simple: no abstractions for one use, no extra features.

## Room 08: `08_make-the-carousel-and-pin/references/run.py <slug>`
- Pick up to 7 lines from `04_.../output/<slug>/approved.md` by rule in `references/slide-rules.md` (write that file too):
  slide 1 = the title, last slide = the call line with the office phone, middle slides = section headline plus its first sentence.
  Lines are copied word for word. A slide line not found in `approved.md` is a bug.
- Write `slide-spec.json`, then render 7 PNG at 1080x1350 and `pin.png` at 1000x1500 with Adam's existing `graphics.py stills`.
  No Remotion (paid license over 3 people).
- Find `graphics.py` first (search Adam's video tools and skills). Record its path in `references/slide-rules.md`.
  If it cannot be found, stop and ask Adam. Do not write a new renderer.
- Colors and fonts from `_shared/client.json`. Max 2 fonts, 3 colors.

## Room 09: `09_write-the-short-and-captions/` (the only AI room)
- No script builds the text. Write `references/short-template.md` (beats, words, hook rules, 988 and phone rules) and a small
  `references/run.py <slug> --check` that validates `script.json` and `captions.md`:
  word count 100-150, 3-5 beats, every sentence appears in or is a close restatement flagged for Adam, `client.json` `banned_text`,
  hook rules from `_shared/voice.md`, phone is the office number only.
- `script.json` shape: `{"beats":[{"voiceover":"...","caption":"...","cue":"whoosh|pop|none"}]}`.

## Room 10: `10_make-the-voice-and-sound/references/run.py <slug>`
- Voice: Kokoro locally. Word times: Parakeet via sherpa-onnx. Source (MIT, keep the notice, add to `CREDITS.md`):
  `C:\Users\1alph\claude-animation-skills` (`tools/tts_kokoro.py`, `tools/align.py`, `template/audio.py`).
- Music: pick one CC0 bed from `C:\Users\1alph\vox-style-animation` catalog (`catalog.json`); write file name and license to `music-credit.txt`.
  `make_bed.py` is the fallback. Link the catalog, do not copy it.
- Mix voice over music, loudness rules in `references/audio-rules.md` (write it). Total 20-40 seconds, else stop.

## Room 11: `11_render-the-short/references/run.py <slug>`
- Scenes from `script.json` plus `word-times.json`: stick-figure rig (`web/chars.js`, MIT, copy with notice), captions timed to words,
  safe zone for 1080x1920. Preview render locally to `short.mp4`.
- `--aws` renders the final on AWS only after Adam gives the cost. Print the estimate and stop unless `--aws --yes` is given.
- Write `render-log.md` (how, time, cost). Never use Remotion.

## Room 12: `12_post-everywhere/references/run.py <slug>`
- Dry run by default: write `post-plan.md` (platform, assets, caption, GHL location) and print it. `--post` sends via GoHighLevel.
- Read the GHL location and connected accounts from `client.json` `social`. Add that block to `_shared/client.example.json` (placeholders only).
- Do NOT reuse `post_social.py` as is: it hard-codes the Adam James Speaks location. Read it for the API shape, then write the new code brand-aware.
- Refuse unless rooms 06, 08, 09, 11 are `reviewed` for the slug. Never post without Adam's yes for that slug in the same session.
- If no GHL key is in `.env.local`, stop and say so. Adam types it himself.

## Done when
Each script passes its zz- test, each room `CONTEXT.md` Status line is updated, `Last updated` bumped, and `tasks/build-log.md` has an entry.
