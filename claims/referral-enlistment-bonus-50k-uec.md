---
id: referral-enlistment-bonus-50k-uec
claim: "New RSI accounts created with a referral code receive a 50,000 UEC enlistment bonus."
status: verified
sources:
  - https://robertsspaceindustries.com/en/referral-program
lastVerified: 2026-07-12
usage:
  - freeflyevent.com /event-guide, /is-star-citizen-free, /glossary, /next-free-fly — bonus copy + CTAs
  - dayonecitizen.com /glossary, /beyond-the-basics/redeem-codes — bonus copy (+ src/data/referral-bonus.ts); redeem-codes now titled around redeem/gift codes; its referral mentions link to /referral-code (retitled 2026-12-01)
  - dayonecitizen.com /referral-code — bold answer + "what you get" + FAQ + verification log (2026-07-11 live enlist-page check); hero "free account gets you the 50,000 UEC bonus" line, generator + referral-vs-redeem FAQs (2026-12-01)
  - dayonecitizen.com /referral-code — title ("+50K UEC"), H1 and answer block (2026-12-02); the old /referral-code/not-working page was folded into #not-working the same day
  - dayonecitizen.com / (six-step path) + "Do this now" box on /day-one-citizen/buying-the-game — via src/data/day-one-steps.ts (added 2026-10-02)
  - screferralbonus.com /promo-codes — code-type table + "the one that pays" section + FAQ
  - screferralreward.com / — core site premise (+ /get-the-code, HowItWorks, UecSpendGrid)
  - screferralreward.com /get-the-code — step 4 bonus copy + FAQ
  - o7meaning.com /faq — UEC + referral-code FAQ answers (corrected to canon 2026-07-18; previously stated the stale 5,000-at-signup / 50,000-after-pledge model)
  - screferralbonus.com / — core site premise (+ FAQ data files)
  - screferralbonus.com /how-to-use — step 5 + FAQ
  - screferralbonus.com /about-the-bonus — "always available" FAQ
  - starcitizenhelp.com /enlist — enlistment CTA (+ src/lib/referral-bonus.ts)
  - o7meaning.com /faq, /in-star-citizen — mention
  - bestspacesim.com /star-citizen-vs/[slug] — mention
  - bestspacesim.com /is-star-citizen-worth-it — enlistment bonus + referral code copy
  - iheldtheline.com /answer-the-call — "how do you answer the call today" FAQ + CTA (moved from 42ndsquadron.com 2026-10-01)
  - iheldtheline.com /42nd-squadron — bonus copy + CTA
  - pledgemeaning.com / — referral bonus section + FAQ (stale 5,000 figure fixed to canon 2026-07-12)
  - pledgemeaning.com /what-is-uec — "How to Get UEC" list + Live UEC card + FAQ + final CTA
  - pledgemeaning.com /what-is-lti, /what-is-ccu — final CTA copy
  - dayonecitizen.com /day-one-citizen/ships-real-money — earn-ships-in-game section
  - dayonecitizen.com /de/referral-code + /de/echtgeld-schiffe — Startguthaben copy (German)
  - starcitizenhelp.com /game-guides/referral-codes-explained — TL;DR, "what you get", stale-5,000 warning, FAQ + FAQPage JSON-LD
  - dayonecitizen.com /day-one-citizen/starter-package — "Buying during IAE or the Anniversary sale" section (#sale) + FAQ (added 2026-10-02)
  - dayonecitizen.com /day-one-citizen/buying-the-game, dayonecitizen.com /day-one-citizen/first-day, dayonecitizen.com /day-one-citizen/first-launch — referral bonus UEC counts toward starting aUEC (unlike a pack's bundled UEC) (2026-10-18)
---

Network-wide canon settled 2026-07-03 after SCH and freeflyevent contradicted each other.
Terminology (sc-fact-check watch list): this is the **enlistment bonus** (the new account's
credit) — distinct from **Referral Rewards** (the referrer's milestone perks) and from
time-limited **referral bonus promotions** (extra ship/vehicle, layered on top during
events; see event-defensecon-2956). Historical 5,000 figure is stale → flag it.

**Currency (aUEC vs UEC):** the RSI referral page denominates this bonus in **UEC**
(persistent United Earth Credits), NOT aUEC (the wipe-on-patch in-game balance). This is the
documented exception to the general "use aUEC for in-game earnings" rule. Network copy
standard is "50,000 UEC". sc-fact-check's watch list was reconciled to this on 2026-07-04
(it previously hardcoded a conflicting "50,000 aUEC" and would have flagged correct copy).
42ndsquadron.com was normalized from "aUEC" to "UEC" the same day.
