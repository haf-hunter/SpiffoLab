# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v2.18.3` — DISMISS MOD UPDATES, `NEW (N)` QUICK FILTER & CLEANER LAUNCHER BAR**  
> Skip individual Workshop mod updates cleanly until a newer release arrives, isolate newly installed mods (grouped cleanly by package) with one click via `New (N)`, and enjoy a cleaner Launcher header (`Refresh` beside updates, `Report` beside `Last scan`, zero duplicate `NEW` badges) in SpiffoLab CC `v2.18.3`.

---

## Planned & In Progress

### 1. Build `42.23` Stable Readiness & Build `41` Preservation
- Full verification of SpiffoLab's Build `42.23` `mod_storage` compatibility scanner, 1-click patcher, and `TelemetrieClient` against the final `42.23.0` (`RC3` / `RC4` / `Stable`) engine changes, native `renamedFromId` support (`42.23-RC2`) for seamless Mod-ID migration, adding `42.23.0 Stable` to the Game Build Manager alongside verified `Build 41 (41.78.21)` & `42.22.2` archives, plus dedicated Steam Guides for keeping Build 41 / `42.22.2` saves alive and starting smoothly into `42.23`.

### 2. `MOD-RADAR` Toolbar Polish
- Align the `Clear` button inside the embedded `MOD-RADAR` log view to the exact same position as in `LIVE LOG` (directly left of `INFO`) for consistent navigation.

### 3. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 4. Smaller Incremental In-App Updates
- Streamline future in-app updates so regular releases only transfer changed files (~3–15 MB) instead of the full desktop runtime bundle.

---

## Recently Completed (Last 3 Milestones)

- **v2.18.3 — Mod Update Dismiss, `New (N)` Quick Filter & Cleaner Launcher Bar:** Added timestamp-based mod update dismissing across mod cards and `Updates & Versions` (excluding skipped packages until a strictly newer Workshop release arrives, with 1-click restore inside the active `Updates` filter), introduced a package-grouped `New (N)` filter with 7-day expiry and automatic clearing on mod interaction, moved `Refresh` / `Update All` beside updates and `Report` beside `Last scan`, and removed duplicate right-hand `NEW`/`TODAY` mod card badges.

- **v2.18.2 — Reliable `pzopt` Profile Switching, Maximized Startup & Instant Theme Launch:** Persisted `No Profile` build state consistently, resolved `pzopt` target builds automatically on profile switches with clean Vanilla fallback and atomic abort on failed build restores (fully localized across `EN / DE / ES / PT`), defaulted startup to maximized (`1360x860` restore) with a scrollable, non-clipping `START` view, eliminated the default-theme flash by preloading custom themes, fonts, and language before window creation, and moved heavy WebView2 panels to lazy on-demand initialization.

- **v2.18.1 — Header Update Pill, Collision-Free Guide Updates & Streamlined In-Game Welcome (`TelemetrieClient v2.1.10`):** Added a clickable **`Update`** pill to the top header with live `%` / MB download progress and automatic retry on brief network timeouts, integrated live update checks into the interactive **Spotlight Guide** without colliding prompts (even if skipped early), refreshed the 4-language Help Center (`Onboarding`, `Settings`, `First-Time Setup`), and updated the in-game `TelemetrieClient` welcome dialog to open the 2-minute Steam Setup Guide inside the Steam Overlay across `EN / DE / ES / PT`.

For older milestones (`v1.0.2 – v2.18.0`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
