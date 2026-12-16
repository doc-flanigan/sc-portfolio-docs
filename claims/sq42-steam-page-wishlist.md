---
id: sq42-steam-page-wishlist
claim: "Squadron 42 has an official Steam store page (app 4045720, published by Roberts Space Industries, developed by Cloud Imperium Games) that went live on October 10, 2026; it can be wishlisted but not bought, lists a planned release date of June 30, 2027 (it showed Q2 2027 until December 16, 2026), Windows only, and notes support for linking a Roberts Space Industries account to a Steam account."
status: verified
sources:
  - https://robertsspaceindustries.com/en/comm-link/transmission/21374-This-Week-In-Star-Citizen
  - https://store.steampowered.com/app/4045720/
  - https://store.steampowered.com/api/appdetails?appids=4045720&cc=us&l=en
lastVerified: 2026-12-16
usage:
  - iheldtheline.com /steam — entire page (direct answer, wishlist, release window, requirements, account linking, FAQ)
  - iheldtheline.com /faq — "Will Squadron 42 be on Steam or consoles?" + "Where can I buy Squadron 42?"
  - iheldtheline.com /worth-buying — availability FAQ + body line
  - iheldtheline.com /release-date — "no Steam release" bullet replaced
  - iheldtheline.com /news — timeline entry dated 2026-10-10
  - dayonecitizen.com /day-one-citizen/is-star-citizen-on-steam — "Is Squadron 42 on Steam?" section + FAQ
  - dayonecitizen.com /de/star-citizen-auf-steam — German twin of the above
  - dayonecitizen.com /day-one-citizen/buying-the-game — storefront sentence qualifier
  - freeflyevent.com /is-star-citizen-free — Steam paragraph scoped to Star Citizen, with the Squadron 42 exception
  - bestspacesim.com /star-citizen-player-count — "not on Steam" qualifier
---

Verified 2026-10-11 directly against Steam (app page + storefront API, US and DE regions identical).
Steam data: `coming_soon: true`, release date text "Q2 2027" ("Planned Release Date: Q2 2027"); no
price, no pre-purchase, no demo; wishlist button present ("wishlist and get notified when it
becomes available"). Developers "Cloud Imperium Games Ltd" / "Cloud Imperium Games Texas LLC";
publishers "Roberts Space Industries International Ltd" / "Roberts Space Industries LLC"; legal
line "© 2012-2026 Cloud Imperium Rights LLC and Cloud Imperium Rights Ltd." — so this is CIG's
own listing, not a fan page. `ext_user_account_notice`: "Roberts Space Industries (Supports
Linking to Steam Account)". Website squadron42.com. Platforms: Windows only. Categories:
Single-player, Steam Achievements, Full controller support, DualShock/DualSense, Steam Cloud,
HDR, Family Sharing. Genres: Action, Adventure, Simulation. Languages: English full audio plus
French, Italian, German, Spanish (Spain + Latin America), Japanese, Korean, Portuguese-Brazil,
Simplified Chinese.

Go-live date: Steam's news feed for the app carries press coverage timestamped 2026-10-10 22:25
UTC and all press dates the page to Oct 10. Phrase as "went live on October 10, 2026" (the page
is the source of the fact; the date rests on first coverage) — never "CIG announced on Oct 10".

**CIG announcement: UNVERIFIED as of 2026-10-11.** No comm-link up to 21373 mentions Steam or a
wishlist; CIG's X/YouTube posts were not retrieved (press reports a new trailer accompanied the
page). Do not write "CIG announced"; write "Squadron 42's Steam page is live" and source Steam.
Flip this note when a comm-link or official video is found.

**Scope rule:** Star Citizen (the MMO) is still NOT on Steam — see sc-pc-only-rsi-launcher. Every
"is Star Citizen on Steam" page must now say: no for Star Citizen, yes (wishlist only) for
Squadron 42, the separate single-player game, and link iheldtheline.com/steam for details.
Q2 2027 on Steam matches the Aug 27 Letter from the Chairman (sq42-release-q2-2027); it is a
window label, not a date.

**2026-10-13:** CIG now references the Steam page officially. This Week in Star Citizen (21374, Oct 12)
says "enjoy the Squadron 42 Trailer, and Wishlist on Steam!". Sites may now say CIG points players to
the Steam page. The go-live date (Oct 10) still comes from Steam, and no CIG comm-link announces the launch itself.

**2026-12-16:** Steam's planned release changed from "Q2 2027" to an exact date. Storefront API now returns
`release_date: {coming_soon: true, date: "Jun 30, 2027"}`, still Windows only, no price, no pre-purchase. The
canonical claim text was updated the same day: say Steam lists June 30, 2027
(see sq42-release-date-2027-06-30). Everything else in the claim still holds.
