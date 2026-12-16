---
id: sq42-release-date-2027-06-30
claim: "On December 16, 2026 CIG announced June 30, 2027 as Squadron 42's release date, with an Official Release Date Trailer on the official Squadron 42 YouTube channel and the relaunched squadron42.com, which reads \"Squadron 42 available on June 30 2027\"; the Steam page lists the same date, Windows only."
status: verified
sources:
  - https://squadron42.com/en/
  - https://www.youtube.com/watch?v=D2PJzlonUYw
  - https://store.steampowered.com/app/4045720/Squadron_42/
  - https://store.steampowered.com/api/appdetails?appids=4045720&cc=us&l=en
  - https://robertsspaceindustries.com/en/comm-link/transmission/21488-This-Week-In-Star-Citizen
lastVerified: 2026-12-16
usage:
  - iheldtheline.com / — homepage countdown (src/data/release.ts date fields), titles, description, release-date card, in-page status line
  - iheldtheline.com /release-date — title, meta, direct answer, What We Know, newest STATEMENTS entry, FAQ
  - iheldtheline.com /playtest-event — status fact, "What CIG said comes next", FAQ
  - iheldtheline.com /steam — meta, release section, FAQ
  - iheldtheline.com /faq, /worth-buying, /sq42-vs-star-citizen, /cast/[slug], /i-held-the-line-trailer — release status lines
  - iheldtheline.com /42nd-squadron, /answer-the-call — "when is it coming out" FAQ + body line
  - iheldtheline.com /news — entry dated 2026-12-16 (slug squadron-42-release-date-announced)
  - iheldtheline.com /videos — Official Release Date Trailer entry
  - iheldtheline.com — footer line, sidebar Quick Facts, site description, /llms.txt
  - dayonecitizen.com /day-one-citizen/is-star-citizen-on-steam + /de/star-citizen-auf-steam — "Is Squadron 42 on Steam?" section + FAQ (dayone 1cae003, 2026-12-16)
  - dayonecitizen.com /glossary — Squadron 42 entry; /llms.txt Steam line (dayone 1cae003)
  - freeflyevent.com /is-star-citizen-free — Steam FAQ + body line (ffe c686200)
  - bestspacesim.com /is-star-citizen-a-scam — "will it ever be finished" FAQ + answer list (bss e6d82c1)
---

Verified 2026-12-16 (about 17:00 UTC), the day of the announcement, against three official CIG
surfaces:

- **squadron42.com/en/** (rendered with headless Chrome; plain curl loops on redirects): hero
  reads "SQUADRON 42 AVAILABLE ON June 30 2027", with "Wishlist now", "Official Release Date
  Trailer", "The 'Oath' Trailer", "Take your oath" and "June 30 2027" again above a Steam
  wishlist link. Also: "We're taking the celebration around the world with pop-up parties
  happening in the 42 days to launch. Dates, times and locations coming soon." (listed: England,
  Germany, France, Spain, California, Texas, Nevada, New York, China).
- **Official Squadron 42 YouTube channel** (UCU-xYE7KrmqarZ3Lqu2PK_w): "Squadron 42 | Official
  Release Date Trailer", video D2PJzlonUYw, published 2026-12-16 16:01 UTC, 30 seconds.
  Description: "Wishlist Squadron 42: squadron42.com". The video itself carries the date; the
  description does not.
- **Steam app 4045720** storefront API: `release_date: {coming_soon: true, date: "Jun 30,
  2027"}`, platforms Windows only, no price, not free. Steam had shown "Q2 2027" until now.

CIG pre-announced the drop: This Week in Star Citizen of December 14, 2026 (comm-link 21488)
lists "WEDNESDAY, DECEMBER 16, 2026 — Squadron 42 Intel Drop" and says "Wednesday brings new
Squadron 42 intel, as mentioned in the Community Gameplay Event video".

**No comm-link announces the date yet** (checked RSI comm-link index 2026-12-16; newest is
21488). Write "CIG announced the date on December 16, 2026 with its Official Release Date
Trailer and squadron42.com", not "in a comm-link" or "in a Letter from the Chairman". Add the
comm-link to sources if one appears.

**Wording rules**
- It is a launch ("available on") date, not a Beta, early-access or pre-order date.
- Platform: only Steam names one (Windows). squadron42.com names none. Do not claim consoles.
- No time of day or time zone was given. Do not invent a UTC launch time.
- No price and no pre-purchase on Steam. squadron42.com loads a pledge-store script, but no buy
  button was found in the rendered text; don't claim a new store offer.
- June 30, 2027 is the last day of the Q2 2027 window from the August 27, 2026 letter
  (sq42-release-q2-2027), so it falls inside that window and fulfils
  sq42-release-date-announcement-after-playtest (about two months after the playtest, not days).
