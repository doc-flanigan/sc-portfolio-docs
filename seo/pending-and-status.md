# Technical SEO Checklist — Status Per Site

> **SUPERSEDED 2026-12-01 (Grok audit, docs item 4). Do not use this file for current status.**
> It was last updated 2026-05-17 and is out of date. Current sources:
> - `STATUS.md` in sc-portfolio: network state and open items.
> - `npm run deep-diag` and `npm run site-health` in sc-portfolio (weekly GitHub Action, Discord digest): sitemaps, JSON-LD, OG tags, titles, links, redirects on every site.
> - `seo-desk/README.md` and `seo-desk/phase-out.csv` in this repo: Grok's per-site keep/redirect calls with Search Console numbers.
> - `seo/audit-2026-12-01.md` in this repo: the Dec 1, 2026 audit and what each site PR fixed.
>
> The checklist below is kept for history only.

Updated: 2026-05-17. Check off items as completed. Open a session in sc-portfolio root to update this file.

## Legend
✅ Confirmed live | ⬜ Not done | ❓ Unknown / needs verification

## Indexing

| Site | sitemap.xml live | GSC verified | Bing WMT verified |
|---|---|---|---|
| dayonecitizen.com | ⬜ Verify | ⬜ Verify | ⬜ Verify |
| starcitizenhelp.com | ⬜ Verify | ⬜ Verify | ⬜ Verify |
| freeflyevent.com | ⬜ Verify | ⬜ Verify | ✅ Has Bing authority |
| screferralreward.com | ⬜ Verify | ⬜ Verify | ⬜ Verify |
| screferralbonus.com | ✅ (Agent 7 complete) | ⬜ Verify | ⬜ Verify |
| bestspacesim.com | ⬜ Verify | ⬜ Verify | ⬜ Verify |
| pledgemeaning.com | ⬜ Verify | ⬜ Verify | ⬜ Verify |
| fundedgame.com | ⬜ Verify | ⬜ Verify | ⬜ Verify |
| o7meaning.com | ✅ (Agent 6 complete) | ⬜ Verify | ⬜ Verify |
| iheldtheline.com | ⬜ Verify | ⬜ Verify | ⬜ Verify |

## Structured Data (JSON-LD)

| Site | WebSite | BreadcrumbList | Article (guides) | FAQPage | Event |
|---|---|---|---|---|---|
| dayonecitizen.com | ⬜ | ⬜ | ⬜ | ⬜ | n/a |
| starcitizenhelp.com | ⬜ | ⬜ | ✅ (in guides.ts jsonLd) | ⬜ | n/a |
| freeflyevent.com | ⬜ | ⬜ | n/a | ⬜ | ✅ (getEventStatus) |
| screferralreward.com | ✅ OrgJsonLd | ✅ BreadcrumbsJsonLd | n/a | ✅ FaqJsonLd | ⬜ |
| screferralbonus.com | ✅ (Agent 7) | n/a | n/a | ✅ (Agent 3) | n/a |
| bestspacesim.com | ⬜ | ⬜ | ⬜ | ⬜ | n/a |
| pledgemeaning.com | ⬜ | ⬜ | ⬜ | ✅ Add | n/a |
| fundedgame.com | ⬜ | ⬜ | ⬜ | ⬜ | n/a |
| o7meaning.com | ⬜ | ✅ (in pages) | n/a | ✅ (Agent 3) | n/a |
| iheldtheline.com | ⬜ | ⬜ | n/a | ⬜ | n/a |

## Redirects

| Redirect | Status |
|---|---|
| o7citizen.com → dayonecitizen.com | ✅ Live (1:1 path 308) |
| o7citizens.com → dayonecitizen.com | ✅ Live |
| o7citizen.gg → dayonecitizen.com | ❓ Verify |
| screferralrewards.com → screferralreward.com | ✅ Live (owner confirmed) |
| highestfundedgame.com → fundedgame.com | ❓ Verify |
| mostfundedgame.com → fundedgame.com | ❓ Verify |
| www.starcitizenhelp.com → starcitizenhelp.com | ✅ Live |

## Cross-Links (per internal-linking.md)

| Site | Cross-links added |
|---|---|
| dayonecitizen.com | ⬜ Plan 2 |
| freeflyevent.com | ⬜ Plan 2 |
| screferralreward.com | ⬜ Plan 2 |
| screferralbonus.com | ⬜ Plan 2 |
| bestspacesim.com | ⬜ Plan 2 |
| pledgemeaning.com | ⬜ Plan 2 |
| fundedgame.com | ⬜ Plan 2 |
| o7meaning.com | ⬜ Plan 2 |
| iheldtheline.com | ⬜ Plan 2 |
| starcitizenhelp.com | ⬜ Plan 2 |
