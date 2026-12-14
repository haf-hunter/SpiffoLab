# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.0.1` — REVERSE PRE-FLIGHT (`<= 42.22`), 1-CLICK `42.22` COMPAT PATCH, DOWNGRADE SAFEGUARDS & `BUILD & PRE-FLIGHT` GUIDE**  
> Safely switch back to `42.22.2` or `41.78.21` with save-protection warnings, scan mods specifically for `<= 42.22` with a reversible 1-click compat patch (`Pre-42.22-Compat`), explore the new `Build & Pre-Flight` mini-tour, and lock in the clean base anchor for ~3–5 MB `.sld` delta updates from `v3.0.2+`.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. Modder & Developer Convenience
- Automatic 0-byte Workshop upload folder sharing (`Workshop`) inside isolated `-cachedir` profiles so mod creators can test and publish directly from any isolated profile without duplicating files.

---

## Recently Completed (Last 3 Milestones)

- **v3.0.1 — Reverse Pre-Flight Check (`<= 42.22`), 1-Click `42.22` Compat Patch, Downgrade Safeguards & `Build & Pre-Flight` Guide:** Added bidirectional `<= 42.22` compatibility scanning (ignoring `42.23/` subfolders, flagging hard limits red, warning only on broken `renamedFromId` chains, and offering a reversible 1-click `42.22` compat patch isolated per profile), build-downgrade save warnings in **Game Builds**, an expanded Spotlight Guide + 3-step `Build & Pre-Flight` mini-tour with refreshed 4-language Help Center docs and screenshots, and the clean base anchor for ~3–5 MB `.sld` delta updates from `v3.0.2+`.

- **v3.0.0 — `.NET 10` Platform, Lightweight Delta Updates, Official Build `42.23.0 Stable` & Comic-Spiffo Refresh (`3856297291`):** Upgraded SpiffoLab CC to `.NET 10 LTS` with a new `v3.0.0` Universal Installer (automatic First-Run Update Bootstrap, `~79.7 MB`) and `.sld` delta updates (~3–5 MB for future releases), added official Project Zomboid `42.23.0 Stable` alongside verified `41.78.21` and `42.22.2` builds (`25` builds total), and refreshed the Companion Mod artwork and Help Center links for Steam Workshop `3856297291`.

- **v2.18.4 — Live `Pre-Release` (`RC4`) Downloads, `42.23.0-RC4` / `renamedFromId` Support & `MOD-RADAR` Polish:** Decoupled the pinned **Pre-Release** Live card from older local RC snapshots so new RCs can always be pulled right away, surfaced `Pre-Release (Live)` directly in the Profile Wizard, updated the Build `42.23` patcher/scanner for `42.23.0-RC4` (`listFilesInZomboidLuaDirectory(dir)` forwarding and `renamedFromId=` in Expert Mod-ID repair and author reports; `TelemetrieClient v2.1.10` verified compatible), and aligned **`Clear`** left of **`INFO`** in `MOD-RADAR`.

For older milestones (`v1.0.2 – v2.18.3`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
