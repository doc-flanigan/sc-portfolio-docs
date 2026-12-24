# SEO desk — network notes

Shared notes for Scott's SEO assistant (the SEO desk) and Claude Code.
Network-wide rules live here. Each site repo keeps that site's to-dos in its own `docs/seo-desk.md`.

**As of:** 2026-12-01

Files in this folder:

- [ideas-board.csv](ideas-board.csv) — ranked content ideas
- [phase-out.csv](phase-out.csv) — keep/redirect evidence (Search Console, 91-day and 28-day windows)
- [audits/2026-12-01-referral-landing.md](audits/2026-12-01-referral-landing.md) — referral landing page audit

## Rules

Shared rules for every Star Citizen site (from Scott's SEO desk, Dec 1 2026):

- Referral code `STAR-GCQJ-N6NC`. New accounts get 50,000 UEC at signup. Never change the code.
- Scott checks the code daily. All copy, meta, schema, and ads must say "checked daily" / "verified daily", never "monthly". Show a visible "last verified" date driven from one source.
- Live Google Ads copy (keep site wording consistent): headline "Verified Daily"; callout "Code Checked Daily"; callouts "50,000 UEC Signup Bonus", "Free Starter Guides", "Unofficial Fan Guide", "Plain-English Steps". The ad says "No Purchase Needed", so pages must plainly say a free account gets the bonus and playing needs a game package.
- [dayonecitizen.com/referral-code](https://dayonecitizen.com/referral-code) is the one canonical referral page. No other page or site should target "star citizen referral code"; link to it instead.
- Hub = dayonecitizen.com. Keep: starcitizenhelp.com (moves 1:1 to help.dayonecitizen.com on Jan 5, 2027; the old domain keeps redirecting), freeflyevent.com, iheldtheline.com, bestspacesim.com, verifytheverse.com (the live Verify the Verse Q&A app). Redirect after Jan 1, 2027: o7meaning, o7citizen, pledgemeaning, screferralreward, screferralbonus (targets in the table below and in [phase-out.csv](phase-out.csv)). highestfundedgame.com 308s to https://dayonecitizen.com/ (homepage) as of 2026-12-02, ahead of Jan 1, by Doc's decision. 42ndsquadron.com's 308 to iheldtheline.com has been live since Oct 1, 2026 (verified Dec 1, 2026). No retiring domain may redirect to starcitizenhelp.com or help.dayonecitizen.com.
- Expired events: Free Fly ended Nov 27, 2026. Remove dated "upcoming" claims that have passed.
- Unofficial fan site. Don't add claims that aren't already true.

## Sites

| Site | Role |
|---|---|
| dayonecitizen.com | Hub. Holds the one canonical referral page at `/referral-code`, plus redeem codes, next wipe, and tools. `/referral-code` was reworked and is live (dayonecitizen-main PR #252, c8597ac, Dec 2, 2026). `/referral-code/not-working` returns 308 to `/referral-code#not-working` (folded into the main page). |
| starcitizenhelp.com | Keep. The network's traffic engine: in-game help guides (CCU chains and keybinds lead). Moves 1:1 to help.dayonecitizen.com on Jan 5, 2027 (fallback Jan 6; same paths). The old domain keeps redirecting indefinitely. |
| freeflyevent.com | Keep. Free-fly funnel. Almost all clicks are on the homepage for "star citizen free fly" and variants. |
| iheldtheline.com | Keep. Squadron 42 funnel. Hold for the next SQ42 news cycle. `/odin-system`, Sep 1 to Nov 28, 2026: 13,869 impressions and 2 clicks; spam query "odiniv.space -odin188" was 13,616 impressions and 1 click, so real demand is 253 impressions and 1 click. Confirmed in GSC on Dec 1, 2026. |
| bestspacesim.com | Keep. Comparison funnel (Star Citizen vs Elite Dangerous and related pages). Small, still working. |
| highestfundedgame.com | Live 308 as of 2026-12-02, ahead of Jan 1, 2027, by Doc's decision. Every path goes to https://dayonecitizen.com/ (homepage). fundedgame-site c51e857 + e52e61e. mostfundedgame.com and www.highestfundedgame.com take 2 hops through a Vercel domain redirect. |
| o7meaning.com | Redirect after Jan 1, 2027. Already 308s to dayonecitizen.com's glossary (`/glossary#term-o7`). |
| pledgemeaning.com | Redirect after Jan 1, 2027. Pledge vs purchase. The hub already covers the topic. |
| 42ndsquadron.com | 308 redirect has been live since Oct 1, 2026 and was verified Dec 1, 2026 (`/` to https://iheldtheline.com/42nd-squadron, `/odin-system` to https://iheldtheline.com/odin-system). Squadron 42 and Odin pages that overlap iheldtheline.com. |
| verifytheverse.com | Keep. Live Q&A app (repo sc-ask); ask.dayonecitizen.com 308s here. Do not redirect or phase out. |
| o7citizen.com | Redirect after Jan 1, 2027. Same glossary topic as o7meaning.com. No independent traffic. |
| screferralreward.com | Redirect after Jan 1, 2027. Built for the referral term, with no traffic. Must not compete with the hub page. |
| screferralbonus.com | Redirect after Jan 1, 2027. Same canonical referral page as screferralreward.com. No traffic. |

## Monday Dec 7, 2026 — /referral-code

- (a) Does dayonecitizen.com/referral-code (and /api/referral-verified) show a date no more than 1 day old? If not, check whether the referral-check workflow's last scheduled run in dayonecitizen-main failed, and report it to Doc.
- (b) Compare /referral-code clicks, impressions and average position for "star citizen referral code" against the Dec 1 audit baseline (141 impressions, position 21.9 for the page; 71 impressions, position 22 for the query), and check that Google shows the new title.
- (c) Check whether the buying-the-game anchors have been made consistent. Report only, no fix.

## Redirect plan after Jan 1, 2027

Summarized from [phase-out.csv](phase-out.csv). Click and impression evidence stays in that file.

| Domain | Keep / redirect | Target |
|---|---|---|
| starcitizenhelp.com | keep | help.dayonecitizen.com on Jan 5, 2027 (fallback Jan 6; same paths). starcitizenhelp.com keeps redirecting indefinitely. |
| dayonecitizen.com | keep | — |
| freeflyevent.com | keep | — |
| iheldtheline.com | keep | — |
| bestspacesim.com | keep | — |
| highestfundedgame.com | redirect | https://dayonecitizen.com/ (homepage). Live 2026-12-02 (308, all paths). |
| o7meaning.com | redirect | dayonecitizen.com's glossary (it already 308s there: https://dayonecitizen.com/glossary#term-o7) |
| pledgemeaning.com | redirect | https://dayonecitizen.com/day-one-citizen/pledge-vs-purchase |
| 42ndsquadron.com | redirect | 308 live since Oct 1, 2026, verified Dec 1, 2026: https://iheldtheline.com/42nd-squadron and https://iheldtheline.com/odin-system |
| o7citizen.com | redirect | The same glossary target as o7meaning.com, then the hub |
| screferralreward.com | redirect | The canonical referral page on dayonecitizen.com |
| screferralbonus.com | redirect | The same canonical referral page on dayonecitizen.com |

No retiring (Jan 1, 2027) domain may redirect to starcitizenhelp.com or help.dayonecitizen.com.

## SCH domain move

Scott decided on Dec 1, 2026 to move starcitizenhelp.com 1:1 to help.dayonecitizen.com on Tue Jan 5, 2027 (fallback Jan 6), because RSI's fan-site policy bars "Star Citizen" in domains. Paths stay the same, and the old domain keeps redirecting indefinitely. Runbook: [docs/seo/sch-domain-move-runbook.md](../seo/sch-domain-move-runbook.md).

The network now has dayonecitizen.com, help.dayonecitizen.com (after Jan 5), freeflyevent, iheldtheline, and bestspacesim.

## freeflyevent.com — live Dec 2, 2026

Doc confirmed these Dec 2 weekly competitor-watch items are done and live (freeflyevent-site commit `258b922` on main, deployed and checked live). Each item: **258b922, 2026-12-02**.

1. `/next-free-fly`: short answer block "Is Star Citizen free to play right now?" under the H1, built from the event calendar. It shows "Status checked against official RSI Comm-Links on December 2, 2026" (hand-set constant `FREE_FLY_STATUS_CHECKED`) and links to `/is-star-citizen-free`.
2. `/next-free-fly` FAQ: "When is the next Star Citizen Free Fly in 2026?" became "When is the next Star Citizen Free Fly?", and "Will CitizenCon 2026 have a Free Fly?" became "Did CitizenCon 2026 have a Free Fly?" (ledger claim `citizencon-2026-not-held`). No forecast, no 2027 date, no Luminalia.
3. `/event-history`: every row's source shows its comm-link number. Title unchanged ("Every Star Citizen Free Fly, 2022–2026"). Baseline for the next weekly watch: 1 click on 763 impressions, average position 12.0 (Competitor Watch Search Console, Nov 2–29, 2026). Compare clicks against this baseline next week.
4. 2026 dates re-checked against comm-links on Dec 2, with no data changes: Coramor (20975, no exact dates; 21008 is only the HoverQuad referral promo), Captains of Industry Apr 9–20 (21053), DefenseCon May 14–27 (21147), Foundation Festival Jul 29–Aug 10 (21211), IAE Nov 13–27 (21389).

No referral-bonus history block on freeflyevent.com. ReferralBonusCard only shows a live promo. Not doing; the hub (dayonecitizen.com) owns bonus history.

## Competitor date disagreements (explained)

DefenseCon 2956: comm-link 21147 says both "May 14 through May 27" and "May 15 through May 27"; schedule comm-link 21129 starts Day 1 on May 14, so freeflyevent.com keeps May 14–27. Free access was cancelled at launch and restored May 18, which likely explains starcitizenfreefly.com's "May 18–27". Explained difference, not a site error.

## starcitizenhelp.com — live Dec 2, 2026

Doc confirmed the deploy is live and was checked live on Dec 2, 2026.

Commit `e54666a`, 2026-12-02:

1. `/enlist` moved off "star citizen referral code". Title "Star Citizen Sign-Up Bonus: How the 50,000 UEC Works", H1 "How the Star Citizen sign-up bonus works". Links to dayonecitizen.com/referral-code. No 301 (that waits until after the Jan 5, 2027 move to help.dayonecitizen.com). Shows the shared "Code last verified" date (Dec 1, 2026 at deploy), "Verified daily. No purchase needed.", and the free-account / game-package note.
2. `/game-guides/star-citizen-redeem-codes` no longer targets referral terms: code box, referral table row, referral FAQs and their FAQPage entries removed; one paragraph links to the hub.
3. `/game-guides/ccu-chains` and `/game-guides/keybinds` have a plain-anchor "New to Star Citizen?" box linking to `/getting-started`, with no referral anchors.
4. `/getting-started` Free Fly link anchor is "Is a Free Fly running right now?" (still points to freeflyevent.com/next-free-fly).
5. UTM conflict resolved by skipping: no new UTM tags.

The sitewide referral bar label and llms.txt no longer use the head term.

Commit `6ef7180`, 2026-12-02:

6. `/game-guides/referral-codes-explained` retitled "Star Citizen Signup Codes: Does It Matter Whose You Use?" (title, H1, meta, FAQPage question names). Body and URL unchanged.

The exact phrase "star citizen referral code" no longer appears on the SCH pages, llms.txt or sitemap checked live Dec 2. dayonecitizen.com/referral-code is the only network page targeting it.

Next weekly competitor watch: compare clicks and average position for `/enlist`, `/game-guides/star-citizen-redeem-codes` and `/game-guides/referral-codes-explained` against Nov 2–29, 2026, and check that Google has picked up the new titles.

## verifytheverse.com

- RSI unofficial fan-site sentence: LIVE 2026-12-02 (sc-ask 6406534). The live footer shows the network-standard sentence. The old "Not affiliated with Cloud Imperium Games or Roberts Space Industries" wording is gone.
- Bing: add verifytheverse.com (Doc).

## Google Ads

**Done Dec 1, 2026**

- Headline "Verified This Month" changed to "Verified Daily".
- Description "Verified monthly" changed to "Verified daily".
- Keyword "star citizen referral code november 2026" paused.

**Waiting on Scott**

- Create the "RSI enlist click" conversion and share the label.
- Advertiser verification before Dec 20, 2026.

## Per-site to-dos

Each site repo has its own `docs/seo-desk.md` with that site's to-dos:

- `dayonecitizen-main`
- `StarCitizenHelp` (https://github.com/doc-flanigan/StarCitizenHelp)
- `freeflyevent-site`
- `iheldtheline-site`
- `bestspacesim-site`
