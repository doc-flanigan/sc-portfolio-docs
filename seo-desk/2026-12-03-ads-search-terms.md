# Ads search terms and spacecombat.gg — 2026-12-03

Read-only. Nothing in the Google Ads account, and no live page, was changed for this note.

Account Day One Citizen (269-947-5048), campaign IAE2956-demo (24450348145). Ad group Free Fly stays paused (since Nov 17, 2026). Ad group Referral code (201882496013) is the only one running. Budget $5/day, max CPC $1.50. Campaign end and advertiser-verification deadline: Dec 20, 2026. Conversion "RSI enlist click" (clicks to robertsspaceindustries.com/enlist) went live Dec 1 and is too early to judge. All time Nov 7–Dec 3, as supplied: 119 clicks, 1,073 impressions, $108.13, $0.91 average CPC.

## 1. Dec 1 Ads changes

Change history for 2026-12-01 returned two events, both at 10:10:28 CT, client `GOOGLE_ADS_API`, user scott.gayden@gmail.com. There is no change event at 10:44 AM.

**Keyword paused.** Resource `adGroupCriteria/201882496013~2509431267778`, status ENABLED to PAUSED. That criterion is the phrase-match keyword `star citizen referral code november 2026`. It was paused because the month in the keyword had ended. A phrase match on "november 2026" was stale on Dec 1. The other paused phrase keyword, `star citizen referral bonus`, was already paused in the Dec 1 landing audit and was not this event.

**Responsive search ad.** Ad `830845569345`. Changed fields: `responsiveSearchAd.headlines` and `responsiveSearchAd.descriptions`. The API returned the new assets and an empty old ad, so a full old-versus-new list is not in the change event. The pre-change audit and the desk note record the copy fix that the new ad contains: headline "Verified This Month" to "Verified Daily", and description "Verified monthly" to "Verified daily". That lines the ad up with "checked daily" and drops a month label that was already wrong on Dec 1.

New headlines now on the ad: Referral Code: 50,000 UEC; Star Citizen Referral Code; STAR-GCQJ-N6NC; Verified Daily; No Purchase Needed; Enter It at Signup; Dated Verification Log; Unofficial Fan Guide; Star Citizen Referral Bonus; RSI Referral Code 2026; 50,000 UEC Signup Bonus; Referral Code for New Players; How to Enter the Code; Works on Any New Account; Checked on the Live RSI Page.

New descriptions:

- Referral code STAR-GCQJ-N6NC gives new accounts 50,000 UEC at signup. Verified daily.
- Real signup screenshots: where the field is and what to do if you missed it.
- What the code does and does not do: no discount, no coupon, just 50,000 UEC at signup.
- One code, no coupons. Unofficial fan site, checked on the live signup page and dated.

**"Outbound clicks (Website)".** Not this API session. The 10:44 AM goal edit is not in `change_event`. As of this read, the only biddable account-default goal is `OUTBOUND_CLICK` / `WEBSITE`, and the only conversion action is "RSI enlist click" (category OUTBOUND_CLICK, primary). That category is what the Ads UI labels "Outbound clicks (Website)". It has to be biddable for the enlist-click conversion to count as an account-default goal. Who flipped it at 10:44 is not in the change log pulled here.

## 2. Organic coverage

Head term owner: [dayonecitizen.com/referral-code](https://dayonecitizen.com/referral-code). Checked live Dec 4, 2026. Redeem intent belongs on [dayonecitizen.com/beyond-the-basics/redeem-codes](https://dayonecitizen.com/beyond-the-basics/redeem-codes) ("Star Citizen Redeem & Gift Codes (2026): Where to Enter Them"). German "Empfehlungscode" belongs on [dayonecitizen.com/de/referral-code](https://dayonecitizen.com/de/referral-code).

| Search term | Clicks / impr. | Page | Coverage |
|---|---|---|---|
| star citizen referral code | 9 / 107 | /referral-code | Answered. Title, H1, and the code. |
| star citizen referral rewards | 4 / 32 | /referral-code | Answered. FAQ "What are the Star Citizen referral rewards?" (50,000 UEC for the new account; a Recruitment Point for the referrer after a game package and $40). |
| star citizen redeem codes | 3 / 8 | /beyond-the-basics/redeem-codes | Answered there. /referral-code also says promo codes are not this code. |
| star citizen referral | 2 / 23 | /referral-code | Answered. |
| star citizen referrals | 2 / 16 | /referral-code | Answered. Same page; no separate plural section. |
| how to get a referral code for star citizen | 2 / 1 | /referral-code | Answered. FAQ "How do I find my own Star Citizen referral code?" (RSI account, Referral Program page, or the account icon). The page still leads with using this code, which matches the ad. |
| referral code star citizen | 1 / 19 | /referral-code | Answered. |
| star citizen codes | 1 / 22 | both pages | Partly answered. The words cover redeem codes and a referral code. The difference FAQ sends redeem intent to the redeem-codes page. |
| rsi referral rewards | 1 / 3 | /referral-code | Answered. Same rewards FAQ. |
| star citizen empfehlungscode | 1 / 2 | /de/referral-code | Answered. Title is "Star Citizen Empfehlungscode — 50.000 UEC". |
| star citizen enter referral code | 1 / 2 | /referral-code | Answered. "Where do I enter a Star Citizen referral code?" plus the six signup steps. |
| referral code for star citizen | 0 / 11 | /referral-code | Answered. |
| star citizen referral bonus | 0 / 9 | /referral-code | Answered. Rewards FAQ and bonus history. |
| star citizen code | 0 / 9 | both pages | Partly answered. Same split as "star citizen codes". |
| referral bonus star citizen | 0 / 8 | /referral-code | Answered. |
| star citizen referral program | 0 / 5 | /referral-code | Partly answered. "Is this legit?" and "What RSI says" quote the official FAQ. There is no short "what the program is" answer, and no pointer to the official ladder. |
| star citizen referral bonus 2026 | 0 / 5 | /referral-code | Answered. "Referral bonus history" names Coramor 2956, DefenseCon 2956, and Foundation Festival 2026, and says no IAE 2956 referral post was found. |
| star citizen invite code | 0 / 3 | /referral-code | Missing. The page never says "invite code". |
| star citizen iae referral bonus | 0 / 2 | /referral-code | Answered for IAE 2956. The history section says no referral-bonus post was found for that show. |

### Gaps

- `/referral-code` FAQ: "Is an invite code the same as a referral code?" One line: yes, it is the referral code, entered at signup or within 24 hours.
- `/referral-code` FAQ: "What is the RSI referral program?" A short answer that the new account gets 50,000 UEC, the referrer gets a Recruitment Point after a game package and $40, and the reward ladder lives on RSI's Referral Program page. Link that page. Do not copy the ladder.
- `/beyond-the-basics/redeem-codes` opening line: "Star Citizen codes" means gift and event codes on this page, and the referral code is a different thing with a link to `/referral-code`.

## 3. spacecombat.gg

Fetched `https://spacecombat.gg/referral/` on Dec 4, 2026. Title: "Star Citizen Referral Code (2026) — Claim 50,000 Bonus UEC". It publishes its own personal code (not ours; not repeated here), says it checks that code daily, and prefills RSI's enlist page. Claims: 50,000 permanent UEC, "10× the old 5,000 UEC", the bonus unlocks on a $40+ game package, a 24-hour add-later window, the bonus survives wipes, $0 signup with no card, and entry packages "start at $45". It still has an FAQ that mentions IAE 2956.

What it does that we do not:

- A 24-hour eligibility checker (no account yet, under 24 hours, over 24 hours with $0 spent, already spent $40+).
- A Recruitment Point ladder slider (1–1,042) with a note that some rewards are not on the RSI store.
- A hard warning that a standalone ship is not game access.
- Referral content tied to a Free Fly schedule page, a PC spec checker, and ship guides.
- In the campaign auction insights supplied with this task: 18.0% impression share, above us 84% of the time both show, absolute top 47%, versus our 21.1% share and 13.4% absolute top.

Where we are clearer: our page quotes RSI's two wordings side by side and says the 50,000 UEC is tied to the account at signup, and a package is what you need to play. Their page says the UEC unlocks on a $40+ package. Our history section names the 2026 events and says no IAE 2956 referral post was found. Their FAQ still talks about IAE 2956 as if it is current.

Organic and AI: a public web search for "star citizen referral code" on Dec 4 did not return spacecombat.gg or dayonecitizen.com in the results that came back. RSI's Referral Program FAQ did. Searching the site name does surface `spacecombat.gg/referral/`. ChatGPT, Perplexity, Copilot, and Google AI Overviews were not queried, so this note does not claim they cite or ignore that site. Paid overlap is the evidence we have: they are in the same auction.

## 4. Ad copy ideas (suggestion only)

Not applied. Headlines are 30 characters or fewer. Descriptions are 90 or fewer.

Headlines:

| Text | Characters |
|---|---|
| 50,000 UEC at Signup | 20 |
| Not a Discount Code | 19 |
| Add the Code in 24 Hours | 24 |
| Invite Code Is the Same | 23 |
| Checked on RSI's Page | 21 |

Descriptions:

| Text | Characters |
|---|---|
| STAR-GCQJ-N6NC gives a new account 50,000 UEC. No purchase to attach it. Pack is to play. | 89 |
| Redeem codes are gifts, not this. Any real referral code pays the same 50,000 UEC. | 82 |

The first description matches the hero. The second covers "redeem codes", "codes", and "invite code" without a new keyword.
