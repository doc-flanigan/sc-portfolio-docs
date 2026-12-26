---
id: current-alpha-version-5-0-0
claim: "The current live Star Citizen build is Alpha 5.0, released December 18, 2026 as build 5.0.0-LIVE.13459838 and updated on December 19 (UTC) to build 5.0.0-LIVE.13468618; its release notes list Long Term Persistence as preserved, with new accounts starting on 20,000 aUEC."
status: verified
sources:
  - https://robertsspaceindustries.com/en/comm-link/Patch-Notes/21486-Star-Citizen-Alpha-50
  - https://status.robertsspaceindustries.com/issues/2026-12-19_live-deployment/index.html
lastVerified: 2026-12-22
usage:
  - starcitizenhelp.com /updates — current-patch header + 5.0 entry + RELEASE_FACTS FAQ + metadata (branch release-pass/alpha-5-0, HOLD until after the Jan 5, 2027 domain move)
  - starcitizenhelp.com /game-guides/star-citizen-redeem-codes, how-to-quantum-travel, how-to-call-your-ship, medical-gameplay, first-days, adding-friends-contacts — "current live patch is Alpha 5.0" version notes (same branch, same hold)
  - starcitizenhelp.com /updates — "What changed in Alpha 5.0" box (same branch, same hold)
  - starcitizenhelp.com /game-guides/keybinds — "What changed in the default controls: Alpha 5.0" (release-notes list; same branch, same hold)
  - dayonecitizen.com — LIVE_BUILD constant (src/data/live-build.ts) feeds the "latest update" lines on the pages below
  - dayonecitizen.com /day-one-citizen/next-wipe — next-wipe answer + "did 5.0 wipe" answer + metadata
  - dayonecitizen.com /day-one-citizen/buying-the-game — "20,000 aUEC as of Alpha 5.0" line
  - dayonecitizen.com /day-one-citizen/first-launch — "20,000 aUEC as of Alpha 5.0" line + version check note
  - dayonecitizen.com /de/lohnt-sich-star-citizen — current-version text + FAQ (German)
  - bestspacesim.com /star-citizen, /is-star-citizen-worth-it, /star-citizen-player-count, /is-star-citizen-a-scam — "current live build" copy
  - bestspacesim.com — /star-citizen-vs/<game> comparison pages; all bestspacesim mentions read the LIVE_BUILD constant (src/data/live-build.ts)
  - StarCitizenHelp-live/src/data/patch-status.ts — LIVE_VERSION (machine-owned; already '5.0')
---

Flipped 2026-12-22, four days after release (supersedes current-alpha-version-4-10-3, retained
as history because "did 4.10.3 wipe" answers still render). Release pass tracked in
StarCitizenHelp issue #122.

Build Information block in the LIVE notes (comm-link 21486, read 2026-12-22 by rendering the page
with headless Chrome `--dump-dom`; the article body sits in `data-rsi-component-props` JSON):
header "Star Citizen Alpha 5.0 LIVE", date "December 18th, 2026", subtitle "New Horizons",
launcher `VERSION 5.0.0-LIVE.13459838`, "Long Term Persistence: LTP Preserved",
"Starting aUEC: 20,000". The explicit LTP line exists, so "the release notes list LTP as
preserved" is a fair paraphrase. The notes never use the word "wipe" — do not write "the notes
say no wipe", and this claim deliberately drops the "(no wipe)" parenthetical the 4.10.x claims
carried.

Headline content: Genesis planet tech (Planet Tech V5), new planet Nyx I, Starchitect points of
interest, Career Boards and Personal Contracts, Population Manager, ship weapon time-to-kill
rebalance, five new ships/vehicles (Origin M60, MISC Raptor, MISC Pelican, Greycat MFC, Anvil HM6
Auxilia), inventory volume rework (armor fits in backpacks), VR Theater Mode, "over a hundred and
twenty crashes, hangs, fatal errors and data faults" fixed.

Controls note: "Operator mode toggles for mining, salvage, refueling, scanning, quantum, missiles,
guns and flight now activate when you release the key rather than when you press it." The
quantum-travel-sequence claim no longer says "In current Star Citizen (Alpha 4.10)": it now says
the steps were last checked in Alpha 4.10.2 and that the 5.0 notes list no change to them beyond
that release-to-trigger change (follow-up, 2026-12-22). The B-hold timing still needs a check in
a 5.0 build before that claim can be pinned to 5.0.

Later build (read 2026-12-26): the RSI status page says "Star Citizen Alpha 5.0.0-live.13468618 was
deployed without downtime at 0100 UTC" on 2026-12-19. 13459838 remains the build named in the
release notes, so "released as build 13459838" copy stays accurate.

Next in PTU: not checked. Version-dependent — on the next release, re-check the LIVE notes,
flip this claim, update every usage page above, and end with sync-claims + gen-sources + deploy.
