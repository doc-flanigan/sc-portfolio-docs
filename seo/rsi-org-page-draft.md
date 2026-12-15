# RSI Organization page — draft copy (DAYONECTZN)

Draft 2026-10-20. Paste-ready copy for an RSI org at
`robertsspaceindustries.com/orgs/DAYONECTZN`. Doc creates the org in the browser;
nothing here is live.

**Before creating:** the tag (Spectrum ID) is permanent — up to ten uppercase
letters/numbers, can't be changed even if the org is renamed. DAYONECTZN was free
on 2026-10-20. The name can be changed any time.

**Formatting:** RSI org text uses Textile markup (RSI's output wraps all-caps
words in `<span class="caps">`, which is Textile's signature). Syntax used below:
`h2. Heading`, `*bold*`, `"link text":https://url`, `* list item`. If the editor
shows a formatting toolbar, use it instead and check the preview.

**Links:** one Free Fly link to freeflyevent.com; the code links to RSI's enlist
URL (required for the code to apply); every other link goes to dayonecitizen.com.
Ten links in total, most of them in the FAQ.

---

## Settings

| Field | Value |
|---|---|
| Name | `Day One Citizen`. **Live 2026-10-20** at robertsspaceindustries.com/orgs/DAYONECTZN. RSI refused the longer versions, with a colon and with a dash (50–51 characters). |
| Spectrum ID (tag) | `DAYONECTZN` |
| Archetype | Organization |
| Language | English |
| Commitment | Casual |
| Roleplay | No |
| Primary focus | Social |
| Secondary focus | Exploration |
| Recruiting | Yes (open) |
| Exclusive | No — members keep their main org |

---

## Images (upload in the org editor)

All of these are in `dayonecitizen-main/assets/brand/` (manual-upload assets, not served by the site).

| Slot | File | Size | Notes |
|---|---|---|---|
| Logo | `rsi-org-logo.png` | 512×512 | The DOC mark on navy (same as the site icon and Discord icon). RSI shows it at 175×175, overlapping the banner's lower-left. |
| Banner | `rsi-org-banner@2x.png` (or `rsi-org-banner.png`, 1140×380) | 2280×760, 3:1 | The homepage hero (Bengal carrier) with "DAY ONE CITIZEN" and "New player help · Plain English · No jargon" top-right. The lower-left is left clear for the logo. |
| Background (if the editor offers one) | `rsi-org-background.jpg` | 1366×768 | The same hero; RSI blurs it behind the page. |
| Cover | `rsi-org-cover@2x.png` (or `rsi-org-cover.png`, 1140×640) | 2280×1280 | Shown full width below the tabs. "New to Star Citizen? Six steps from curious to flying": the homepage's six-step path (`HOME_PATH_SLUGS` in `src/data/day-one-steps.ts`). Re-render it if those steps change. |
| Icon | `rsi-org-icon-d-24.png` (recommended) or `rsi-org-icon-doc-24.png` | 24×24 | A gold D with an underline on navy. The three-letter DOC blurs at 24 px. |

The tabs can't show our own images (org-page images are RSI-hosted), so the branding is these three files plus the gold-and-navy wording.

---

## Intro (the box at the top of the page)

RSI caps the intro at **300 characters, markup included**. This version is 293, and any date fits. The code links to dayone's `/referral-code` rather than RSI's enlist page: it's shorter, and RSI's enlist bounces signed-in players (most org-page visitors) to its homepage (dayone's CTA destination rule).

```
New to Star Citizen? An unofficial fan org for brand-new players, from the Day One Citizen guide.

Referral code *"STAR-GCQJ-N6NC":https://dayonecitizen.com/referral-code* gives a new account 50,000 UEC (in-game currency). Enter it at signup or within 24 hours.

Code checked [MONTH DAY, YEAR].
```

---

## History tab

```
h2. What this org is

Day One Citizen is a plain-English guide for people who have never played Star Citizen. This org is its home on the official game site.

It's for players in their first days and weeks. Ask anything, however basic. Veterans who like helping new players are welcome too.

h2. A first stop, not a forever home

Think of this org as an on-ramp. Join on day one, learn the basics, and find out what kind of player you want to be.

Star Citizen has thousands of player orgs. Some focus on mining, some on cargo, combat, exploration or rescue work. Once you're up to speed, you're free to join any of them. Membership here isn't exclusive, so you never have to leave to join another org.

Plenty of players stay on after they find their feet. The best way to give back is to help the next new player through their first day, the way someone helped you.

h2. Where to start

The "Day One Citizen guide":https://dayonecitizen.com/day-one-citizen goes step by step. It covers making an account, choosing a game package, installing, and your first day in the game.
```

---

## Manifesto tab (FAQ)

```
h2. New player questions

h3. How do I start playing Star Citizen?

Create a free account on the game's official site, then buy a game package to play. The "step-by-step guide":https://dayonecitizen.com/day-one-citizen walks you through each part.

h3. What is the Star Citizen referral code?

A referral code is a code from an existing player that you enter when you sign up. This org's code is STAR-GCQJ-N6NC. It gives your new account 50,000 UEC, the in-game currency.

h3. Do I have to buy anything to get the bonus?

No. The 50,000 UEC is added when you create the account with the code. You do need a game package to actually play and spend it.

h3. I forgot the code when I signed up. Is it too late?

You have 24 hours after creating your account to add it yourself in your account settings. After that, it can't be added.

h3. Which game package should I buy?

There's only one now: the First Flight Pack. It includes the game and the Aurora Mk II, a small all-round starter ship. You also get thirty days of loaner access to three more starter ships: the Drake Golem for mining, the MISC Fortune for salvage, and the Crusader Intrepid for cargo hauling. "What's in the pack":https://dayonecitizen.com/day-one-citizen/starter-package.

h3. Can I try Star Citizen for free first?

Yes, during a Free Fly event. These are limited windows when anyone with an account can play without buying. "Next Free Fly dates":https://freeflyevent.com/next-free-fly.

h3. Do I have to spend real money on ships?

No. Every new account starts with a ship from its game package. You can buy more ships in the game with money you earn by playing. "How ships work":https://dayonecitizen.com/day-one-citizen/ships-real-money.

h3. Will it run on my PC?

Star Citizen is PC only and needs a fairly strong computer. Check the "system requirements":https://dayonecitizen.com/day-one-citizen/system-specs before you buy.
```

---

## Charter tab

```
h2. How this org works

* Be kind to new players. Every question is a fair question.
* Stay as long as you like. When you're ready, join any other org too. You don't have to leave this one.
* No selling, trading real money, or account sharing. Those break the game's rules.
* Answers on Day One Citizen are checked against official game sources. "See the fact checks":https://dayonecitizen.com/fact-check.

h2. Disclosure

This is an unofficial fan organization. It is not affiliated with Cloud Imperium Games or Star Citizen®. Star Citizen® is a registered trademark of Cloud Imperium Rights LLC.

If you create a Star Citizen account using referral code STAR-GCQJ-N6NC, the org founder (Doc_Flanigan) receives an in-game bonus reward. You still receive your full 50,000 UEC bonus.
```

---

## After it's live (session work)

- dayone: add the org URL to the Organization JSON-LD `sameAs` in `src/app/layout.tsx` (now `[]`), plus the Discord invite.
- dayone: link the org from `/referral-code` and the footer ("Find us on RSI").
- Doc: put the org link in your RSI profile bio; invite the Discord; set Recruiting on.
- Monthly: update "Code checked …" in the intro when the `verify-referral` run passes.
