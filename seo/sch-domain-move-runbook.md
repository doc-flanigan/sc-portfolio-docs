# SCH Domain Move — Runbook

**Purpose:** move starcitizenhelp.com 1:1 to `help.dayonecitizen.com`, a
hostname that follows the fan-site domain rule.
**Status: SCHEDULED — early January 2027** (Doc's decision, 2026-10-02;
replaces the 2026-10-01 "contingency only" call). Keep starcitizenhelp.com
through IAE (late Nov–early Dec), then run Phase 1 on a weekday in the first
full week of January. Nothing visible changes before then.
**Break-glass still applies:** if CIG/RSI makes contact before January, run
this runbook within one working day on their clock instead.
**Move day: Tuesday 5 January 2027, fallback Wednesday 6 January** (SEO desk
review, 2026-12-01). On **30 December** check RSI's release schedule; if a patch
is due on 5 January, move on the 6th.
**Reviewed by the SEO desk (Grok) on 2026-12-01.** Its decisions are in the next
section and are folded into the steps below.

## SEO desk review decisions (2026-12-01)

1. **The Jan 1 phase-out redirects must not touch SCH.** highestfundedgame.com
   and o7meaning.com point at dayonecitizen.com URLs: o7meaning at dayone's
   glossary (it already 308s to `/glossary#term-o7`), highestfundedgame at
   **https://dayonecitizen.com/** (homepage; resolved in the follow-up below). No
   retiring domain may redirect to starcitizenhelp.com or help.dayonecitizen.com,
   so nothing chains through the move. Checked 2026-12-01: none does.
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
    `StarCitizenHelp-live`.
- [x] **P0.2 Make `next.config.ts` host redirects generic.** _(PR #62)_ Today: www → apex
  (`:10-11`) and `star-citizen-help.vercel.app` → apex (`:20-21`), both
  hardcoded. Prepare (but don't enable) a rule set keyed on SITE_URL. When
  SITE_URL is not starcitizenhelp.com, every `starcitizenhelp.com` /
  `www.starcitizenhelp.com` / vercel.app host 301s `/:path*` → `SITE_URL/:path*`.
- [ ] **P0.3 Renewal:** set starcitizenhelp.com to auto-renew, multi-year if
  the registrar allows it. The old domain carries the 301s, the backlinks, and
  `contact@starcitizenhelp.com` mail (`mailto:` in PrivacyPolicy, CookiePolicy,
  `views/Tools.tsx:632`). **Keep it renewed and redirecting for as long as the
  network runs** (SEO desk review 2026-12-01). Residual risk: the name itself
  contains "Star Citizen"; if CIG asks, letting it lapse is the fallback.
- [x] **P0.4 Check the Change of Address tool supports this move** (different
  registrable domain → subdomain). **Answer (Doc's review 2026-10-02, from
  Google's docs):** yes. The tool covers moves from one domain or subdomain to
  another, including hosts like `m.example.com`. It does **not** cover path
  moves (`/help/`), and it doesn't move subdomains *under the source* unless
  each is submitted too (SCH has none besides `www`, which already 301s).
  Re-confirm in GSC on move day. If GSC still refuses, the fallback is 301s +
  sitemaps + Request Indexing on the top 20 URLs.
- [ ] **P0.6 Fan-site notice + disclosure travel with the pages.** The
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
    showu.net, accountshark.net. Leave them alone. No disavow needed; the 301s
    carry them.
  - Takeaway: external link equity is negligible, so links are not a reason
    to delay or reshape the move. Re-export the list in the step 1 baseline.
- [ ] **P0.8 Retire SCH's glossary into dayone's** _(decided 2026-11-05, Doc:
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
- [ ] **P0.9 Contact email** _(added 2026-12-01)_. Replace
  `contact@starcitizenhelp.com` on SCH's privacy, cookie and tools pages with
  `doc@dayonecitizen.com`. Mail forwarding was never set up for this domain.
- [ ] **P0.10 Search Console service account** _(added 2026-12-01)_. Still
  ungranted. **Risk:** the API token keeps expiring (again on 2026-12-01), so
  without the service account, 10 weeks of recovery tracking depends on a
  manual sign-in about every 7 days.
- [ ] **P0.11 Off-site links Doc controls** _(added 2026-12-01)_. RSI org page,
  Spectrum posts, Discord, YouTube descriptions.
- [ ] **P0.12 Phase-out redirects avoid SCH** _(SEO desk review 2026-12-01)_.
  The Jan 1 phase-out (highestfundedgame, o7meaning and the rest) targets
  dayonecitizen.com URLs only, never starcitizenhelp.com or
  help.dayonecitizen.com. **Resolved 2026-12-01:** highestfundedgame →
  https://dayonecitizen.com/ (homepage).
- [ ] **P0.13 Dec 30 release check** _(SEO desk review 2026-12-01)_. Check
  RSI's release schedule; if a patch is due on 5 January, move on the 6th.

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
3. **Flip the env:** in Vercel Production, set
   `NEXT_PUBLIC_SITE_URL=https://help.dayonecitizen.com`. Enable the P0.2
   redirect rules. Redeploy production.
4. **Verify** with GET, not HEAD (HEAD hides headers):
   - `https://starcitizenhelp.com/<path>` and `www.` → **301/308 to the same
     path** on the new host, for `/`, `/tools`, `/game-guides/keybinds`,
     `/updates` and one migrated tranche-1 slug. That last one must chain
     straight to dayone, not loop.
   - New host: self-referencing canonical, og:url, JSON-LD urls, sitemap.xml,
     robots.txt, `/llms.txt` all on the new host.
   - IndexNow key file is served at the new host (GET the key URL on
     help.dayonecitizen.com and check the body).
   - **No old hostname hardcoded** in structured data (JSON-LD), Open Graph /
     Twitter image URLs, RSS feeds or llms.txt. Grep each test page's HTML and
     `/llms.txt` for `starcitizenhelp.com`; expect zero hits. SCH has no RSS feed
     today (checked 2026-12-01); if one is added before the move, include it.
   - Uptime/monitoring checks (`site-health`, `deep-diag`, any external monitor)
     and Vercel analytics point at the new host.
   - CTA click → row in the Sheet with `site=help.dayonecitizen.com`.
   - `npm run deep-diag` (after the script updates in step 7).
   - Footer on the new host: fan-site disclaimer, RSI link, and affiliate
     disclosure all visible (P0.6).
5. **Search engines** (SEO desk review 2026-12-01: Google Change of Address
   and Bing Site Move run **the same morning**, and **only after step 4's
   redirect checks pass with real page loads**):
   - GSC: add the URL-prefix property for the new host. Submit
     `/sitemap.xml`. **Change of Address** from `sc-domain:starcitizenhelp.com`
     → new property (or the P0.4 fallback). Request Indexing on the top 10
     pages.
   - BWT: add + verify the new host. Run the **Site Move** tool (old → new).
     Submit the sitemap.
   - IndexNow: ping every URL on the new host. Also ping the old URLs, so
     Bing re-crawls them and sees the 301s.
   - Keep the old GSC/BWT properties forever; that's where the 301s get
     monitored.
6. **AI-citation mitigation:** most AI assistants (ChatGPT search, Copilot)
   draw on Bing's index, so the BWT Site Move + IndexNow pings are the main
   lever. The 301s mean live fetches of old URLs still land on the right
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
   - `dashboard/data/sites.js`, `dashboard/index.html`, `commands.js`,
     `fetchers.js`
   - `dayonecitizen-main`: `/day-one-citizen/keybinds` has a cross-domain
     canonical to SCH's keybinds page (dayone PR #119). Repoint it to the
     new host.
   - **Same change, decided 2026-10-29:** give dayone
     `/beyond-the-basics/food-drink-survival`, `/ccu-chains` and
     `/ship-equipment` a cross-domain canonical straight to the matching
     `help.dayonecitizen.com/game-guides/…` page and drop them from the dayone
     sitemap (the keybinds pattern). They duplicate the SCH guides, and Google
     had never crawled them as of 10/29. Held until move day so the canonical
     doesn't need a second repoint. Keep them as pages (no 301) so dayone's
     Beyond the Basics flow still works for readers.
   - **Out of date as of 2026-12-01 (Grok audit; Search Console Nov 1–28):**
     Google now crawls and shows dayone's Beyond the Basics guides.
     `/beyond-the-basics/shops-directory` had 6,162 impressions,
     `/inventory-management` 5,795, `/adding-friends` 2,043 and
     `/quantum-travel` 1,001. Note these four are not the three pages named in
     the 10/29 decision above. URL Inspection (Dec 1) also shows Google ignores
     the keybinds cross-domain canonical: its googleCanonical is the dayone URL,
     not the SCH one.
   - **Decide before move day:** for each dayone guide that duplicates an SCH
     guide (the three above plus any of these four), choose a cross-domain
     canonical (Google may ignore it, as with keybinds) or a 301 to the
     `help.dayonecitizen.com` page (breaks dayone's Beyond the Basics flow for
     readers). List the duplicates first. This note does not change the move
     date or the plan.
   - **Glossary (P0.8):** the SCH glossary PR is already merged (target mid-December, decision 5). On move day, confirm redirects for both
     `starcitizenhelp.com/glossary` and `help.dayonecitizen.com/glossary`
     straight to `https://dayonecitizen.com/glossary` (keep `?q=`; browsers
     carry `#term-…` across the redirect on their own). Put that rule before the generic host redirect so the old
     URL doesn't chain through the new host.
   - **Network body links to SCH**: point them straight at the new host so they
     don't ride a 301. Grep every site repo for `starcitizenhelp.com`. Bing
     already counts freeflyevent's 3 (P0.7). Other network sites' links count
     too, even if Bing hasn't seen them.
   - `cta-report.mjs`: treat both hostnames as one site in per-site rollups.
   - SCH repo: `.github/workflows/guide-drift.yml:76` (live-page URL),
     user-agent strings in `scripts/patch_notes.py:52` and
     `scripts/guide_drift.py:36`
8. **Docs:** STATUS.md network map, root CLAUDE.md table, SHARED_CONVENTIONS.md,
   SCH CLAUDE.md, README, and this runbook's execution log below.
9. **Reply to CIG** (if they triggered the move) with the new hostname and the
   date the old one started redirecting.

**Rollback:** set the env var back, disable the P0.2 rules, and redeploy. Do
not roll back after day 3 or so: once Google has processed a Change of
Address, reversing it costs more than waiting.

## Phase 2: aftercare

- Day 1–7: watch daily that the old URLs 301 correctly; run `npm run site-health`.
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
  need the 301s to keep resolving. Residual risk: the domain contains "Star
  Citizen"; if CIG asks, letting it lapse is the fallback.

**Tracking risk:** the Search Console API token keeps expiring (again on
2026-12-01). Without the P0.10 service account, every weekly checkpoint needs
a manual sign-in, and a missed one leaves a gap in the 10-week record.

**Recovery expectations (plan each engine separately):**
- **Google** (clean 1:1, redirects live *before* Change of Address is filed):
  crawl shifts in 1–2 weeks, rankings fluctuate through weeks 3–8, most queries
  resettle in about 10 weeks, stubborn gaps close by 3–6 months. July's
  ~10 weeks is the planning figure for the messy case, not the ceiling.
- **Bing:** follows 301s but refreshes more slowly. Budget a few extra weeks.
  Run Site Move and submit the new host in BWT.
- **AI citations (the weak leg):** the ~13K fetches were tied to the old
  hostname, and ChatGPT/Perplexity/etc. have no Change of Address. Some follow
  the redirect and re-cite the new URL. Others keep quoting the old host until
  a fresh fetch replaces it. Expect a sharper drop than Google and a less
  predictable return, measured in months.

## Execution log

_(empty — append here if this runbook is ever run)_
