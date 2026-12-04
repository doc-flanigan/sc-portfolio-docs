# Referral-code landing page audit — 2026-12-01 (read-only)

Scope: Google Ads customer 2699475048, campaign "IAE2956-demo" (24450348145), ad group "Referral code" (201882496013).
Nothing was changed in Google Ads, GitHub, or any site. Repo was shallow-cloned read-only to /workspace/seo-desk/repos/dayonecitizen-main (commit 8f77a93, 2026-11-30).

**Follow-up, Dec 2, 2026.** dayonecitizen-main PR #252 was squash-merged as c8597acd49ff09d46cecc30ef0e4347ce56986b3 at 2026-12-02 17:59 UTC. Vercel production deployment dpl_Ds1vN1Zx6BCUGszcRqxqGYHLzn3X serves it. Claude Code checked the live page Dec 2, and all 10 checks passed. Confirmed: `/referral-code/not-working` returns 308 to `/referral-code#not-working`; title "Star Citizen Referral Code STAR-GCQJ-N6NC: +50K UEC (Dec 2026)"; one H1 "Star Citizen Referral Code: 50,000 UEC Bonus"; 7 JSON-LD blocks, all parse, one FAQPage with 17 Questions; a "What RSI says" box quoting RSI ("Anyone registering with your personal code will automatically get 50,000 UEC…"); "Checked daily since December 1, 2026"; bonus-history links to comm-links 21008, 21084, and 21225; no console errors; all 22 internal links resolve; `/discord` is a 307 to the Discord invite. Not confirmed by that check: a 58-word answer block, the verification-log spot-check note, paint-gift disclosure removal, the fan-site sentence, and a single buying-the-game anchor. Per-item status is at the end.

**Later, Dec 3, 2026.** As of dayonecitizen-main commit 3c69059 (pushed Dec 3; build and Vercel passed; live page checked Dec 3), the FAQPage has 19 questions. The two added after the Dec 2 check are "Is an invite code the same as a referral code?" and "What is the RSI referral program?". They were not part of the Dec 2 check.

## 1. Where the ads send people

| Asset | Status | Final URL (UTMs trimmed) |
|---|---|---|
| RSA 830845569345 (only ad, approved) | Enabled | https://dayonecitizen.com/referral-code (utm_content=referral) |
| Sitelink "How to Use the Code" | Enabled | https://dayonecitizen.com/referral-code (utm_content=sitelink-how-to-use) |
| Sitelink "Code Not Working?" | Enabled | https://dayonecitizen.com/referral-code/not-working |
| Sitelink "Which Package to Buy" | Enabled | https://dayonecitizen.com/day-one-citizen/starter-package |
| Sitelink "Your First Day Guide" | Enabled | https://dayonecitizen.com/day-one-citizen/first-day |
| Sitelink "Is It Worth Buying?" | Enabled | https://dayonecitizen.com/day-one-citizen/worth-buying |
| Sitelink "Is It Really Free?" | Enabled | https://freeflyevent.com/is-star-citizen-free (other domain) |
| Sitelink "IAE Dates & Schedule" | Paused | https://freeflyevent.com/iae-2956 |

No keyword-level final URLs and no ad-group-level sitelinks. All six enabled sitelinks are approved/eligible and return HTTP 200.
Landing-page view, last 30 days: /referral-code (main ad) got 40 clicks, $37.48, 0 conversions. The how-to sitelink got 1 click. The not-working sitelink got 0 clicks.

`/referral-code/not-working` (the Dec 1 final URL of the "Code Not Working?" sitelink) returns 308 to `/referral-code#not-working` and is folded into the main page. Confirmed live Dec 2, 2026 via dayonecitizen-main PR #252, c8597ac. Removal from sitemap.xml and llms.txt, and whether only `/referral-code` and `/de/referral-code` have a referral-term title or H1, are not confirmed.

Ad group, last 30 days: 41 clicks, 502 impressions, $38.40, 0 conversions. Desktop: 22 clicks. Mobile: 19 clicks. Tablet: 0 clicks.

Keyword quality (Google's rolling view, read today):
- star citizen referral code (phrase): QS 8. Landing page AVERAGE, ad relevance ABOVE, expected CTR ABOVE. 23 clicks.
- rsi referral code: QS 7. Landing page BELOW_AVERAGE. 3 clicks.
- star citizen referral code 2026: QS 7. Landing page AVERAGE.
- star citizen referral bonus (paused): QS 4. Landing page BELOW_AVERAGE.
- star citizen recruit code: 14 clicks, but no QS reported yet.
- 50000 uec, "november 2026", and "iae" exact keywords: no impressions.

Account conversion tracking: **NOT_CONVERSION_TRACKED**. There are zero conversion actions. Auto-tagging is ON. The conversion tracking ID is 18562621974, so the tag is AW-18562621974.

### Search terms, last 30 days (ad group)
Top by impressions: "star citizen referral code" (90 impr, 9 clicks), "star citizen referral rewards" (27/3), "star citizen referral" (21/2), "referral code star citizen" (19/1), "star citizen codes" (19/1), "star citizen referrals" (16/2), "referral code for star citizen" (11/0), "star citizen referral bonus" (9+7/0), "star citizen redeem codes" (8/3).
The long tail includes coupon/promo codes 2026, generator/randomizer, "referral program", "how to get / where to find my referral code", "enter / add referral code", "old referral ladder / points", and German ("empfehlungscode", "eingeben") and Russian queries.
The page already answers the core intent: the code, how to enter it, the 24-hour add-later window, and the coupon question. Several intents are thin or missing: "referral rewards / program / ladder / points", "generator / randomizer", and "redeem codes / codes".

## 2. Live page check (https://dayonecitizen.com/referral-code, fetched 2026-12-01)

- Next.js 15 on Vercel. The page is prerendered with ISR (`revalidate = 3600`) and served from cache (x-vercel-cache HIT). HTML is 141 KB raw, about 21 KB brotli.
- Above the fold on mobile (Lighthouse 412×823 screenshot): H1, the one-line answer, a big code chip with Copy, a gold "Sign up with the code applied" button, the "Verified working November 17, 2026 … Re-checked monthly" line, and the referral disclosure. A sticky bottom bar on mobile repeats the code, Copy, and the signup button. **The code, Copy, and CTA are all visible immediately. There is no interstitial or popup.**
- The RSI link is `https://robertsspaceindustries.com/enlist?referral=STAR-GCQJ-N6NC`, built in src/lib/referral-rotator.ts / SITE.referralUrl. It appears 5 times.
- Trust signals: an unofficial-fan disclaimer, an affiliate disclosure, an author (Doc_Flanigan) with an /about page, a dated verification log, official RSI source links, and a fact-check ledger. These are strong.
- Schema: BreadcrumbList, HowTo, FAQPage (8 Qs), Article (datePublished 2026-07-07, dateModified 2026-11-07), WebPage citations, Organization, and WebSite. hreflang en/de is set. The canonical is self.
- Analytics: Vercel Web Analytics + Speed Insights, an `Outbound` custom event (OutboundLinkTracker), and a first-party `/api/log` click log (to a Sheet + Discord). **No gtag, GA4, or Google Ads tag.**

### Problems found on the live page
1. **Stale month in the title and meta.** On Dec 1 the title still reads "Star Citizen Referral Code (November 2026)". The description says "verified working in November 2026". Both come from VERIFIED_MONTH.
2. **Stale and contradictory verification wording.** The page shows "Verified working November 17, 2026" (14 days ago) and "Re-checked monthly" in the hero, the log footer, and the FAQ schema. Another section says "this page checks daily". The ad says "Verified This Month" and "Verified monthly", while the callout says "Code Checked Daily".
3. **Visible unfinished placeholder.** Step 3 renders "Screenshot: The RSI email-verification step after signup / 03-confirm-email.jpg" (a ShotPlaceholder) instead of an image.
4. **Expired event copy.** Step 4 says "IAE 2956 runs November 13 to 27, 2026" and that the next Free Fly "is expected around IAE in late November… not announced yet". Both are past now. A "The welcome gift has ended (Nov 28)" block is still up. The cart screenshot shows an older starter pack at $45.
5. **Purchase message is muddy compared with the ad.** The ad headline says "No Purchase Needed". The page FAQ says RSI's pages "describe it two ways", and the "Sources" list says no purchase is needed. The answer is right but hedged, and it's buried.
6. Images are served at w=3840 on mobile because the `<Image>` tags have no `sizes`. Lighthouse estimates 82–122 KiB of savings. This is minor.
7. The Twitter card title and description are the site-wide defaults, not page-specific. This is minor.

## 3. Speed numbers

- **PageSpeed Insights API: not available.** Both mobile and desktop returned HTTP 429. The keyless shared quota is 0 per day ("Quota exceeded … Queries per day"). No CrUX field data was obtained.
- **Local Lighthouse 12, mobile emulation, 3 runs from the box (lab data, not field data):**
  - Performance 95 / 98 / 98. Accessibility 100. Best Practices 100. SEO 100.
  - FCP 1.1–1.2 s. LCP 2.3–2.4 s. The LCP element is the small disclaimer paragraph in the hero.
  - TBT 90–210 ms. CLS 0. Speed Index 1.4–1.8 s. Total weight 398 KiB.
  - Flags: oversized images, about 20 KiB of unused JS, about 11 KiB of legacy JS, and a label/name mismatch on the Copy button.
- Real-user Core Web Vitals should be in the Vercel dashboard (Speed Insights is installed). I could not access it.

Conclusion: **speed is not what is holding back "landing page experience."** The likely drags are freshness, consistency, unfinished content, and message match.

## 4. Organic overlap (Search Console, 2026-11-01 → 2026-11-28)

Pages on dayonecitizen.com ranking for queries containing "referral":
- /beyond-the-basics/redeem-codes: 592 impressions, position 8.6. This includes "star citizen referral code" at 459 impressions, position 8.3.
- /referral-code: 141 impressions, position 21.9. "star citizen referral code" is at 71 impressions, position 22.
- starcitizenhelp.com/enlist: "star citizen referral code" at 49 impressions, position 25.

**Google prefers the redeem-codes page over the actual referral page for the money query.** Its title is "Star Citizen Codes (2026): One Code Works for Every New Account", which is referral-flavoured. This cannibalisation is the main organic problem.

## 5. Prioritized changes

1. **Make freshness real and consistent (daily).** **Fixed pending the first automatic date on December 4, 2026** (dayonecitizen-main 08abf0e). Title and H1 were confirmed live Dec 2 via PR #252 (c8597ac). The page says "Checked daily since December 1, 2026". Not confirmed: the verification log's spot-check note. Since 08abf0e the date is recorded daily by the workflow, backed by Doc's twice-daily manual checks of STAR-GCQJ-N6NC. This is not a CI failure. On Dec 3 the page still showed December 1, 2026, which is expected. See open item A.
   - Where: src/data/verification.ts (VERIFIED_ON / DISPLAY / MONTH), src/app/referral-code/page.tsx lines ~171, ~259-260, ~676 ("Re-checked monthly"), line ~628 ("checks daily"), the title/description built from VERIFIED_MONTH, and .github/workflows/referral-check.yml (MAX_AGE_DAYS: 30).
   - What: record each daily check so the visible date is today or yesterday. Make the workflow_dispatch path auto-merge, or let it commit straight to main, so a check is one click. Drop MAX_AGE_DAYS to 2. Say "Checked daily · last verified <date>" everywhere. Keep Article dateModified in sync with the check date. Don't hard-code a month in the title. Use "(2026)", or only show the month when VERIFIED_ON falls in the current month.
   - Ads side (needs Scott's OK; not changed): the headline "Verified This Month" and description "Verified monthly" contradict the "Code Checked Daily" callout. The keyword "star citizen referral code november 2026" is now out of date.
   - Why: freshness and claim consistency are the core of a "verified code" page. Today the title is a month old, and the page contradicts itself and the ad.
   - Expected effect: better landing page experience and organic CTR. This is the most direct fix for the trust signals Google and users weigh.
2. **Remove the visible screenshot placeholder.** **Not confirmed.**
   - Where: page.tsx lines ~355-358 (`<ShotPlaceholder file="03-confirm-email.jpg" …>`).
   - What: add a real email-verification screenshot or delete the block.
   - Why: unfinished content is a classic low-quality signal.
   - Expected effect: a small but cheap quality gain.
3. **Strip expired event copy and the stale screenshot.** **Partly confirmed live Dec 2, 2026 via PR #252 (c8597ac).** Bonus history links to comm-links 21008 (Coramor 2956), 21084 (DefenseCon 2956), and 21225 (Foundation Festival 2026). Not confirmed: a statement that there is no IAE 2956 or Luminalia bonus and none is forecast, paint-gift disclosure removal, the fan-site sentence, and the cart-screenshot replacement.
   - Where: page.tsx step 4, lines ~366-405. Delete the hard-coded "IAE 2956 runs November 13 to 27, 2026" sentence. Rewrite the `ended` branch, which currently says "expected around IAE in late November". Remove or shrink the "welcome gift has ended" section. Replace getting-started-add-to-cart-citizen-starter-pack.jpg (old pack, $45) with a First Flight Pack cart shot.
   - Why: outdated time-bound claims hurt trust and relevance.
   - Expected effect: better landing page experience and fewer bounces.
4. **Answer "do I have to buy anything?" in one plain line in the hero.** **Not confirmed.** The Dec 2 live check did not confirm a 58-word answer block or a plain purchase line in the hero.
   - Where: page.tsx hero, under the code and CTA.
   - What: for example, "Free account gets the 50,000 UEC. To play, you need a game package (First Flight Pack, $60 list)." Simplify the FAQ answer to match.
   - Why: the ad promises "No Purchase Needed" and RSI's own enlist page frames UEC as earned after buying a package. A clear statement avoids a misleading-claim policy risk and matches the ad to the page.
   - Expected effect: better landing relevance and fewer pogo-sticks back to Google.
5. **Set up conversion tracking (none exists today).** **Not confirmed.**
   - Google Ads (Scott does this, or I can if he OKs it): Goals → Conversions → New → Website → manual setup. Create "RSI enlist click": category Sign-up (or Outbound click), count One, primary, 30-day click window. Optionally add a secondary "Referral code copy".
   - Site:
     - Load gtag once in src/app/layout.tsx with next/script (`strategy="afterInteractive"`), ID AW-18562621974. Alternatively use `@next/third-parties/google`.
     - Add src/lib/ads-conversion.ts with `reportEnlist()`, which calls `window.gtag?.('event','conversion',{send_to:'AW-18562621974/<LABEL>', transport_type:'beacon'})`.
     - Call it from the single delegated listener in src/components/OutboundLinkTracker.tsx when the host is robertsspaceindustries.com and the path starts with /enlist. That covers the hero CTAButton, ReferralStickyBar, ReferralBar, the inline "RSI enlist page" link, and the footer "Use my code" in one place, with no double-firing.
     - Optionally call a second label from CopyCode.onCopy.
     - Keep the existing /api/log and Vercel `Outbound` events as a cross-check.
   - Privacy: src/app/privacy-policy/page.tsx (~line 151) and src/app/cookie-policy/page.tsx currently promise "no analytics, advertising, or tracking cookies". Update them. For EEA/UK visitors (German and Russian queries appear), use Consent Mode v2 with ad_storage/ad_user_data/ad_personalization defaulted to denied in those regions. That allows cookieless pings and modeled conversions, or add a consent banner.
   - Verify with Tag Assistant and the conversion action's "Recording conversions" status.
   - Note that this is a proxy conversion. Real signups happen on RSI and can't be tagged, so the RSI recruit count is the ground truth.
   - Why: it lets you judge whether the $1.50 cap pays, and later lets you use Max Conversions bidding.
6. **Fix the cannibalisation (organic).** **Not confirmed** for the buying-the-game anchors: that page still links to `/referral-code` with four different anchor texts (open item B). The fix is already on the dayonecitizen-main work prompt. **Done Dec 1, 2026 via dayonecitizen-main PR #247** for the redeem-codes retitle (already recorded). Title: "Star Citizen Redeem & Gift Codes (2026): Where to Enter Them". H1: "Star Citizen Redeem Codes and Gift Codes (2026)". Neither targets the referral term. **Recorded live Dec 2, 2026, commit e54666a:** starcitizenhelp.com/enlist moved off "star citizen referral code" and links to dayonecitizen.com/referral-code. No 301 until after the Jan 5, 2027 move.
   - Where: src/app/beyond-the-basics/redeem-codes/page.tsx (TITLE line 19, description, FAQ).
   - What: retitle it around redeem/gift/promo codes, for example "Star Citizen Redeem Codes (2026): Gift & Event Codes Explained". Keep the referral mention to one short FAQ that links to /referral-code with the anchor text "Star Citizen referral code". On starcitizenhelp.com/enlist, point the primary link and anchor to the hub page. If that page is being retired, 301 it to dayonecitizen.com/referral-code.
   - Why: the redeem-codes page outranks the real referral page (8.3 vs 22) for "star citizen referral code".
   - Expected effect: consolidate signals onto /referral-code. This is the planned one-canonical-page fix.
7. **Cover the search terms you're paying for.** **Partly confirmed live Dec 2, 2026 via PR #252 (c8597ac).** One FAQPage with 17 Questions, and a "What RSI says" box quoting RSI ("Anyone registering with your personal code will automatically get 50,000 UEC…"). Not confirmed: the named extra questions from the original recommendation, and a HowTo with 6 steps. The live check found 7 JSON-LD blocks, all of which parse.
   As of commit 3c69059 the FAQPage has 19 questions, including "Is an invite code the same as a referral code?" and "What is the RSI referral program?". Those two were not part of the Dec 2 check.
   - Where: page.tsx FAQ and the matching FAQPage JSON-LD (lines ~150-200).
   - What: add short Q&As for "What are Star Citizen referral rewards / the referral program?", "Is there a referral code generator or randomizer?" (no; any valid code gives the same 50,000 UEC), "Where do I find my own referral code?" (RSI account → Referral Program), and "Where are redeem codes?" (link to the redeem-codes page). Consider pointing the German empfehlungscode traffic at /de/referral-code.
   - Why: query-to-page relevance is part of landing page experience and helps organic long-tail rankings.
8. **Small technical polish.** **Not confirmed.**
   - Add `sizes="(max-width: 768px) 100vw, 720px"` to the page's `<Image>` tags.
   - Drop `priority` from the step-1 screenshot. It's below the CTA, and the LCP element is text.
   - Make the Copy button's aria-label start with its visible text (src/components/CopyCode.tsx). This fixes the Lighthouse label-content-name-mismatch.
   - Set a page-specific twitter title and description in the page metadata.
   - Optionally change sitemap.ts changeFrequency for /referral-code to 'daily'.
   - Why: the lab score is already 95-98, so these are low impact. Do them after 1-7.

## 6. Not accessible / not available
- PageSpeed Insights API: HTTP 429, keyless quota is 0. Lighthouse was run locally instead. No CrUX field data.
- Vercel dashboard (real-user Web Vitals, analytics events): no access.
- `gh` is not logged in on the box. The public repo was read through the GitHub connector search and an anonymous shallow clone.
- Google's per-URL "landing page experience" details beyond the keyword-level rating are not exposed by the API.

## Status 2026-12-02

PR #252 (squash commit c8597acd49ff09d46cecc30ef0e4347ce56986b3, 2026-12-02 17:59 UTC; Vercel dpl_Ds1vN1Zx6BCUGszcRqxqGYHLzn3X) was checked live Dec 2. All 10 checks passed. Coverage below uses only that check, plus records already on file for the redeem-codes retitle (PR #247) and SCH `/enlist` (e54666a).

1. Freshness: fixed pending the first automatic date on December 4, 2026 (dayonecitizen-main 08abf0e). Title, H1, and "Checked daily since December 1, 2026" were confirmed live Dec 2. The verification-log spot-check note is not confirmed. Since 08abf0e the date is recorded daily by the workflow, backed by Doc's twice-daily manual checks. This is not a CI failure. See open item A.
2. Screenshot placeholder: not confirmed.
3. Expired event copy: partly covered. Bonus-history links to comm-links 21008, 21084, and 21225 are confirmed. No-IAE / no-Luminalia wording, paint-gift disclosure removal, the fan-site sentence, and the cart screenshot are not confirmed.
4. Plain purchase answer in the hero: not confirmed.
5. Conversion tracking: not confirmed.
6. Cannibalisation: buying-the-game anchors are not confirmed (open item B). Redeem-codes retitle is already recorded as done Dec 1, 2026, PR #247. SCH `/enlist` is already recorded live Dec 2, 2026, commit e54666a.
7. Search-term coverage: partly covered. One FAQPage with 17 Questions and the "What RSI says" RSI quote are confirmed. The named extra questions and a HowTo with 6 steps are not confirmed.
   As of commit 3c69059 the FAQPage has 19 questions, including "Is an invite code the same as a referral code?" and "What is the RSI referral program?". Those two were not part of the Dec 2 check.
8. Small technical polish: not confirmed.

Open items, recorded only:

A. Not a CI failure. Doc decided on Dec 3, 2026 that the "Code last verified" date is recorded automatically every day. He checks STAR-GCQJ-N6NC by hand every morning and afternoon while reviewing new referrals and prospects on RSI, and he will say if the code stops working. dayonecitizen-main commit 08abf0e (pushed Dec 3, build and Vercel passed): .github/workflows/referral-check.yml runs daily at 14:17 UTC (8:17 AM CT) and records today's date (US Central) in src/data/verification.ts, with a log entry ending "(daily record)", committed to main as Doc. The old "Referral code check due" reminder issue is removed. A manual run can still record a specific date. Kill switch: Actions variable REFERRAL_AUTO_RECORD=off, used only if Doc reports the code broken. Every network site (SCH, freeflyevent, bestspacesim, iheldtheline, 42ndsquadron) reads the date from dayonecitizen.com/api/referral-verified with a 1-hour refresh. No other repo needs edits. First automatic date: December 4, 2026. On Dec 3 the page still showed December 1, which is expected. Freshness is fixed pending that first automatic date.

B. https://dayonecitizen.com/day-one-citizen/buying-the-game (src/app/day-one-citizen/buying-the-game/page.tsx in dayonecitizen-main) still links to /referral-code with four different anchor texts. The fix is already on the dayonecitizen-main work prompt. Make no separate task or idea for it.
