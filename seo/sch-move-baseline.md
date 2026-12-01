# SCH domain move — recovery baseline

Primary recovery metric for the move of starcitizenhelp.com to help.dayonecitizen.com
(decided by the SEO desk review, 2026-12-01; see `sch-domain-move-runbook.md`).

## Primary metric

**Average Google position for the fixed list of 20 SCH non-brand queries below.**
- The list is FIXED as of 2026-12-01. Do not add or swap queries later, or the before/after comparison breaks.
- Report two numbers each time: the simple mean of the 20 per-query positions (primary) and the impression-weighted mean (reference).
- **Always sum the old and new Search Console properties** (`sc-domain:starcitizenhelp.com` + `https://help.dayonecitizen.com/`). For each query, combine as an impression-weighted position across both properties, then average the 20.
- Brand queries excluded: anything matching `starcitizenhelp`, `star citizen help` or `starcitizen help` (2 rows in this window).

## Fixed query list (pulled 2026-12-01)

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

**Caveat for reviewers:** 16 of the 20 queries are CCU-calculator terms that land on `/game-guides/ccu-chains`, and the other 4 on `/game-guides/keybinds`. The metric mostly tracks those two pages. That's where SCH's clicks are, but a move-day problem on other guides won't show here. Watch total clicks too.

## Move-day baseline (fill on move day, step 1)

Re-pull the same 20 queries for the **28 days before move day** (about Dec 8, 2026 – Jan 4, 2027) and record them here as the "before" numbers. Today's numbers above are the reference only.

| Window | Simple mean | Impression-weighted | Clicks (20 queries) | Notes |
|---|---:|---:|---:|---|
| Reference: ~Nov 2–29, 2026 | 4.59 | 4.98 | 580 | pulled 2026-12-01 |
| Before move: 28 days to move day | | | | |
| Week 2 | | | | |
| Week 6 | | | | |
| Week 10 | | | | |
| Month 6 | | | | |

## Secondary check (not the decision metric)

SCH clicks ÷ (dayonecitizen.com + freeflyevent.com clicks), compared with the same ratio for the 4 weeks before the move. Secondary only, because both controls move on their own in January: dayone gets eight retiring domains redirecting in, referral-page work and Google Ads; freeflyevent spikes around Free Fly events. Report the hub from the URL-prefix property `https://dayonecitizen.com/`, not `sc-domain:dayonecitizen.com`, which also counts help.dayonecitizen.com.
