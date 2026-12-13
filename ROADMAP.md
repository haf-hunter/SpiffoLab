# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v2.18.4` — LIVE `PRE-RELEASE` (`42.23.0-RC4`) DOWNLOADS, `renamedFromId` SUPPORT & `MOD-RADAR` TOOLBAR POLISH**  
> Download the latest Steam `pre-release` build (`42.23.0-RC4`+) anytime alongside existing local RC snapshots, pick `Pre-Release (Live)` directly in the Profile Wizard, keep existing mod data intact with `renamedFromId=` and `ModStorage` RC4 compatibility, and enjoy consistent `Clear` placement in `MOD-RADAR`.

---

## Planned & In Progress

### 1. Build `42.23` Stable Readiness & Build `41` Preservation
- Finalize Build `42.23.0 Stable` readiness once released on Steam (building on `v2.18.4`'s `42.23.0-RC4` `ModStorage` and `renamedFromId` verification), add `42.23.0 Stable` to the Game Build Manager alongside verified `Build 41 (41.78.21)` & `42.22.2` archives, and publish step-by-step Steam Guides for keeping Build 41 / `42.22.2` saves alive and starting smoothly into `42.23`.

### 2. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 3. Smaller Incremental In-App Updates
- Streamline future in-app updates so regular releases only transfer changed files (~3–15 MB) instead of the full desktop runtime bundle.

---

## Recently Completed (Last 3 Milestones)

- **v2.18.4 — Live `Pre-Release` (`RC4`) Downloads, `42.23.0-RC4` / `renamedFromId` Support & `MOD-RADAR` Polish:** Decoupled the pinned **Pre-Release** Live card from older local RC snapshots so new RCs can always be pulled right away, surfaced `Pre-Release (Live)` directly in the Profile Wizard, updated the Build `42.23` patcher/scanner for `42.23.0-RC4` (`listFilesInZomboidLuaDirectory(dir)` forwarding and `renamedFromId=` in Expert Mod-ID repair and author reports; `TelemetrieClient v2.1.10` verified compatible), and aligned **`Clear`** left of **`INFO`** in `MOD-RADAR`.

- **v2.18.3 — Mod Update Dismiss, `New (N)` Quick Filter & Cleaner Launcher Bar:** Added timestamp-based mod update dismissing across mod cards and `Updates & Versions` (excluding skipped packages until a strictly newer Workshop release arrives, with 1-click restore inside the active `Updates` filter), introduced a package-grouped `New (N)` filter with 7-day expiry and automatic clearing on mod interaction, moved `Refresh` / `Update All` beside updates and `Report` beside `Last scan`, and removed duplicate right-hand `NEW`/`TODAY` mod card badges.

- **v2.18.2 — Reliable `pzopt` Profile Switching, Maximized Startup & Instant Theme Launch:** Persisted `No Profile` build state consistently, resolved `pzopt` target builds automatically on profile switches with clean Vanilla fallback and atomic abort on failed build restores (fully localized across `EN / DE / ES / PT`), defaulted startup to maximized (`1360x860` restore) with a scrollable, non-clipping `START` view, eliminated the default-theme flash by preloading custom themes, fonts, and language before window creation, and moved heavy WebView2 panels to lazy on-demand initialization.

For older milestones (`v1.0.2 – v2.18.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
