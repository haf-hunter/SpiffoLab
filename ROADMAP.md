# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!IMPORTANT]
> **MAJOR ANNOUNCEMENT — BUILD 42.23 MOD COMPATIBILITY SCANNER & 1-CLICK SAFE MOD UPGRADE INCOMING**  
> Project Zomboid **Build 42.23** (`42.23.0-RC1` and the upcoming `42.23` Stable update) introduces a mandatory new **`ModStorage`** file-saving architecture alongside stricter **Mod-ID validation rules**. As a result, many existing Build 42 mods that still rely on legacy file reads/writes or non-standard Mod-IDs (spaces, brackets, or special characters) can lose saved mod settings or fail to work properly until updated.  
> **You can already test `42.23.0-RC1` safely today using SpiffoLab CC `v2.14.1`** (live `Pre-Release` downloader + isolated `-cachedir` Pre-Release profiles — zero risk to your `42.22.2` saves).  
> **Next up, we are bringing full Build 42.23 Mod-Compatibility Protection straight into the Profile Manager!**

## UPCOMING FLAGSHIP FEATURE: Build 42.23 Mod Compatibility Scanner & 1-Click Safe Mod Upgrade

SpiffoLab CC will automatically analyze every mod in your profile before you launch Build 42.23 and give you a clear **3-Stage Build 42.23 Readiness Traffic Light**:

1. **Green — `42.23-Ready`:**  
   Valid Mod-ID and already compatible with Build 42.23 rules (or uses no legacy file I/O) — ready to play immediately.
2. **Yellow — `1-Click Safe Upgrade Available`:**  
   Valid Mod-ID, but the mod still uses classic file I/O (`getFileReader` / `getFileWriter`). For standard cases, SpiffoLab CC will offer a **100% non-destructive, 1-Click Compatibility Patch** (plus a batch **"Upgrade All Safe Mods"** action):
   - **Steam Workshop Files Stay Untouched:** Patches run strictly inside your isolated local profile / Central Mod-Store copy.
   - **Automatic Rollback Snapshot:** Every patched mod gets a full pre-patch snapshot so you can revert in 1 click anytime.
   - **Dual-Build Safe Overlay:** Keeps your mod working on both `42.22` and `42.23` without breaking older profiles.
   - **Optional Settings Migration:** Automatically carries over existing saved mod configs into Build 42.23's new `ModStorage` folder while keeping originals safely backed up.
   - **Smart Author-Update Alerts:** Patched mods are clearly marked with a `42.23-Patch` badge, and SpiffoLab notifies you the moment the original mod author releases an official `42.23` update on Steam Workshop.
3. **Red — `Author Update Required`:**  
   Mods with invalid Mod-IDs (spaces, brackets like `[B42]`, or restricted special characters) or complex shared-file patterns cannot be safely auto-renamed without breaking savegames and mod dependencies. SpiffoLab will pinpoint the exact issue and give you a ready-to-copy report plus a 1-click **Open in Workshop** link so you can alert the mod author right away.

---

## Planned & In Progress

### 1. Build 42.23 Mod Compatibility Scanner, `ModStorage` Verification & 1-Click Mod Upgrade (Top Priority)
- **Live `42.23.0-RC1` Engine Verification:** Verify exact `ModStorage` behavior, companion telemetry compatibility, and profile template copying directly against the `42.23.0-RC1` game build.
- **Pre-Flight Readiness Traffic Light (`Green` / `Yellow` / `Red`):** Instant Mod-ID and Lua file-I/O scan across all mods in your profile plus clear log-analyzer diagnostics for Build 42.23 startup warnings.
- **1-Click Safe Compatibility Upgrade & Batch Patching:** Reversible local compatibility overlays with automatic pre-patch snapshots, optional settings migration, and automatic replacement prompts when official author updates arrive.

### 2. Website Refresh (`spiffolab.com`)
- Update `spiffolab.com` feature sections and screenshots gallery to reflect the latest profile manager, Central Mod-Store, `PZ_Optimization` overlays, and Workshop Discover experience.

### 3. Enhanced In-Game Crash Protection & Reporting
- Deeper integration with ZombieBuddy crash protection so prevented in-game crashes are surfaced clearly in the Live Log and Diagnostic Report.

### 4. Smarter Diagnostic Reports & Share Profiles
- Redesign the `REPORT` view and exported reports into a crisp summary with expandable detail sections instead of one long wall of data, merging related insights (benchmark, bottleneck cause, engine advice, and mod impact) into cleaner visual cards.
- Add purpose-built share profiles — such as a compact **Forum / Performance Comparison** view and a focused **Mod Developer / Bug Report** bundle covering selected mods, interactions, and crash traces.

---

## Recently Completed

- **v2.14.1 — Live `Pre-Release` Channel (`42.23.0-RC1` Ready) & Smarter Profile Wizard:** Added a dedicated `Pre-Release` section at the top of the Game Build Manager with live Steam update checks and direct branch downloads without manual manifest IDs, fixed active Pre-Release version detection (no longer reverting to `42.22.2`), redesigned the Profile Wizard into a **Target Build & Java -> Profile Basics & Mods -> Tuning & Finish** flow with local Pre-Release support and clean `Vanilla` / performance-preset isolation, removed redundant step prefixes in Help Center tutorials, and added 3 fresh step-by-step Profile Wizard screenshots across all 4 languages.
- **v2.14.0 — Workshop Discover, Live Search, 1-Click Install, Smart Links & `pzopt` Updates:** All discover tabs (`For You`, `Popular`, `Newest`) hide already-installed mods automatically and backfill new picks, live full-Workshop search (`B42` / `All Builds`) with automatic 2/3 width swap, inline details & changelogs, 1-click central Mod-Store install with immediate active-profile activation, smart **Open in Workshop** links (Steam client when running, browser fallback) with clickable Workshop IDs across the UI, 1-click `PZ_Optimization` overlay updates in `TUNING`, automatic 18-tip "Did You Know?" carousel on `START`, instant snapshot deletion, and Tutorial 10 with fresh screenshots across all 4 languages.
- **v2.13.0 — Central Mod-Store, Storage & Windows Uninstall Wizard & UX Polish:** Central single-instance Mod-Store using 0-byte NTFS junctions across profiles, Storage & Windows Uninstall Cleanup Wizard with exact folder sizes and safe junction materialization, redesigned Profile Manager header and top-right mod sizes with `Store` badges, non-blocking batch updates with cancel and close guard, and expanded 4-language Help Center tutorials with updated screenshots.
- **v2.12.1 — Direct Workshop Updates, In-Game Mod Priority & Atomic Mod-Root Architecture:** Direct Steam Workshop fallback downloads when the local Steam cache is stale or locked, automatic `-modfolders mods,steam,workshop` priority for modern builds on direct launch so frozen and updated profile mods always load before older Workshop cache copies, unified atomic Mod-Root handling with self-healing for nested `common` and multi-version Build 42 mods, reliable startup scan counts, and honest on-disk version display.

- **v2.12.0 — Per-Profile `PZ_Optimization` (`pzopt`) Overlays & Verified Release Browser:** Lightweight per-profile optimizer snapshots (`Vanilla` <-> `pzopt`) with automatic original file backups, isolated AOT caches, clean cross-build switching without leftovers, built-in `xD3I/PZ_Optimization` GitHub release browser with a 5-step security check (no external script execution), Launcher header quick-jump highlights, dedicated Help Center tutorial, and refreshed screenshots.

- **v2.11.0 — Profile Manager Overhaul, Smart Mod Links & Metric Gradients:** Cleaner **Profile Manager** with prominent **+ New Profile**, collapsible Workshop mod packages, single-card accordion view, hard conflict activation lock, color-coded clickable dependency/conflict links, instant mod refresh on profile switch, silent pre-launch Java cleanup, full JVM tuning & external optimizer opt-out right inside the Profile Wizard, and customizable **2-color (`Low` -> `High`) Live-Metrics chart gradients** in the Custom Theme Studio.

- **v2.10.0 – v2.10.2 — Make Your Own Lab:** Full **Custom Theme Studio** inside `Settings -> General` with **5 independent color layers** (Background, Main Panels, Sub-Areas & Fields, Accent, Text), toggleable **Color Presets** (4+4 dark/light swatches) vs. interactive **HSV Color Wheel** + brightness slider, custom `#RRGGBB` hex inputs, live WCAG contrast checks, saveable custom themes, curated fonts, free **`80%–150%` scaling** (`5%` steps), 5-layer live preview, matching Windows 11 window chrome, responsive compact header dropdown, active accent borders on Help/Settings, collapsible Live Log sidebar (`Mod Rank` & `Lag Spikes`), **`MOD-RADAR`** rename, central CSS tokens synced across all views and exported HTML reports, plus **`v2.10.1`** 4-zone responsive Live Log toolbar (16:9 & 9:16), centered count badges, scale-stable thumbnails/metrics layout, Start-tab update badge fix, live metric card borders, and updated Help Center screenshots, and critical `v2.10.2` Build 42 version detection hotfix.

- **v2.9.0:** All-new **`START` Tab** command center left of `LAUNCHER` with grunge-smoke hero banner, **Continue Last Run** across isolated profiles with 50/50 30s benchmark hardfacts linked to `REPORT` and direct total mod-updates jump into Mod Manager, 8 Quick Actions, 12 curated tips with screenshots, anonymous live Project Zomboid Steam News & Wiki patch notes fetcher, configurable default startup tab & live news toggle, plus refreshed Help Center guides and screenshots across all 4 languages.

For older milestones (`v1.0.2 – v2.8.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
