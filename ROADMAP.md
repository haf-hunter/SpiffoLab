# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.0.0` — `.NET 10` PLATFORM, LIGHTWEIGHT DELTA UPDATES, OFFICIAL BUILD `42.23.0 STABLE` & COMIC-SPIFFO REFRESH**  
> Upgrade seamlessly in one click, install fresh with automatic First-Run Update Bootstrap, download official Project Zomboid `42.23.0 Stable` alongside verified `41.78.21` & `42.22.2` archives (`25` builds total), and receive ~3–5 MB delta updates (`.sld`) on future releases.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. Modder & Developer Convenience
- Automatic 0-byte Workshop upload folder sharing (`Workshop`) inside isolated `-cachedir` profiles so mod creators can test and publish directly from any isolated profile without duplicating files.

---

## Recently Completed (Last 3 Milestones)

- **v3.0.0 — `.NET 10` Platform, Lightweight Delta Updates, Official Build `42.23.0 Stable` & Comic-Spiffo Refresh (`3856297291`):** Upgraded SpiffoLab CC to `.NET 10 LTS` with a new `v3.0.0` Universal Installer (automatic First-Run Update Bootstrap, `~79.7 MB`) and `.sld` delta updates (~3–5 MB for future releases), added official Project Zomboid `42.23.0 Stable` alongside verified `41.78.21` and `42.22.2` builds (`25` builds total), and refreshed the Companion Mod artwork and Help Center links for Steam Workshop `3856297291`.

- **v2.18.4 — Live `Pre-Release` (`RC4`) Downloads, `42.23.0-RC4` / `renamedFromId` Support & `MOD-RADAR` Polish:** Decoupled the pinned **Pre-Release** Live card from older local RC snapshots so new RCs can always be pulled right away, surfaced `Pre-Release (Live)` directly in the Profile Wizard, updated the Build `42.23` patcher/scanner for `42.23.0-RC4` (`listFilesInZomboidLuaDirectory(dir)` forwarding and `renamedFromId=` in Expert Mod-ID repair and author reports; `TelemetrieClient v2.1.10` verified compatible), and aligned **`Clear`** left of **`INFO`** in `MOD-RADAR`.

- **v2.18.3 — Mod Update Dismiss, `New (N)` Quick Filter & Cleaner Launcher Bar:** Added timestamp-based mod update dismissing across mod cards and `Updates & Versions` (excluding skipped packages until a strictly newer Workshop release arrives, with 1-click restore inside the active `Updates` filter), introduced a package-grouped `New (N)` filter with 7-day expiry and automatic clearing on mod interaction, moved `Refresh` / `Update All` beside updates and `Report` beside `Last scan`, and removed duplicate right-hand `NEW`/`TODAY` mod card badges.

For older milestones (`v1.0.2 – v2.18.2`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
