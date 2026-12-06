# HANDOFF: Safe Harbor SEO engine, blind-spot post live (2026-12-05)

## Start here
Open Claude Code in `C:\Users\1alph\seo-engine-icm-starter`, then say: "Read HANDOFF_STATE.md and continue."
**First thing to do:** build the scripts for rooms 08-12 from `_build/gsd-brief.md` (GSD), starting with room 08.

## Where things stand
- Done:
  - Blind-spot post LIVE: https://www.safeharborbehavioralhealth.com/blog/why-motivated-people-still-struggle-blind-spot (PR #7, merged 5 Dec). Page checked: 200, reviewedBy, FAQPage, /contact link.
  - Room 04 sign-off: Lisa gave a verbal OK to all 4 flags; Adam ticked the sheet himself. Recorded in `review-sheet.md` and `review.md`.
  - Room 05 fix (commit e304d7f): markdown links in FAQ answers now become plain text in the FAQ schema.
  - Rooms 08-12 room cards committed (51e85be). `_build/gsd-brief.md` written.
- In progress:
  - Rooms 08-12 have CONTEXT.md only. No scripts yet.

## Next steps (in order)
1. GSD builds the room 08-12 scripts (graphics.py stills, Kokoro TTS + align, audio mix, render, brand-aware post). Test on a `zz-` slug. Keep MIT notices in `CREDITS.md`. (Claude)
2. First full run of rooms 08-12 on the blind-spot post. AWS render is paid: ask first. Posting: Adam's yes every time. (Claude, then Adam)
3. Room 07 weekly report around 12 Dec shows how the post ranks. (Claude)

## Waiting on Adam
- Move the engine into `adam-brain\_shared\seo-engine\`? It will serve all sites, not just Safe Harbor. Nothing moved yet.
- Safe Harbor GHL sub-account: which social accounts are connected; Adam types its API key into `.env.local` himself.
- Lisa's profile URL (`client.json` reviewer.url) and the Saturday hours.
- Whether to commit `_archive/` (old zz- drafts, and the room 05 outputs moved there on 5 Dec).

## Key facts
- Room 05 fails if the article has 0 links to the site. Fix by linking existing words (e.g. "Call us" -> /contact), so the reviewed words stay the same.
- Room 05 won't re-run if its output folder exists. Move the old folder to `_archive/05_add-search-markup/`, never delete.
- Claude may not tick room 04 flags (Claude Code's safety check blocks it). The reviewer or Adam ticks them. Exact format: `- [x] OK` (no space inside the brackets).
- Future articles name Lisa M. Banks as reviewer until changed back.
- `_shared/autopilot.json` `state` is null on purpose, so the daily checker will NOT read reviewer replies. Claude reads them by hand.
- Windows tasks: `SafeHarbor-SEO-Autopilot-Sunday` (Sun 8 AM), `SafeHarbor-SEO-Autopilot-Check` (7, 12, 18). PC must be on.
- Composio Gmail alias `safeharbor` = default sender.
- Repos for rooms 08-12 (MIT, keep notices): `C:\Users\1alph\claude-animation-skills`, `C:\Users\1alph\vox-style-animation`.
- Nothing posts for Safe Harbor without Adam's yes every time.
- Write JSON/review.md without a BOM (PowerShell `Set-Content -Encoding utf8` adds one and breaks parsing).
- Search Console data starts 2026-11-17. Never delete `public/google4f8af9f121926fc0.html` on the site.
- Site repo: `C:\Users\1alph\safeharbor-behavioral-health\safeharbor-behavioral-health` (work off `origin/main`).
