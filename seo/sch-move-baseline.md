# SCH domain move — recovery baseline

Primary recovery metric for the move of starcitizenhelp.com to help.dayonecitizen.com
(decided by the SEO desk review, 2026-12-01; see `sch-domain-move-runbook.md`).

## Primary metric

**Average Google position for two fixed query groups, tracked separately** (SEO desk follow-up, 2026-12-01):
- **Group A:** the 20 SCH non-brand queries below (CCU calculator + keybinds).
- **Group B:** 10 non-brand queries for SCH's other high-impression guides (quantum travel, in-game shops, adding friends, system requirements, error codes / 4226, medical, call your ship).
- **Plus total SCH clicks**, old + new Search Console properties combined.

The recovery target applies to **each group separately**: a recovered Group A does not excuse a lagging Group B.
- Both lists are FIXED as of 2026-12-01. Do not add or swap queries later, or the before/after comparison breaks.
- Report two numbers each time: the simple mean of the per-query positions in each group (primary) and the impression-weighted mean (reference).
- **Always sum the old and new Search Console properties** (`sc-domain:starcitizenhelp.com` + `https://help.dayonecitizen.com/`). For each query, combine as an impression-weighted position across both properties, then average each group.
- Brand queries excluded: anything matching `starcitizenhelp`, `star citizen help` or `starcitizen help` (2 rows in this window).

## Group A — fixed query list (pulled 2026-12-01)

Source: Search Console web UI, `sc-domain:starcitizenhelp.com`, Search results, "28 days" (the latest 28 days of data on 2026-12-01, about Nov 2–29, 2026), web search, sorted by clicks. The API token had expired, so this was read from the UI.

| # | Query | Clicks | Impressions | Position |
|---:|---|---:|---:|---:|
| 1 | star citizen ccu chain | 122 | 771 | 4.4 |
| 2 | star citizen ccu chain calculator | 62 | 389 | 3.4 |
| 3 | ccu chain | 59 | 959 | 4.3 |
| 4 | ccu chain calculator | 56 | 270 | 2.8 |
| 5 | ccu chain star citizen | 52 | 456 | 4.2 |
| 6 | ccu calculator | 39 | 165 | 2.5 |
| 7 | star citizen ccu calculator | 26 | 175 | 3.3 |
| 8 | ccu star citizen | 21 | 640 | 7.1 |
| 9 | star citizen keybinds | 21 | 237 | 4.9 |
| 10 | star citizen ccu | 18 | 516 | 7.7 |
| 11 | ccu calculator star citizen | 18 | 63 | 3.2 |
| 12 | ccu chain calculator star citizen | 15 | 70 | 3.4 |
| 13 | star citizen upgrade calculator | 13 | 126 | 5.4 |
| 14 | ccu star citizen calculator | 11 | 50 | 2.6 |
| 15 | star citizen calculator | 10 | 491 | 5.1 |
| 16 | star citizen ccu planner | 10 | 175 | 6.4 |
| 17 | star citizen ccu game | 8 | 170 | 9.2 |
| 18 | star citizen keybindings | 7 | 67 | 4.6 |
| 19 | star citizen keyboard map | 6 | 75 | 4.1 |
| 20 | star citizen default keybinds | 6 | 20 | 3.1 |

**Reference values for this window:** simple mean position **4.59**; impression-weighted **4.98**; the 20 queries = 580 clicks / 5,885 impressions. Whole property, same window: 2.07K clicks / 123K impressions / average position 6.3.

**Why Group B exists:** 16 of Group A's 20 queries are CCU-calculator terms that land on `/game-guides/ccu-chains`, and the other 4 on `/game-guides/keybinds`. Group A alone mostly tracks those two pages, so a move-day problem on other guides wouldn't show. Group B covers them.

## Group B — fixed query list (pulled 2026-12-01)

Source: the same Search Console view and window as Group A (`sc-domain:starcitizenhelp.com`, "28 days", about Nov 2–29, 2026; data last updated the same day), **filtered by page** (URL contains `/game-guides/<slug>`). Positions are that page's position for the query. On every checkpoint, pull each query with the same page filter on the old and the new host.

Selection rule: each guide's top non-brand query by impressions among queries naming the guide's topic, plus a second query for the three guides with the most page impressions (quantum travel, error codes, system requirements). Skipped one off-topic long-tail question on the system-requirements page ("what intel hardware handles star citizen alpha with minimal stutters?", 139 impressions).

| # | Query | Guide (`/game-guides/…`) | Clicks | Impressions | Position |
|---:|---|---|---:|---:|---:|
| 1 | star citizen how to quantum travel | how-to-quantum-travel | 0 | 322 | 7.7 |
| 2 | star citizen quantum travel | how-to-quantum-travel | 0 | 287 | 6.8 |
| 3 | star citizen code 4226 | error-codes | 1 | 141 | 9.1 |
| 4 | star citizen transaction error authority error | error-codes | 0 | 81 | 4.7 |
| 5 | star citizen system requirements | system-requirements | 1 | 117 | 11.5 |
| 6 | star citizen pc requirements 2026 | system-requirements | 0 | 114 | 6.9 |
| 7 | star citizen shop | in-game-shops-directory | 0 | 103 | 8.6 |
| 8 | star citizen how to add friends | adding-friends-contacts | 2 | 77 | 4.2 |
| 9 | star citizen medical bed tiers | medical-gameplay | 1 | 49 | 8.8 |
| 10 | asop terminal | how-to-call-your-ship | 0 | 182 | 7.2 |

**Reference values for this window:** simple mean position **7.55**; impression-weighted **7.59**; the 10 queries = 5 clicks / 1,473 impressions. Page totals in the same window: quantum travel 12 clicks / 12.8K impressions, error codes 88 / 9.72K, system requirements 53 / 9.58K, shops 99 / 9.31K, adding friends 31 / 5.35K, medical 9 / 4.48K, call your ship 5 / 2.43K. Other 4226 variants on the error-codes page ("code 4226 star citizen" 119 impressions, position 9.8; "star citizen error 4226" 62, 8.9) are not in the list.

## 28-day GSC baseline, Nov 10 – Dec 9, 2026 (recorded 2026-12-13)

Figures supplied by Doc on 2026-12-13 (from Search Console, `sc-domain:starcitizenhelp.com`, web search, 28 days Nov 10 – Dec 9). Not re-pulled here: the API token is the P0.10 risk, and this session had no Search Console access.

| Metric | Value |
|---|---:|
| Clicks | 2,094 |
| Impressions | 138,907 |
| Average position | 6.64 |

Top pages by clicks: `/game-guides/ccu-chains` 846, `/game-guides/keybinds` 386, `/tools` 337.

This is the last full window before the 22 Dec content freeze. It doesn't replace the move-day re-pull below, and it isn't a Group A / Group B reading.

## Move-day baseline (fill on move day, step 1)

Re-pull both groups for the **28 days before move day** (Dec 9, 2026 – Jan 5, 2027 for a 6 January move) and record them here as the "before" numbers. **Recovery is judged against this row, not the November ones:** the November windows include IAE, and weekly Google clicks had fallen from 500–700 to about 230 by 20 December (read 2026-12-23). Search Console finalises days about 3 days late, so re-pull this row once around 9 January. Positions are simple means (impression-weighted in brackets).

| Window | Group A position | Group B position | Total SCH clicks (old + new) | Notes |
|---|---:|---:|---:|---|
| Reference: ~Nov 2–29, 2026 | 4.59 (4.98) | 7.55 (7.59) | 2,070 | pulled 2026-12-01 |
| Reference: Nov 10 – Dec 9, 2026 | | | 2,094 | Doc's figures 2026-12-13; whole-property avg position 6.64 |
| Before move: 28 days to move day | | | | |
| Week 2 (20 Jan) | | | | |
| Week 6 (17 Feb) | | | | |
| Week 10 (17 Mar) | | | | |
| Month 6 (6 Jul) | | | | |

## Secondary check (not the decision metric)

SCH clicks ÷ (dayonecitizen.com + freeflyevent.com clicks), compared with the same ratio for the 4 weeks before the move. Secondary only, because both controls move on their own in January: dayone gets eight retiring domains redirecting in, referral-page work and Google Ads; freeflyevent spikes around Free Fly events. Report the hub from the URL-prefix property `https://dayonecitizen.com/`, not `sc-domain:dayonecitizen.com`, which also counts help.dayonecitizen.com.

## Related decisions (SEO desk, 2026-12-01)

- **P0.12 resolved:** highestfundedgame.com's Jan 1, 2027 redirect target is **https://dayonecitizen.com/** (homepage). It had only 5 clicks in 3 months, so no new funding page. No phase-out domain redirects to starcitizenhelp.com or help.dayonecitizen.com, so nothing in this baseline chains through the move.
- **Tracking risk, resolved 2026-12-01:** the Search Console API token used to expire weekly. The service account is granted and the OAuth app is in production (runbook P0.10).
