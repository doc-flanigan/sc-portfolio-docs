# SCH Domain Move — Runbook

**Purpose:** move starcitizenhelp.com 1:1 to `help.dayonecitizen.com`, a
hostname that follows the fan-site domain rule.
**Status: SCHEDULED — early January 2027** (Doc's decision, 2026-10-02;
replaces the 2026-10-01 "contingency only" call). Keep starcitizenhelp.com
through IAE (late Nov–early Dec), then run Phase 1 on a weekday in the first
full week of January. Nothing visible changes before then.
**Break-glass still applies:** if CIG/RSI makes contact before January, run
this runbook within one working day on their clock instead.
**Move day: Wednesday 6 January 2027** (was Tuesday 5 January, with the 6th as
the fallback). **Fallback: Thursday 7 January.** See the 2027-01-01 refresh below.
**Reviewed by the SEO desk (Grok) on 2026-12-01.** Its decisions are in the next
section and are folded into the steps below.
**Reviewed again by Doc on 2026-12-13** (Grok's second pass). Those decisions are
in the section after it and are folded in too.
**One source of truth:** this runbook. `ops/sch-domain-move-plan-2026-12.md` in
`sc-portfolio` was the 2026-12-01 review packet; it now only points here.

**Redirect codes:** every redirect in this runbook is permanent. The two old-host
domain redirects in Vercel are set to **301** (2027-01-01 refresh, decision 2).
Next.js `permanent: true` rules send **308**. Google's site-move guide accepts both.

## Pre-move refresh (2027-01-01)

Where this section and an older one disagree, this section wins.

**Decisions** (merging this change adopts them):
1. **Move on Wednesday 6 January, fallback Thursday 7 January.** No RSI patch or Free
   Fly with a date on 5, 6 or 7 January turned up on 1 January, though RSI's own
   schedule page didn't load. Check it again on the 5th. SCH's two Monday jobs
   (patch notes and guide-drift) run on the 4th, so a Wednesday move starts after them.
2. **301, not 308, for the two old-host domain redirects** (changes decision 1 of
   2026-12-13 on the code only; both hosts still go straight to the new one). Google's
   site-move guide accepts 301 and 308, but its Change of Address page says the tool
   checks "for 301s on a few pages". Vercel offers either.
3. **Leave dayone's duplicate guides alone until about week 10 (17 March 2027).**
   This holds the 2026-10-29 decision on `food-drink-survival`, `ccu-chains` and
   `ship-equipment`, and answers the "decide before move day" note on the other four.
   On move day only the keybinds canonical and the plain links are repointed. Google
   advises changing one thing at a time.

**Done since the last edit:**
- Glossary (P0.8): dayone #256 and SCH #117 merged 2026-12-19. `/glossary` on SCH
  already redirects to dayone's glossary.
- SCH pre-move PR #120 (P0.1, P0.14) merged 2026-12-19.
- Search Console API access (P0.10): service account added 2026-12-01 and the OAuth app
  moved to production, so the token no longer expires weekly
  (`gsc-mcp-server/GSC-SERVICE-ACCOUNT-SETUP.md` in sc-portfolio).
- Search Console properties (P0.16): `https://www.starcitizenhelp.com/` and
  `https://help.dayonecitizen.com/` verified 2026-12-24 (Google's mails that day).
- RSI site-name check (P0.15): the Fankit and Fandom FAQ (updated 2026-09-02, read
  2027-01-01) restricts the "site URL (domain)". It sets no rule for a site's name.
- freeflyevent, bestspacesim and iheldtheline have no links left to the old host.
- DNS: dayonecitizen.com has a wildcard record to Vercel, so `help.` only needs adding
  to the project.

**Still open before the move:** P0.3 (GoDaddy, hard blocker), Bing (P0.16), off-site
links (P0.11), and the move-day changes for dayone, SCH and sc-portfolio.

## SEO desk review decisions (2026-12-01)

1. **The Jan 1 phase-out redirects must not touch SCH.** highestfundedgame.com
   and o7meaning.com point at dayonecitizen.com URLs: o7meaning at dayone's
   glossary (it already 308s to `/glossary#term-o7`), highestfundedgame at
   **https://dayonecitizen.com/** (homepage; resolved in the follow-up below). No
   retiring domain may redirect to starcitizenhelp.com or help.dayonecitizen.com,
   so nothing chains through the move. Checked 2026-12-01: none does.
   **Update 2026-12-13:** highestfundedgame (live 2 Dec), o7meaning and
   42ndsquadron are already redirecting. Only **4 micro-domains** are left for
   Jan 1: `pledgemeaning.com`, `o7citizen.com`, `screferralreward.com`,
   `screferralbonus.com`. Together they had **1 click in 91 days**
   (`seo-desk/phase-out.csv`), and all point at dayonecitizen.com, never at SCH.
   So Jan 1 and Jan 5 don't overlap.
2. **Recovery metric:** primary = average Google position for a fixed list of
   SCH's top 20 non-brand queries (`sch-move-baseline.md`). The clicks ratio to
   dayone + freeflyevent is a secondary check only, because dayone changes in
   January (eight domains redirecting in, referral-page work, ads) and
   freeflyevent spikes around events. Always sum the old and new Search Console
   properties.
3. **Search Console:** dayonecitizen.com is a Domain property
   (`sc-domain:dayonecitizen.com`, confirmed 2026-12-01), so it would count
   help.dayonecitizen.com. Add help.dayonecitizen.com as its own URL-prefix
   property, and report the hub from the existing URL-prefix property
   `https://dayonecitizen.com/`.
4. **Old domain:** keep starcitizenhelp.com renewed and redirecting for as long
   as the network runs (was "2–3 years"). Residual risk: the domain itself still
   contains "Star Citizen". If CIG asks, letting it lapse is the fallback.
5. **Glossary retirement (P0.8):** merged by mid-December so it's re-crawled
   before the holidays. Freeze SCH content for the 2 weeks before move day.
   _Status 2026-12-13: both PRs are open and green, not merged (see P0.8)._
6. **Move day** stays Tue 5 Jan 2027 (fallback Wed 6 Jan), with the 30 December
   release-schedule check above.
7. **Bing Site Move and Google Change of Address run the same morning**, both
   only after the redirects are verified with real page loads (step 4).

**Follow-up from the SEO desk (2026-12-01, second pass):**
- **P0.12 resolved:** highestfundedgame.com's Jan 1, 2027 redirect target is
  **https://dayonecitizen.com/** (homepage). Only 5 clicks in 3 months, so no
  new funding page. The desk fixes the "or starcitizenhelp.com" wording in its
  own `seo-desk/phase-out.csv` (docs PR #2).
- **Recovery metric is two fixed query groups, tracked separately** (see
  `sch-move-baseline.md`): Group A = the 20 CCU-calculator + keybinds queries;
  Group B = 10 queries for SCH's other high-impression guides (quantum travel,
  in-game shops, adding friends, system requirements, error codes / 4226,
  medical, call your ship), same 28-day window, page-filtered. Track both groups
  at every checkpoint, plus total SCH clicks (old + new properties combined).
  The recovery target applies to each group separately.
- **Risk:** the Search Console API token keeps expiring (again on 2026-12-01,
  so both lists were read from the web UI). That is why P0.10 (service-account
  access) matters for 10 weeks of tracking.

## Doc's review decisions (2026-12-13)

1. **Redirects are pure Vercel domain-level 308s.** `starcitizenhelp.com` **and**
   `www.starcitizenhelp.com` each get a Vercel domain redirect **straight to
   `https://help.dayonecitizen.com`** (path kept). No chain `www` → apex →
   `help`. The old-host and `www` code redirects in SCH's `next.config.ts` are
   removed (SCH PR, staged 2026-12-13), so the host move lives in one place.
   **Accepted cost:** the ~15 special-case URLs (tranche-1 slugs that go to
   dayone, numeric `/game-guides/1`–`12`, `/glossary`) take **2 hops** from the
   old host (domain 308, then the path rule on the new host). That's better than
   split-host redirect bugs.
2. **No rebrand on move day.** The site stays **"StarCitizenHelp"**; only the
   ".com" goes. Navbar, footer, `/about` and `llms.txt` say "StarCitizenHelp",
   and `/about` + `llms.txt` add "Formerly at starcitizenhelp.com" once the site
   runs on the new host. Any rebrand waits **60–90 days after the move** (P0.14).
3. **JSON-LD (WebSite):** `name: "StarCitizenHelp"`, `url` = the site URL
   (`https://help.dayonecitizen.com` after the flip),
   `alternateName: ["StarCitizenHelp.com", "Day One Citizen Help"]`, and
   `isPartOf` → `https://dayonecitizen.com`. **Never** put the old,
   redirecting domain in `sameAs`.
4. **Missed old-domain references** are added to P0.1 (gamelog rules + bug
   report, IndexNow fallback, `.env.example`, `gen-sources`). The guide-drift
   workflow gets fixed before the 22 Dec freeze.
5. **Search Console + Bing:** two URL-prefix properties are added **before** 5
   Jan (P0.16). The new sitemap is submitted **before** Change of Address; the
   old sitemap stays submitted. Bing Site Move is a required step (about 1,059
   Bing clicks a month).
6. **Checks after every change:** `site-health` + `deep-diag` after **each**
   domain or redirect change (step 4b).
7. **GitHub burst safety:** move-day PRs are pre-staged and built ahead of
   time, workspace scripts accept both hosts early, and move day merges one
   repo at a time (P0.17).

## Why move voluntarily (decided 2026-10-02)

- **The rule isn't a gray area.** RSI's Fan Site policy bars "Star Citizen",
  "Roberts Space Industries", "Cloud Imperium", "Turbulent" and "Squadron 42"
  from the domain, and also bars in-game entity names (ship manufacturers etc.).
  starcitizenhelp.com breaks the first clause directly. The new hostname
  contains none of them. Only the domain is the problem: content, referral
  links and fan-site status are fine, so a rename fixes it completely.
- **Enforcement looks inactive, not permissive.** There is no public record of
  CIG seizing fan domains. What exists is self-policing: StarCitizen-Kantine.de
  renamed itself to SC-Kantine.de in August 2025 to comply with this clause.
  The policy reserves "all rights in law and equity" for sites that could be
  confused with official ones, which points to notice-then-escalate.
  Near-term chance of a letter is low, but visibility is what turns a dormant
  rule into a ticket, and SCH is the network's most visible asset.
- **"Wait until they ask" only wins if they never ask.** A letter in late
  November means moving on CIG's clock during the window that produces the
  clicks. January is the quietest stretch, and leaves about two months of
  buffer after a ~10-week settle before Invictus (around May).
- **July's test doesn't argue against this.** Tranche 1 moved two guides onto
  *existing dayone URLs* on a host that ranks the same content about a position
  worse. A 1:1 move with the same paths is a different operation. Google's
  guidance: permanent redirects don't cost PageRank.

**Rejected destinations:**
- `dayonecitizen.com/help/` (subfolder): helps the hub most on paper, but the
  Change of Address tool doesn't apply to path moves, and it repeats the failed
  test (strong pages onto a property with an indexing problem). Revisit only
  once dayone is getting indexed and ranking on its own.
- New standalone .com: same redirect mechanics, no history, worse brand
  continuity, one more hostname to explain to AI crawlers. Only worth it if
  SCH shouldn't carry the dayone name.
- Folding into dayone's pages: still wrong (see tranche 1).

**Expectation to set:** Google treats a subdomain mostly as its own site, so
this will not fix dayonecitizen.com's rankings. That's acceptable. The goal is
to keep SCH's rankings, not to donate them to a weaker host.

## Why a rename and not a fold into dayone (original 2026-10-01 note)

The tranche-1 migration (Jul 2026) moved 2 SCH guides onto dayone. Rankings took
about 10 weeks to recover (party-management position 6.0 → 7.1,
inventory-management 7.1 → 6.8 by mid-Sep), and nothing was gained.
A 1:1 whole-site move (same pages, same paths, new host) is the kind of move
search engines handle best. SCH stays the in-game help site; only the hostname
changes. See `kill-review-2026-10.md` and memory `dayonecitizen-seo-push`.

## Target hostname

**Decided (Doc, 2026-10-01): `help.dayonecitizen.com`.** Any other new domain would have to build authority from zero.
- Follows the domain rule, and nothing new needs to be bought.
- DNS is already on Vercel, because dayonecitizen.com uses Vercel DNS, so adding
  the domain to the project works immediately.
- Matches `ask.dayonecitizen.com`.
- Brings SCH under the dayone brand without merging the two sites.

Alternative: a standalone compliant .com, if Doc wants SCH to keep its own
brand. That domain would need to be bought and registered in GSC and BWT
before the move, which costs a day. Decide this in advance, not on the day.

**Reporting gotcha with the subdomain:** `sc-domain:dayonecitizen.com` covers
every subdomain, so SCH traffic would land in dayone's GSC numbers (confirmed
2026-12-01: dayonecitizen.com is a Domain property). Add a
**URL-prefix property `https://help.dayonecitizen.com/`** for separate
reporting, and point the audit scripts at it. Report the hub from the URL-prefix
property **`https://dayonecitizen.com/`**, which already exists and excludes
subdomains.

---

## Phase 0: peacetime prep (do now; no visible change)

Doing this phase turns move day from "edit 25 files under pressure" into
"change one env var and redeploy".

- [x] **P0.1 Single site-URL constant in SCH.** _(SCH PR #62, 2026-10-01)_ There is none today. The
  literal `https://starcitizenhelp.com` is hardcoded in about 25 source files
  (about 190 hits in about 50 files). Add `src/lib/site.ts` exporting
  `SITE_URL = process.env.NEXT_PUBLIC_SITE_URL ?? 'https://starcitizenhelp.com'`
  and route everything below through it:
  - per-page `alternates.canonical` + `openGraph.url` (11 page files, plus the
    template in `game-guides/[slug]/page.tsx:23`)
  - `layout.tsx` (`metadataBase`, og.url)
  - JSON-LD in `app/page.tsx` (WebSite + SearchAction), `updates/page.tsx`,
    `game-guides/[slug]/page.tsx` (`SITE`), `PageSources.tsx` (`SITE_ORIGIN`)
  - `sitemap.ts` (`base`), `app/llms.txt/route.ts` (`SITE`)
  - `src/data/guides.ts`: about 30 `ogImage`/`image` absolute URLs + about 4
    in-body self-links. Make these relative or build them from SITE_URL.
  - `public/robots.txt` `Sitemap:` line: replace it with an `app/robots.ts`
    that uses SITE_URL.
  - `scripts/indexnow.mjs` already reads `NEXT_PUBLIC_SITE_URL`; just check it.
  - **Check it's a pure refactor:** build before and after, diff the generated
    HTML for every route, and expect **zero diff**. Ship it as a PR in
    `doc-flanigan/StarCitizenHelp` (`StarCitizenHelp-live/` is only the local
    folder name in the workspace).
  - **Missed in PR #62 (found 2026-12-13, merged in SCH #120 on 2026-12-19):**
    - [x] `src/lib/gamelog/rules.ts:18`: system-requirements source link → `${SITE_URL}`.
    - [x] `src/lib/gamelog/bugReport.ts:9`: bug-report header → `${SITE_HOST}`.
    - [x] `scripts/indexnow.mjs:14` `FALLBACK_HOST` → the shared default.
    - [x] `.env.example`: no hardcoded value; says to leave it unset until move day.
    - [x] `package.json` `gen-sources` argument →
      `help.dayonecitizen.com,starcitizenhelp.com` (the docs repo's
      `claims/gen-sources.mjs` now accepts a list, so ledger usage lines under
      either host still count), and `src/data/page-sources.generated.json`
      `domain` regenerated, not hand-edited.
    - The default address now lives only in SCH's `site.config.mjs`, read by
      `src/lib/site.ts`, `next.config.ts` and `scripts/indexnow.mjs`.
- [x] **P0.2 Make `next.config.ts` host redirects generic.** _(PR #62)_ Today: www → apex
  (`:10-11`) and `star-citizen-help.vercel.app` → apex (`:20-21`), both
  hardcoded. Prepare (but don't enable) a rule set keyed on SITE_URL. When
  SITE_URL is not starcitizenhelp.com, every `starcitizenhelp.com` /
  `www.starcitizenhelp.com` / vercel.app host 301/308s `/:path*` → `SITE_URL/:path*`.
  - **Superseded 2026-12-13 (Doc's decision 1):** the old apex and `www` are
    redirected by **Vercel domain redirects** (308) straight to
    `https://help.dayonecitizen.com`, so the code rules for those two hosts are
    removed in the SCH pre-move PR. Checked 2026-12-13: `www.starcitizenhelp.com`
    already has a Vercel domain 308 to the apex, so removing the code rule
    changes nothing today. The `star-citizen-help.vercel.app` → `SITE_URL` code
    rule **stays** (it's a guard, not part of the move).
- [ ] **P0.3 Renewal — HARD BLOCKER before cutover.** _(Still open 2027-01-01: no
  GoDaddy mail shows a renewal since 2026-05-10; the domain expires about 2027-05-09.)_ Vercel shows
  `renew: false` for starcitizenhelp.com because Vercel is only its DNS, not its
  registrar; the registrar is GoDaddy. GoDaddy mail shows auto-renew on and a
  1-year renewal on 2026-05-10, so the next renewal is about **2027-05-10**
  (from Doc's mail, 2026-12-09; not checked in the GoDaddy account). **Before the
  move, Doc confirms in GoDaddy that auto-renew is on and the payment card is
  current, and extends it multi-year.** Don't cut over until that's confirmed.
  Original note: set starcitizenhelp.com to auto-renew, multi-year if
  the registrar allows it. The old domain carries the 301/308s, the backlinks, and
  `contact@starcitizenhelp.com` mail (`mailto:` in PrivacyPolicy, CookiePolicy,
  `views/Tools.tsx:632`). **Keep it renewed and redirecting for as long as the
  network runs** (SEO desk review 2026-12-01). Residual risk: the name itself
  contains "Star Citizen"; if CIG asks, letting it lapse is the fallback.
- [x] **P0.4 Check the Change of Address tool supports this move** (different
  registrable domain → subdomain). **Answer (Doc's review 2026-10-02, from
  Google's docs):** yes. The tool covers moves from one domain or subdomain to
  another, including hosts like `m.example.com`. It does **not** cover path
  moves (`/help/`), and it doesn't move subdomains *under the source* unless
  each is submitted too (SCH has none besides `www`, which already 301/308s).
  Re-confirm in GSC on move day. If GSC still refuses, the fallback is 301/308s +
  sitemaps + Request Indexing on the top 20 URLs.
- [x] **P0.6 Fan-site notice + disclosure travel with the pages.** The
  disclaimer must stay "open, obvious, readily seen" on every page of the new
  host, with a link to the official RSI site. The referral/affiliate disclosure
  moves too. Both live in the shared `Footer.tsx`, so they move automatically.
  The footer had no plain link to the official site (RSI was only reachable
  through referral and in-guide links). Added in SCH PR #66 (2026-10-02).
  Check all three on move day (step 4). The policy's real trigger is *looking
  official*, not using a referral code.
- [x] **P0.5 Optional, recommended anyway:** _(PR #62)_ add the `Link: rel="canonical"`
  HTTP header to SCH's middleware (the 747live hijack hardening never reached
  SCH; its middleware only logs AI bots). Build it from SITE_URL so it moves
  with the site.
- [x] **P0.7 Backlink inventory** _(BWT Backlinks export, 2026-10-21)_. Bing
  sees 6 referring domains / 8 pages. The BWT API (`link_counts`) returned
  none, so use the dashboard's "Download all".
  - Network: freeflyevent.com (3). These get repointed on move day (step 7).
  - Only external link worth keeping: **commrelay.fr** (French SC community).
    Outreach after the move (Phase 2).
  - The rest are low-value: star-hangar.com (reseller), shortcutposters.com,
    showu.net, accountshark.net. Leave them alone. No disavow needed; the 301/308s
    carry them.
  - Takeaway: external link equity is negligible, so links are not a reason
    to delay or reshape the move. Re-export the list in the step 1 baseline.
- [x] **P0.8 Retire SCH's glossary into dayone's** _(decided 2026-11-05, Doc:
  "lets go with your recs")_. Two copies on one domain would duplicate each
  other after the move, and SCH's page earns little (7 clicks / 2,268
  impressions in 90 days to 2026-11-02, average position 14.6). dayone's
  `src/data/glossary.ts` is the single source (317 terms on 11/5). Build it after
  the IAE freeze lifts, as one dayone PR then one SCH PR. **Target: both merged
  by mid-December (about 15 Dec)** so Google re-crawls them before the holidays
  (SEO desk review 2026-12-01; this replaces "SCH merges on move day"). Then
  **freeze SCH content for the 2 weeks before move day** (from about 22 Dec):
  - **dayone first:** port the 9 SCH-only terms (LTP, Curelife Medical Tool
    (CMT), Crafting, Engineering, Nyx, Levski, Warbond, Vulkan, LAMP). Re-diff
    first, because both lists will have changed by then.
  - **SCH tooltips** (`GlossaryText` auto-wraps terms in GameGuides,
    GettingStarted, GuideDetail, Home, Updates, FeaturedResourceCard): read
    dayone's data at build time (`/api/glossary`, as freeflyevent does), with a
    committed snapshot as fallback so a failed fetch never breaks the build.
    Hover-only, with **no per-term link** to dayone: one cross-domain link per
    underlined term on every guide reads as a link scheme between network
    sites.
  - **Skip-list for the auto-wrapper:** dayone has everyday-word terms that
    would underline ordinary prose (Cannon, Missile, Cooler, Radar, Repeater,
    Gatling, Torpedo, Component and others). Wrap only terms that aren't on the
    list.
  - **Remove the page and every pointer to it:** delete `/glossary`, then the
    footer link (cross-portfolio footer links are banned, so no replacement),
    the homepage `SearchAction` that targets `/glossary?q=`, the sitemap entry
    and the `llms.txt` line. Any in-body "see the glossary" links become plain
    links to dayonecitizen.com/glossary.
  - **Status: merged 2026-12-19** (dayone #256, then SCH #117), with a permanent
    redirect from SCH's `/glossary` to `https://dayonecitizen.com/glossary`.
- [ ] **P0.9 Contact email** _(added 2026-12-01)_. Replace
  `contact@starcitizenhelp.com` on SCH's privacy, cookie and tools pages with
  `doc@dayonecitizen.com`. Mail forwarding was never set up for this domain.
- [x] **P0.10 Search Console service account** _(done 2026-12-01)_. Added as a
  restricted user, and the OAuth app is in production, so the token no longer expires
  weekly. The `https://help.dayonecitizen.com/` property is read with Doc's OAuth
  token; the service account reaches the same pages through
  `sc-domain:dayonecitizen.com`.
- [ ] **P0.11 Off-site links Doc controls** _(added 2026-12-01)_. RSI org page,
  Spectrum posts, Discord, YouTube descriptions.
- [x] **P0.12 Phase-out redirects avoid SCH** _(SEO desk review 2026-12-01)_.
  The Jan 1 phase-out (highestfundedgame, o7meaning and the rest) targets
  dayonecitizen.com URLs only, never starcitizenhelp.com or
  help.dayonecitizen.com. **Resolved 2026-12-01:** highestfundedgame →
  https://dayonecitizen.com/ (homepage).
- [ ] **P0.13 Release check** _(SEO desk review 2026-12-01)_. Checked 2027-01-01: no
  dated patch or Free Fly found for 5 to 7 January, but RSI's own schedule didn't load.
  Look at it again on 5 January; if a patch is due on the 6th, move on the 7th.
- [x] **P0.14 Keep the name "StarCitizenHelp"** _(Doc, 2026-12-13)_. Navbar
  aria-label, footer copyright, `/about` (2 places) and the `llms.txt` header say
  "StarCitizenHelp" instead of "StarCitizenHelp.com". `/about` and `llms.txt`
  show "Formerly at starcitizenhelp.com" only once the site runs on the new host.
  JSON-LD as in Doc's decision 3. Merged in SCH #120 (2026-12-19). No rebrand
  until 60–90 days after the move.
- [x] **P0.15 RSI site-name check** _(Doc, 2026-12-13)_. **Read 2027-01-01: the policy
  restricts the domain only, so the name stays.** Original note: before move day,
  re-read RSI's Fan Site policy and confirm that it restricts only the **domain
  name**, not a site's **display name** such as "StarCitizenHelp". If it also
  covers site names, decide the name before 5 Jan instead of keeping it.
- [ ] **P0.16 Search Console + Bing set up before the move** _(Doc, 2026-12-13)_.
  - **Done 2026-12-24:** **two URL-prefix properties** in GSC:
    `https://www.starcitizenhelp.com/` (Change of Address doesn't cover
    subdomains, so `www` gets its own Change of Address) and
    `https://help.dayonecitizen.com/` (auto-verifies through the
    `sc-domain:dayonecitizen.com` Domain property).
  - Keep the old sitemap submitted in GSC for the whole move.
  - Add + verify `help.dayonecitizen.com` in Bing Webmaster Tools ahead of time
    (Bing is about 1,059 clicks a month). **Still open.** Look for the Site Move tool
    while there: users report that Bing removed it (step 5).
  - Record the 28-day GSC baseline in `sch-move-baseline.md` (done 2026-12-13
    with Doc's figures for Nov 10–Dec 9).
- [ ] **P0.17 GitHub burst safety: pre-stage move day** _(Doc, 2026-12-13)_.
  GitHub's abuse detection suspended the account on 2026-10-18, and move day
  touches several repos. So:
  - Open each move-day PR ahead of time, numbered, with `npm run build`
    passing and a "why" body: dayone (keybinds + guide canonicals → new host),
    freeflyevent (body links), sc-portfolio (workspace scripts, step 7), docs
    (ledger usage lines, STATUS/CLAUDE tables). Target: all open by 30 Dec.
  - Make workspace scripts accept **both** hosts before move day where they
    can (site-health, deep-diag, indexnow-all, source-watch-agent and the
    gsc-mcp-server scripts; 17 files in sc-portfolio name starcitizenhelp.com
    as of 2026-12-13), so move day only flips which host is primary.
  - On move day, merge **one repo at a time**, a few minutes apart, after Doc's
    OK on each. Stop at the first account-level GitHub error.
  - **2027-01-01:** nothing was open. Drafts exist for dayone, SCH, sc-portfolio and this
    file. freeflyevent needs none. Ledger usage lines stay as they are, because
    `gen-sources.mjs` accepts both hosts.

---

## Phase 1: move day (about 4–6 hours)

Do it on a weekday morning, and **not during a Free Fly / IAE window** unless
CIG's deadline forces it.

1. **Snapshot baselines** (needed to judge recovery):
   - **Primary:** re-pull both fixed query groups (A: 20 queries, B: 10
     page-filtered queries) in `sch-move-baseline.md` for the 28 days before
     move day, plus total SCH clicks, and fill in its "Before move" row.
   - `node gsc-mcp-server/report.mjs`
   - BWT search + AI Performance pages for starcitizenhelp.com (Chrome flow)
   - `node gsc-mcp-server/cta-report.mjs --days 28`
   - Save these to `docs/seo/sch-move-baseline-YYYY-MM-DD.md`.
2. **Add the domain:** add `help.dayonecitizen.com` to Vercel project
   `star-citizen-help` (prj_tQVBlOddENyn3EmYyHJW7cm3cfVH). DNS is automatic on
   Vercel DNS. Wait for the cert.
   **Timing:** once the certificate issues, go straight to the env flip in step 3.
   Until then the new host serves a duplicate of the old site, so keep that window to
   minutes.
3. **Flip the env and the domains:** in Vercel Production, set
   `NEXT_PUBLIC_SITE_URL=https://help.dayonecitizen.com`, then merge the SCH move-day
   PR, whose production build picks the new address up (no PR: redeploy by hand). Check
   that the new host's `/sitemap.xml` lists the new host. Then, in the
   `star-citizen-help` project's Domains, set
   **both** `starcitizenhelp.com` and `www.starcitizenhelp.com` to **redirect
   (301, not Vercel's default 308) to `https://help.dayonecitizen.com`**. `www` points straight at the new
   host, not at the apex, so there's no `www` → apex → `help` chain. The code no
   longer redirects these hosts (Doc's decision 1).
   - **Timing:** set the two domain redirects **immediately after this step's env/SCH
     deploy is live** and the sitemap check passes. This is the redirect the desk called
     step 4. Until it's done, both hosts serve the site, so keep that window to minutes.
   - `/glossary` on the new host must already redirect to
     `https://dayonecitizen.com/glossary` (keep `?q=`); from the old host that's
     2 hops, which is accepted.
4. **Verify** with GET, not HEAD (HEAD hides headers). Use direct
   `curl -sS -D - -o /dev/null <url>` checks. (This is the desk's "step 5"; the
   numbering here is unchanged.)
   - `http://starcitizenhelp.com/` and `http://www.starcitizenhelp.com/` → **2 hops**:
     a 308 upgrade to HTTPS on the same host, then a 301 to
     `https://help.dayonecitizen.com/`. No loop.
   - `https://starcitizenhelp.com/<path>` and `www.` → **one 301 to the same
     path** on the new host, for `/`, `/tools`, `/game-guides/keybinds`,
     `/updates`. `www` must land on `help.dayonecitizen.com` in one hop, not via
     the apex.
   - The special cases take 2 hops and must not loop: one tranche-1 slug (→
     dayone), `/game-guides/1` (→ `/game-guides/ship-equipment`) and
     `/glossary` (→ dayone glossary).
   - `star-citizen-help.vercel.app` still 308s to the new host.
   - New host: self-referencing canonical, og:url, JSON-LD urls, sitemap.xml,
     robots.txt, `/llms.txt` all on the new host.
   - IndexNow key file is served at the new host (GET the key URL on
     help.dayonecitizen.com and check the body).
   - **No old hostname hardcoded** in structured data (JSON-LD), Open Graph /
     Twitter image URLs, RSS feeds or llms.txt. Grep each test page's HTML and
     `/llms.txt` for `starcitizenhelp.com`, ignoring case. **Expected hits, and only
     these:** "Formerly at starcitizenhelp.com" on `/about` and in `/llms.txt`, and
     `"StarCitizenHelp.com"` in the homepage JSON-LD's `alternateName`. No
     `https://starcitizenhelp.com` anywhere. SCH has no RSS feed
     today (checked 2026-12-01); if one is added before the move, include it.
   - Uptime/monitoring checks (`site-health`, `deep-diag`, any external monitor)
     and Vercel analytics point at the new host.
   - CTA click → row in the Sheet with `site=help.dayonecitizen.com`.
   - Run `npm run site-health` and `npm run deep-diag` **right after the
     `3-workspace-scripts` PR merges** (step 7 here; the desk called it step 6).
   - Footer on the new host: fan-site disclaimer, RSI link, and affiliate
     disclosure all visible (P0.6).
   - `/about` and `/llms.txt` show "Formerly at starcitizenhelp.com"; the
     homepage WebSite JSON-LD has `url` = the new host and no old domain in
     `sameAs` (P0.14).
4b. **After each domain or redirect change** (the env flip, each Vercel domain
   redirect, and later any rule change): run `npm run site-health` and
   `npm run deep-diag` and check:
   - exactly one site-name suffix in each `<title>`;
   - the sitemap lists canonical URLs that return 200 only (no redirects);
   - the `star-citizen-help.vercel.app` 308 guard still works;
   - the referral code is `STAR-GCQJ-N6NC` wherever it shows. It is meant to appear on
     `/enlist`, `/getting-started`, in some guides and in `llms.txt`.
5. **Search engines** (SEO desk review 2026-12-01: Google Change of Address
   and Bing's side run **the same morning**, and **only after step 4's
   redirect checks pass with real page loads**):
   - GSC (properties already added under P0.16): **submit the new
     `/sitemap.xml` first**, then file **Change of Address** from
     `sc-domain:starcitizenhelp.com` → `https://help.dayonecitizen.com/`, and a
     separate one from `https://www.starcitizenhelp.com/`. Leave the old
     sitemap submitted. Request Indexing on the top 10 pages. (P0.4 fallback if
     GSC refuses.)
   - BWT (**required**, about 1,059 clicks a month): new host already
     verified (P0.16). Submit the new sitemap. If the **Site Move** tool is there, run it
     (old → new). Users in Microsoft's forum say it was removed, and no Microsoft page
     confirmed that either way, so don't wait on it: the redirects, the sitemap and
     IndexNow carry the move.
   - IndexNow: **run it by hand after the move-day deploy is live**, from the SCH repo:
     `NEXT_PUBLIC_SITE_URL=https://help.dayonecitizen.com npm run indexnow`. The
     automatic ping at the end of that build reads the sitemap of the previous build,
     which still lists the old host, so its ping doesn't count. Redirected URLs may be
     submitted too, but the key file has to sit on the same host, and the old host now
     redirects. Try the old URLs once; if IndexNow refuses them
     (403 or 422), leave it; Bing follows the 301s on recrawl.
   - Keep the old GSC/BWT properties forever; that's where the 301/308s get
     monitored.
6. **AI-citation mitigation:** most AI assistants (ChatGPT search, Copilot)
   draw on Bing's index, so the BWT sitemap, IndexNow pings and (if it exists) Site Move are
   the main lever. The 301/308s mean live fetches of old URLs still land on the right
   page. `llms.txt` on the new host lists new URLs automatically (P0.1).
7. **Workspace scripts** (replace the starcitizenhelp entries, or add the new
   host next to them):
   - `scripts/`: `site-health.mjs` (apex + project; move the old host into
     `REDIRECT_DOMAINS`), `deep-diag.mjs` (SITES + NETWORK_HOSTS),
     `indexnow-all.mjs`, `source-watch-agent.mjs`
   - `gsc-mcp-server/`: `report.mjs`, `index-audit.mjs`,
     `canonical-hijack-audit.mjs`, `ctr-gap-audit.mjs` (+ `ctr-gap-ignore.txt`
     page entries), `submit-sitemaps.mjs`, `freefly-pulse.mjs`,
     `migration-report.mjs` (6 source URLs)
   - `dashboard/`: nothing to do. Doc retired the dashboard on 2026-12-31.
   - `migration-report.mjs` keeps its old URLs: it reads tranche 1's history.
   - `dayonecitizen-main`: `/day-one-citizen/keybinds` has a cross-domain
     canonical to SCH's keybinds page (dayone PR #119). Repoint it to the
     new host.
   - **On hold until about 17 March 2027** (2027-01-01 refresh, decision 3). Decided
     2026-10-29: give dayone
     `/beyond-the-basics/food-drink-survival`, `/ccu-chains` and
     `/ship-equipment` a cross-domain canonical straight to the matching
     `help.dayonecitizen.com/game-guides/…` page and drop them from the dayone
     sitemap (the keybinds pattern). They duplicate the SCH guides, and Google
     had never crawled them as of 10/29. Held until move day so the canonical
     doesn't need a second repoint. Keep them as pages (no 301/308) so dayone's
     Beyond the Basics flow still works for readers.
   - **Out of date as of 2026-12-01 (Grok audit; Search Console Nov 1–28):**
     Google now crawls and shows dayone's Beyond the Basics guides.
     `/beyond-the-basics/shops-directory` had 6,162 impressions,
     `/inventory-management` 5,795, `/adding-friends` 2,043 and
     `/quantum-travel` 1,001. Note these four are not the three pages named in
     the 10/29 decision above. URL Inspection (Dec 1) also shows Google ignores
     the keybinds cross-domain canonical: its googleCanonical is the dayone URL,
     not the SCH one.
   - **Decided 2027-01-01: hold all of these until about week 10 (17 March 2027).** On
     move day, repoint only the keybinds canonical. Then list the duplicates and choose
     per page between a cross-domain canonical and a redirect, with 10 weeks of
     post-move numbers to go by.
   - **Glossary (P0.8):** merged 2026-12-19.
     On move day, confirm `help.dayonecitizen.com/glossary` redirects to
     `https://dayonecitizen.com/glossary` (keep `?q=`; browsers carry
     `#term-…` across the redirect on their own). `starcitizenhelp.com/glossary`
     reaches it in 2 hops through the Vercel domain redirect; that's accepted
     (Doc's decision 1).
   - **Network body links to SCH**: point them straight at the new host so they
     don't ride a 301/308. Grep every site repo for `starcitizenhelp.com`. Bing
     already counts freeflyevent's 3 (P0.7). Other network sites' links count
     too, even if Bing hasn't seen them.
   - `cta-report.mjs`: treat both hostnames as one site in per-site rollups.
   - Network files that name `starcitizenhelp.com` (2026-12-01 count): dayone 7,
     freeflyevent 4, scripts 5, gsc-mcp-server 11, dashboard 2. These go in the
     pre-staged PRs (P0.17).
   - SCH repo: `.github/workflows/guide-drift.yml:76` (live-page URL),
     user-agent strings in `scripts/patch_notes.py:52` and
     `scripts/guide_drift.py:36`
8. **Docs:** STATUS.md network map, root CLAUDE.md table, SHARED_CONVENTIONS.md,
   SCH CLAUDE.md, README, and this runbook's execution log below.
9. **Reply to CIG** (if they triggered the move) with the new hostname and the
   date the old one started redirecting.

**Rollback (until about 9 January):**

1. Remove the two Vercel domain redirects (the old apex serves the site again; set
   `www` back to its redirect to the apex), unset `NEXT_PUBLIC_SITE_URL` in
   Production, and redeploy.
2. **If Change of Address has not been filed yet:** remove `help.dayonecitizen.com`
   from the Vercel project.
3. **If it has been filed:** 301 `help.dayonecitizen.com` back to
   `https://starcitizenhelp.com`, revert the keybinds canonical from the dayone
   move-day PR (`2-dayone`), and click **Cancel Move** in Change of Address on both
   `sc-domain:starcitizenhelp.com` and `https://www.starcitizenhelp.com/`.

Rollback is cleanest before Change of Address is filed (step 5 here, step 7 in the
desk's numbering), and not advised after about 9 January: once Google has processed
the move, reversing it costs more than waiting. `help.dayonecitizen.com` already sends
HSTS (`max-age=63072000`), so HTTPS must keep working there for the reverse redirect.

## Phase 2: aftercare

- Day 1–7: watch daily that the old URLs 301/308 correctly; run `npm run site-health`.
- Week 1: email commrelay.fr asking them to update their link to the new host
  (the only external editorial link, P0.7). Doc sends it; it's outward-facing.
- Weekly for 8 weeks, then at week 10 and month 6: **primary = average Google
  position of each fixed query group (A and B, judged separately)** in
  `sch-move-baseline.md`, plus total SCH clicks, old + new Search Console
  properties summed. Also track combined Google + Bing clicks,
  BWT AI citations and referral clicks. Secondary only: SCH clicks ÷
  (dayone + freeflyevent) clicks, since both controls move on their own in
  January. Expect a dip for weeks, not days.
- Run the canonical-hijack audit at week 2 and week 6. Move-time URLs that
  Google hasn't re-crawled yet are exactly the weak spot 747live exploits.
- Keep starcitizenhelp.com renewed and redirecting **for as long as the network
  runs** (SEO desk review 2026-12-01; was "at least 2–3 years"). Change of
  Address only associates the two sites for 180 days, and old AI citations
  need the 301/308s to keep resolving. Residual risk: the domain contains "Star
  Citizen"; if CIG asks, letting it lapse is the fallback.

**Judge against December, not IAE.** SCH's Google clicks fell after IAE, from 500–700 a
week to about 230 by 20 December (Search Console, read 2026-12-23), and Group A had
already slipped from 4.6 to 5.1. The November figures (2,070 and 2,094 clicks) would make a
clean move look like a loss. Compare with the "Before move" row, and look at clicks per week.

**Checkpoints for a 6 January move:** week 2 = 20 January, week 6 = 17 February, week 10 =
17 March, month 6 = 6 July 2027.

**Recovery expectations (plan each engine separately):**
- **Google** (clean 1:1, redirects live *before* Change of Address is filed):
  crawl shifts in 1–2 weeks, rankings fluctuate through weeks 3–8, most queries
  resettle in about 10 weeks, stubborn gaps close by 3–6 months. July's
  ~10 weeks is the planning figure for the messy case, not the ceiling.
- **Bing:** follows 301/308s but refreshes more slowly. Budget a few extra weeks.
  Run Site Move and submit the new host in BWT.
- **AI citations (the weak leg):** the ~13K fetches were tied to the old
  hostname, and ChatGPT/Perplexity/etc. have no Change of Address. Some follow
  the redirect and re-cite the new URL. Others keep quoting the old host until
  a fresh fetch replaces it. Expect a sharper drop than Google and a less
  predictable return, measured in months.

## Risks (moved here from the 2026-12-01 review packet)

| Risk | Likelihood / impact | Mitigation |
|---|---|---|
| AI-citation loss (about 13K fetches / 11.1K citations tied to the old hostname, Aug 2026) | High / medium | BWT sitemap + IndexNow (Site Move if Bing still has it); 301/308s for as long as the network runs; llms.txt on the new host with "Formerly at starcitizenhelp.com" |
| Ranking dip longer than ~10 weeks | Medium / medium | 1:1 paths, redirects verified before Change of Address, content frozen 2 weeks before |
| Monitoring blind spots: the GSC API token expires | Low / medium | P0.10 done 2026-12-01 (service account + OAuth app in production) |
| Canonical hijack (747live) on not-yet-recrawled URLs | Low–medium / high | Canonical header (P0.5) + hijack audits at weeks 2 and 6 |
| Redirect chains/loops (tranche-1 slugs, glossary, phase-out domains) | Low / medium | Vercel domain 301s straight to the new host; ~15 special cases take 2 hops (accepted); phase-out targets dayone only; GET-based checks (step 4) |
| Old domain still contains "Star Citizen" | Low / medium | Keep it redirecting; if CIG asks, letting it lapse is the fallback |
| Old domain lapses by accident | Low / severe | P0.3 hard blocker: GoDaddy auto-renew confirmed, multi-year |
| GitHub abuse detection on a burst of move-day pushes | Low / severe | P0.17: pre-staged PRs, one repo at a time |
| Contact email dead | Unknown / low | P0.9 before the move |
| Subdomain treated as a separate site (no authority from dayone) | Certain / low | Expected and accepted; the goal is to keep SCH's rankings |
| CIG contact before January | Low / medium | Break-glass: same runbook, one working day |

## Doc's to-do before move day

- [ ] GoDaddy: confirm that `starcitizenhelp.com` auto-renews with a working payment method, and extend it multi-year (P0.3, hard blocker).
- [ ] Bing Webmaster Tools: add and verify `help.dayonecitizen.com`, and see whether Site Move still exists (P0.16).
- [ ] List or change the off-site links you control: RSI org page, Spectrum, Discord, YouTube (P0.11). They can change after the move, because the old links redirect.
- [ ] 5 January: look at RSI's release schedule (P0.13).

## Execution log

_(empty — append here if this runbook is ever run)_
