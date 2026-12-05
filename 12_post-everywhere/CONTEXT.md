# CONTEXT.md — 12 Post Everywhere

Last updated: 2026-11-23

## Stage Contract
1. **Inputs:** `08_make-the-carousel-and-pin/output/<slug>/` (slides and pin), `09_write-the-short-and-captions/output/<slug>/captions.md`,
   `11_render-the-short/output/<slug>/short.mp4`, `_shared/client.json` (`social`: GHL location and connected accounts),
   `references/posting-rules.md`. Rooms 08, 09 and 11 must be `reviewed`, and room 06 must be `reviewed` (the blog post is live).
2. **Process:** a script packages each platform's post (carousel and pin images, the short, its caption). By default it is a
   dry run that prints what would be posted where. With `--post` it sends each post through GoHighLevel Social Planner,
   using the GHL location named in `client.json` for this brand.
3. **Outputs:** `output/<slug>/post-plan.md` (the dry run) and `output/<slug>/post-log.md` (what was sent, when, links).
4. **Human check:** Adam reads `post-plan.md` and says yes in this session for this slug. Only then `--post`. `review.md` says `reviewed`.

## L3 / L4 folders
- `references/`: constraints. `posting-rules.md` (platforms, order, times), later `run.py`.
- `output/<slug>/`: material. The plan and the log.

## Bucket: 60% SCRIPT
Packaging and sending are deterministic. No model writes anything here.

## Script vs. AI
- Script: package, dry run, send, log.
- AI: nothing. Captions come from room 09 unchanged.

## Status
Card only. `references/run.py` is not built yet. It reuses Adam's `post_social.py` logic but must read the GHL location from
`client.json`; the old script hard-codes the Adam James Speaks location and must not be used as is.

## Never do this
- Never post without Adam's yes for this exact slug, every time. A standing yes does not exist for social posts.
- Never post to a brand's account with another brand's GHL location. The location comes from `client.json` only.
- Never post before the blog post is live, or before rooms 08, 09 and 11 are `reviewed`.
- Never edit a caption in this room. Change it in room 09 and get a fresh yes.
- Never type or store an API key in a tracked file. Keys live in `.env.local`.
