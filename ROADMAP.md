# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v2.15.0` — BUILD `42.23` MOD COMPATIBILITY SCANNER & 1-CLICK UPGRADE**  
> Full Project Zomboid **Build `42.23`** (`ModStorage` & Mod-ID) protection is now live in SpiffoLab CC `v2.15.0` — target-build gated in **Verification / Report**, integrated right into the **Profile Wizard**, and backed by automatic pre-patch rollback snapshots.

---

## Planned & In Progress

### 1. Smarter Diagnostic Reports & Share Profiles
- Redesign the `REPORT` view and exported reports into a crisp summary with expandable detail sections instead of one long wall of data, merging related insights (benchmark, bottleneck cause, engine advice, mod impact, Pre-Flight inspection findings, and Bytecode Integrity) into cleaner visual cards.
- Add purpose-built share profiles — such as a compact **Forum / Performance Comparison** view and a focused **Mod Developer / Bug Report** bundle covering selected mods, interactions, and crash traces.

---

## Recently Completed

- **v2.16.0 — Crash Shield, Mod Security Scanning & Plain-Language Risk Guide:** Deeper in-game crash protection (`ZBB`) with the clickable header traffic light, `ZBB-SCHUTZ` filters in both `LIVE LOG` and `MOD-RADAR`, static and runtime mod security scanning with plain-language risk explanations, cryptographic framework verification, persistent 1-click **Mark as reviewed** acknowledgements with automatic update change detection, **Open in Report** export bridge, and Help Center **Tutorial 12** across all 4 languages.

- **v2.15.2 — Live Drive / SSD Metrics, Isolated Mod-Radar Fix & Build 42 Depthmap Hardlinks:** Added real-time **Disk I/O (MB/s)** (active by default) and optional **SSD / Disk (% Active Time)** live metrics, fixed Mod-Radar mod attribution for isolated `-cachedir` profiles and the Central Mod-Store, and switched `media/depthmaps/` Store mods automatically to 0-byte NTFS file hardlinks with self-healing for existing profiles.

- **`spiffolab.com` Website Redesign:** Completely rebuilt `spiffolab.com` with auto-themes, live interactive sandbox, updated 2-tier tuning showcase, and Build `42.23` upgrade highlights.

- **v2.15.0 — Build `42.23` (`ModStorage`) Compatibility Traffic Light, Reversible 1-Click Mod Upgrade & Profile Wizard Auto-Patch:** Target-build-aware compatibility scanning (Green / Yellow / Red) directly inside **Verification / Report** (plus on-demand check for `42.21`/`42.22` profiles), reversible 1-click and batch `42.23/` compatibility overlays strictly isolated to the active profile with automatic **`Pre-42.23-Patch`** rollback snapshots, optional config migration into `mod_storage`, official author-update detection, ready-to-copy Workshop author notes (plus warned Expert ID repair), automated `42.23` pre-patching in the **Profile Wizard**, `TelemetrieClient v2.1.7` native `ModStorage` support, and **Tutorial 11** with 4 new screenshots across all 4 languages.

- **v2.14.1 — Live `Pre-Release` Channel (`42.23.0-RC1` Ready) & Smarter Profile Wizard:** Added a dedicated `Pre-Release` section at the top of the Game Build Manager with live Steam update checks and direct branch downloads without manual manifest IDs, fixed active Pre-Release version detection (no longer reverting to `42.22.2`), redesigned the Profile Wizard into a **Target Build & Java -> Profile Basics & Mods -> Tuning & Finish** flow with local Pre-Release support and clean `Vanilla` / performance-preset isolation, removed redundant step prefixes in Help Center tutorials, and added 3 fresh step-by-step Profile Wizard screenshots across all 4 languages.
- **v2.14.0 — Workshop Discover, Live Search, 1-Click Install, Smart Links & `pzopt` Updates:** All discover tabs (`For You`, `Popular`, `Newest`) hide already-installed mods automatically and backfill new picks, live full-Workshop search (`B42` / `All Builds`) with automatic 2/3 width swap, inline details & changelogs, 1-click central Mod-Store install with immediate active-profile activation, smart **Open in Workshop** links (Steam client when running, browser fallback) with clickable Workshop IDs across the UI, 1-click `PZ_Optimization` overlay updates in `TUNING`, automatic 18-tip "Did You Know?" carousel on `START`, instant snapshot deletion, and Tutorial 10 with fresh screenshots across all 4 languages.
- **v2.13.0 — Central Mod-Store, Storage & Windows Uninstall Wizard & UX Polish:** Central single-instance Mod-Store using 0-byte NTFS junctions across profiles, Storage & Windows Uninstall Cleanup Wizard with exact folder sizes and safe junction materialization, redesigned Profile Manager header and top-right mod sizes with `Store` badges, non-blocking batch updates with cancel and close guard, and expanded 4-language Help Center tutorials with updated screenshots.
- **v2.12.1 — Direct Workshop Updates, In-Game Mod Priority & Atomic Mod-Root Architecture:** Direct Steam Workshop fallback downloads when the local Steam cache is stale or locked, automatic `-modfolders mods,steam,workshop` priority for modern builds on direct launch so frozen and updated profile mods always load before older Workshop cache copies, unified atomic Mod-Root handling with self-healing for nested `common` and multi-version Build 42 mods, reliable startup scan counts, and honest on-disk version display.

- **v2.12.0 — Per-Profile `PZ_Optimization` (`pzopt`) Overlays & Verified Release Browser:** Lightweight per-profile optimizer snapshots (`Vanilla` <-> `pzopt`) with automatic original file backups, isolated AOT caches, clean cross-build switching without leftovers, built-in `xD3I/PZ_Optimization` GitHub release browser with a 5-step security check (no external script execution), Launcher header quick-jump highlights, dedicated Help Center tutorial, and refreshed screenshots.

- **v2.11.0 — Profile Manager Overhaul, Smart Mod Links & Metric Gradients:** Cleaner **Profile Manager** with prominent **+ New Profile**, collapsible Workshop mod packages, single-card accordion view, hard conflict activation lock, color-coded clickable dependency/conflict links, instant mod refresh on profile switch, silent pre-launch Java cleanup, full JVM tuning & external optimizer opt-out right inside the Profile Wizard, and customizable **2-color (`Low` -> `High`) Live-Metrics chart gradients** in the Custom Theme Studio.

- **v2.10.0 – v2.10.2 — Make Your Own Lab:** Full **Custom Theme Studio** inside `Settings -> General` with **5 independent color layers** (Background, Main Panels, Sub-Areas & Fields, Accent, Text), toggleable **Color Presets** (4+4 dark/light swatches) vs. interactive **HSV Color Wheel** + brightness slider, custom `#RRGGBB` hex inputs, live WCAG contrast checks, saveable custom themes, curated fonts, free **`80%–150%` scaling** (`5%` steps), 5-layer live preview, matching Windows 11 window chrome, responsive compact header dropdown, active accent borders on Help/Settings, collapsible Live Log sidebar (`Mod Rank` & `Lag Spikes`), **`MOD-RADAR`** rename, central CSS tokens synced across all views and exported HTML reports, plus **`v2.10.1`** 4-zone responsive Live Log toolbar (16:9 & 9:16), centered count badges, scale-stable thumbnails/metrics layout, Start-tab update badge fix, live metric card borders, and updated Help Center screenshots, and critical `v2.10.2` Build 42 version detection hotfix.

- **v2.9.0:** All-new **`START` Tab** command center left of `LAUNCHER` with grunge-smoke hero banner, **Continue Last Run** across isolated profiles with 50/50 30s benchmark hardfacts linked to `REPORT` and direct total mod-updates jump into Mod Manager, 8 Quick Actions, 12 curated tips with screenshots, anonymous live Project Zomboid Steam News & Wiki patch notes fetcher, configurable default startup tab & live news toggle, plus refreshed Help Center guides and screenshots across all 4 languages.

For older milestones (`v1.0.2 – v2.8.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
