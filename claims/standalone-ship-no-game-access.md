---
id: standalone-ship-no-game-access
claim: "A standalone ship pledge does not include access to Star Citizen; a game package is required to play."
status: verified
sources:
  - https://robertsspaceindustries.com/en/pledge/Standalone-Ships/Pulse
lastVerified: 2026-12-03
usage:
  - dayonecitizen.com /referral-code#ship-is-not-the-game — "Buying a ship on its own does not let you play" warning (2026-12-03, 8f6eb63)
  - dayonecitizen.com /day-one-citizen/buying-the-game — "Can you play Star Citizen by buying just a ship?" FAQ + JSON-LD, and "Can you start with just a ship?" card
  - dayonecitizen.com /day-one-citizen/starter-package — "Standalone ship purchases do not include game access."
---

Verified 2026-12-03 by reading the live RSI store listing for the Pulse standalone ship in a
real browser (Chrome). The listing's "Includes" panel says, word for word: "This pledge does not
include access to Star Citizen. To play, a GAME PACKAGE is required." Search-engine summaries
show the same line on other standalone listings (ATLS, C1 Spirit, Nomad, X1); only Pulse was
read directly. RSI store pages are JS shells, so re-verify in a real browser or headless
--dump-dom, not a plain fetch.
