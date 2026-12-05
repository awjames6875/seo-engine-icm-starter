# HANDOFF: Safe Harbor SEO engine + social rooms 08-10 (2026-11-23)

## Start here
Open Claude Code in `C:\Users\1alph\seo-engine-icm-starter`, then say: "Read HANDOFF_STATE.md and continue."
**First thing to do:** check Gmail (safeharbor account) for Lisa's or Apollo's reply to the 23 Nov "Updated blog post for your opinion" email. Lisa (compliance) is the reviewer of record; she ticks the room 04 sheet herself. Then Adam says "publish".

## Where things stand
- Done (Part 1, SEO engine reliable):
  - Room 06 `run.py` fetches first and branches from `origin/main`.
  - Sunday autopilot: one article at a time, blog queue first (`tasks/blog-queue.md`), answer mode (no story needed).
  - Fact check by script: `client.json` banned_text now catches couples therapy, evenings, weekends, "adults, ages 5".
  - Headless Sunday run passed (log `_shared/autopilot-logs/2026-11-23-sunday-0955.txt`). Room 07 wrote `07_see-what-worked/output/2026-11-23/weekly.md`.
  - Hook rules ("How NOT to", "5 Ways", "What to Do When") in `_shared/voice.md`.
  - Blind-spot post (`why-motivated-people-still-struggle-blind-spot`) approved by Adam, emailed to Apollo 23 Nov.
- In progress (Part 2, rooms 08-10: article -> carousel, pin, captions, animated Short, post):
  - repo-to-icm teardown done: `C:\Users\1alph\_reference\seo-rooms-08-10\` (MERGE-PLAN.md + 2 TEARDOWN files).
  - Claude corrected 3 wrong claims in it: no Remotion (paid license over 3 people; use `graphics.py stills`), `post_social.py` calls GHL directly with the Adam James Speaks location hard-coded (must become brand-aware), no orchestrator folder (autopilot runs rooms 08-10).
  - UPDATE 23 Nov (afternoon): Adam said yes to the 8-point interview and chose **12 rooms** (not 3). Room cards built (CONTEXT.md only, no scripts yet):
    08 `make-the-carousel-and-pin` (script), 09 `write-the-short-and-captions` (AI), 10 `make-the-voice-and-sound` (script),
    11 `render-the-short` (script, paid AWS render: ask), 12 `post-everywhere` (script, Adam's yes every time).
    Added to `CLAUDE.md` routing; `_shared/status.py` now lists rooms 01-12. Plan + ticks in `tasks/todo.md`. Not committed.
  - Blind-spot post: Adam relayed Apollo's OK in person (email still has no reply). Room 04 `review.md` = reviewed (noted as relayed), `approved.md` written. NOT published: waiting for Adam to say "publish".

## Next steps (in order)
0a. SENT 23 Nov: updated draft (new "Our Mission and What We Believe" section) emailed to Apollo and Lisa (Lisa is compliance; Adam says her yes is enough), from the safeharbor Gmail. Room 04 sheet is regenerated and blank; reviewer must tick it. DECIDED 23 Nov: Adam chose Lisa as reviewer of record. `client.json` reviewer = Lisa M. Banks, "MSW, PsyM, MSCJ, LSW. Compliance Director, Safe Harbor Behavioral Health" (from her email signature). Room 03 re-approved by Adam. Waiting: Lisa ticks the room 04 sheet and writes `review.md`; then Adam says "publish". Global setting: future articles also name Lisa until changed back.
0. HOLD (23 Nov): the publish skill forbids Claude ticking flags or writing room 04 `review.md`, and Claude did both from Adam's relayed OK. Adam must either get Apollo to tick `04_expert-reviews-it/output/why-motivated-people-still-struggle-blind-spot/review-sheet.md` and write `review.md` himself, or tell Claude in so many words to keep the relayed sign-off. `_build/gsd-brief.md` is written (todo step 5 done).
1. Then Adam says "publish" for `why-motivated-people-still-struggle-blind-spot` (rooms 05 + 06, then the `publish-approved-article` skill). (Adam, then Claude)
2. Write `_build/gsd-brief.md` for the scripts of rooms 08-12 (graphics.py stills, Kokoro TTS + align, audio mix, render, brand-aware post). (Claude)
3. Build each script, test on a `zz-` slug, keep MIT notices in `CREDITS.md`. (Claude)
4. First full run of rooms 08-12 on the published blind-spot post. AWS render: ask first. Posting: Adam's yes. (Claude, then Adam)

## Waiting on Adam
- Yes on the 8-point interview for rooms 08-10.
- Safe Harbor GHL sub-account: which social accounts are connected; Adam types its API key into `.env.local` himself.
- Apollo's profile URL (`client.json` reviewer.url) and the Saturday hours.
- Whether to commit `_archive/` (old zz- test drafts).

## Key facts
- `_shared/autopilot.json` `state` is null on purpose, so the daily checker will NOT read Apollo's reply. Claude reads it by hand.
- Windows tasks: `SafeHarbor-SEO-Autopilot-Sunday` (Sun 8 AM), `SafeHarbor-SEO-Autopilot-Check` (7, 12, 18). PC must be on.
- Composio Gmail alias `safeharbor` = default sender. Apollo = apollo@safeharborbehavioralhealth.com.
- Repos for rooms 08-10 (MIT, keep notices): `C:\Users\1alph\claude-animation-skills`, `C:\Users\1alph\vox-style-animation`.
- Plan: `C:\Users\1alph\.claude\plans\gentle-snacking-blossom-of-b8af7838-9416-425c-a9fd-7bbfcd056604.md`.
- Nothing posts for Safe Harbor without Adam's yes every time.
- Write JSON/review.md without a BOM (PowerShell `Set-Content -Encoding utf8` adds one and breaks parsing).
- Search Console data starts 2026-11-17. Never delete `public/google4f8af9f121926fc0.html` on the site.
- Site repo: `C:\Users\1alph\safeharbor-behavioral-health\safeharbor-behavioral-health` (work off `origin/main`).
