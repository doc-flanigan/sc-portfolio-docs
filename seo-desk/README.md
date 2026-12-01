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
- Hub = dayonecitizen.com. Keep: starcitizenhelp.com, freeflyevent.com, iheldtheline.com, bestspacesim.com. Redirect after Jan 1, 2027: highestfundedgame, o7meaning, o7citizen, pledgemeaning, 42ndsquadron, verifytheverse, screferralreward, screferralbonus (targets in the table below and in [phase-out.csv](phase-out.csv)).
- Expired events: Free Fly ended Nov 27, 2026. Remove dated "upcoming" claims that have passed.
- Unofficial fan site. Don't add claims that aren't already true.

## Sites

| Site | Role |
|---|---|
| dayonecitizen.com | Hub. Holds the one canonical referral page at `/referral-code`, plus redeem codes, next wipe, and tools. |
| starcitizenhelp.com | Keep. The network's traffic engine: in-game help guides (CCU chains and keybinds lead). |
| freeflyevent.com | Keep. Free-fly funnel. Almost all clicks are on the homepage for "star citizen free fly" and variants. |
| iheldtheline.com | Keep. Squadron 42 funnel. Hold for the next SQ42 news cycle; `/odin-system` needs a click fix. |
| bestspacesim.com | Keep. Comparison funnel (Star Citizen vs Elite Dangerous and related pages). Small, still working. |
| highestfundedgame.com | Redirect after Jan 1, 2027. Funding-tracker topic with too little traffic for its own domain. |
| o7meaning.com | Redirect after Jan 1, 2027. "What does o7 mean" glossary. Fold into a hub glossary. |
| pledgemeaning.com | Redirect after Jan 1, 2027. Pledge vs purchase. The hub already covers the topic. |
| 42ndsquadron.com | Redirect after Jan 1, 2027. Squadron 42 and Odin pages that overlap iheldtheline.com. |
| verifytheverse.com | Redirect after Jan 1, 2027. No independent traffic. |
| o7citizen.com | Redirect after Jan 1, 2027. Same glossary topic as o7meaning.com. No independent traffic. |
| screferralreward.com | Redirect after Jan 1, 2027. Built for the referral term, with no traffic. Must not compete with the hub page. |
| screferralbonus.com | Redirect after Jan 1, 2027. Same canonical referral page as screferralreward.com. No traffic. |

## Redirect plan after Jan 1, 2027

Summarized from [phase-out.csv](phase-out.csv). Click and impression evidence stays in that file.

| Domain | Keep / redirect | Target |
|---|---|---|
| starcitizenhelp.com | keep | — |
| dayonecitizen.com | keep | — |
| freeflyevent.com | keep | — |
| iheldtheline.com | keep | — |
| bestspacesim.com | keep | — |
| highestfundedgame.com | redirect | A new or existing funding-tracker page on dayonecitizen.com or starcitizenhelp.com |
| o7meaning.com | redirect | A glossary or "what does o7 mean" page on dayonecitizen.com or starcitizenhelp.com (prefer existing glossary URLs) |
| pledgemeaning.com | redirect | https://dayonecitizen.com/day-one-citizen/pledge-vs-purchase |
| 42ndsquadron.com | redirect | https://iheldtheline.com/42nd-squadron and https://iheldtheline.com/odin-system |
| verifytheverse.com | redirect | https://dayonecitizen.com/ |
| o7citizen.com | redirect | The same glossary target as o7meaning.com, then the hub |
| screferralreward.com | redirect | The canonical referral page on dayonecitizen.com |
| screferralbonus.com | redirect | The same canonical referral page on dayonecitizen.com |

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
