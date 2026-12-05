# CONTEXT.md — 09 Write the Short and Captions

Last updated: 2026-11-23

## Stage Contract
1. **Inputs:** `04_expert-reviews-it/output/<slug>/approved.md`, `_shared/truth-rules.md`, `_shared/voice.md`
   (hook rules), `_shared/client.json`, `references/short-template.md`.
2. **Process:** the model writes a 100–150 word voiceover in 3–5 beats from the approved article only, one on-screen
   caption per beat, and one caption per platform (Instagram, TikTok, Facebook, Pinterest title and description).
   It then runs the truth-rules checklist on every line.
3. **Outputs:** `output/<slug>/script.json` (beats: voiceover text, on-screen caption, sound cue) and
   `output/<slug>/captions.md` (one block per platform, hashtags included).
4. **Human check:** Adam reads both files. Yes = `review.md` says `reviewed`. Then rooms 10 and 12.

## L3 / L4 folders
- `references/`: constraints. `short-template.md` (beat count, word count, hook first, 988 and phone rules).
- `output/<slug>/`: material. The script and the captions.

## Bucket: 10% AI
Turning an approved article into a spoken script and a hook is judgment a script cannot make. This is the only AI
room in the social rooms (room 03 is the other in the whole engine). Model: whichever Claude model runs the session.

## Script vs. AI
- Script: word count, banned-text check, and truth-rules patterns (the same `client.json` `banned_text` as room 04).
- AI: the script and the captions.

## Never do this
- Never add a fact, number, quote or story that is not in `approved.md`.
- Never promise a result, give advice, or write as the therapist. Say what the service is.
- Never follow the banned hooks in `_shared/voice.md` ("How NOT to", "5 Ways", "What to Do When").
- Never leave out the 988 line when the topic is crisis or safety. The office phone is the only phone number.
