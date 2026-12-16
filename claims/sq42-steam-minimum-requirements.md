---
id: sq42-steam-minimum-requirements
claim: "Squadron 42's Steam page lists minimum requirements of Windows 11, a 64-bit 6-core CPU with AVX2 and FMA3 (Intel Core i5-10400 / AMD Ryzen 5 3600), 16 GB RAM, a Vulkan 1.3 graphics card with 8 GB VRAM (Nvidia GeForce 2060 Super / AMD Radeon RX 6600 / Intel Arc A770), DirectX 12, a broadband internet connection, and 200 GB of storage on an SSD; recommended specs are not yet listed."
status: verified
sources:
  - https://store.steampowered.com/app/4045720/
  - https://store.steampowered.com/api/appdetails?appids=4045720&cc=us&l=en
lastVerified: 2026-12-16
usage:
  - iheldtheline.com /steam — "System requirements on Steam" section
---

Verbatim minimum block (Steam API `pc_requirements.minimum`, 2026-10-11): "OS: Windows 11",
"Processor: Quad Core CPU - Intel: i7 (Sandy Bridge or later), AMD: Bulldozer or later",
"Memory: 16 GB RAM", "Graphics: DirectX 11.1 compatible Graphics Card with 8 GB VRAM",
"DirectX: Version 12", "Storage: 150 GB available space". The recommended block says only
"Requires a 64-bit processor and operating system" — do not invent recommended specs.

These are Squadron 42's requirements, not Star Citizen's. dayone's /system-specs page describes
Star Citizen; do not merge the two. Re-check when the Steam page is updated nearer release.

**2026-12-16: requirements raised.** Steam API `pc_requirements.minimum` now reads: "Requires a 64-bit
processor and operating system", "OS: Windows 11", "Processor: 64bit 6 core with AVX2 & FMA3 instruction
sets: Intel Core i5-10400 | AMD Ryzen 5 3600", "Memory: 16 GB RAM", "Graphics: Vulkan 1.3 compatible
Graphics Card, 8 GB VRAM available: Nvidia GeForce 2060 Super 8GB | AMD Radeon RX 6600 8GB | INTEL Arc
A770 8GB", "DirectX: Version 12", "Network: Broadband Internet connection", "Storage: 200 GB available
space", "Additional Notes: SSD Required". Recommended block still only says 64-bit. The Oct 11 block above is
history. The change happened some time between 2026-10-11 and 2026-12-16 (seen on the release-date day);
don't say it changed on Dec 16. "Broadband Internet connection" is what Steam lists; don't read it as
"always-online" unless CIG says so.
