# CONTEXT.md — 10 Make the Voice and Sound

Last updated: 2026-11-23

## Stage Contract
1. **Inputs:** `09_write-the-short-and-captions/output/<slug>/script.json` (room 09 `reviewed`),
   `references/audio-rules.md`.
2. **Process:** a script makes the voiceover with a free local voice (Kokoro), finds each word's start time
   (Parakeet), places sound effects on the cue beats, picks a music bed from the free CC0 catalog and mixes them.
3. **Outputs:** `output/<slug>/voice.wav`, `output/<slug>/word-times.json`, `output/<slug>/mix.wav`,
   `output/<slug>/music-credit.txt` (file name and license of the bed used).
4. **Human check:** Adam listens to `mix.wav`. Yes = `review.md` says `reviewed`. Then room 11.

## L3 / L4 folders
- `references/`: constraints. `audio-rules.md` (voice, loudness, music level under the voice, allowed cues), later `run.py`.
- `output/<slug>/`: material. The audio files.

## Bucket: 60% SCRIPT
Speech synthesis, timing and mixing are deterministic and free. No paid API.

## Script vs. AI
- Script: voice, word timing, effects, music, mix, length check (20–40 seconds).
- AI: nothing.

## Status
Card only. `references/run.py` is not built yet. Copied files from the MIT repos keep their notices in `CREDITS.md`.

## Never do this
- Never run unless room 09 is `reviewed` for this slug.
- Never change a word of the script. If the timing is wrong, fix the audio, not the words.
- Never use a music file without writing its license to `music-credit.txt`.
- Never call a paid voice API (ElevenLabs) without asking, every time.
