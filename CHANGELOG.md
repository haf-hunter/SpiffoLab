# SpiffoLab CC — Changelog

Complete version history for **SpiffoLab CC** (originally launched as *PZLogMonitor*) for Project Zomboid Build 41 & Build 42.  
For downloads and installation instructions, see [README.md](README.md). For upcoming plans, see [ROADMAP.md](ROADMAP.md).

---

## v3.4.2 (2026-12-30)
- **Acknowledge All Mod Check Notices & Permanently Mute Specific Security Banners:** Confirm and tuck away any remaining Mod Check notices (missing dependencies, conflicts, Build `42.23` reminders, etc.) individually or in bulk with **`Acknowledge visible`**, with automatic re-alerts if anything changes. Live security banners in the header now include **`Don't show again`** next to **`Close`** to permanently mute only that specific alert while keeping all other warnings and Live Log entries active — everything can be restored anytime under **`Reviewed / accepted notices`**.
- **Automatic In-Game Mod List Sync:** Changes made to active mods inside Project Zomboid (`default.txt`) now sync cleanly back to your active SpiffoLab profile both while playing and when exiting the game, and folder watchers follow every profile switch automatically.
- **Smoother Activity Bar & Faster Mod Deletion:** Scans, Build `42.23` patching, and mod deletion now display live progress in the bottom Activity Bar without cluttering history and auto-clear cleanly once finished. Deleting mods runs asynchronously without freezing the UI, cleans up hidden-mod entries, pre-checks the Steam Workshop link for subscribed mods, and reliably removes unsubscribed frozen copies.

## v3.4.1 (2026-12-29)
- **Hide Mods & Sub-Modules per Profile (Separate View):** Keep long mod lists tidy by hiding unused mods or optional Workshop sub-modules per profile using the eye icon on any list row, grid tile, inside Mod Details (including directly per row under **Modules in this package**), or in bulk via multi-select. Open the dedicated **`Hidden (N)`** view via the `Filter` menu or clickable toolbar chip to manage hidden entries separately and return items individually or all at once (**`Restore all to main pool`**). Active mods are protected from hiding and automatically return to the main pool if enabled by a dependency, collection, load order preset, or `default.txt`.
- **1-Click Cleanup for Incomplete Build `42.x` Mod Subfolders:** When a mod contains an incomplete newer `42.x` subfolder missing `mod.info` above a working older fallback folder, the Mod Check report now offers a 1-click profile-local cleanup with an automatic safety snapshot — leaving Steam Workshop and the Central Mod-Store untouched.
- **Updated Help Center & Tips (`EN / DE / ES / PT`):** Added documentation, tooltips, and curated tips covering both features across all 4 languages.

## v3.4.0 (2026-12-26)
- **Streamlined UI/UX & Faster Workflows Across All Tabs:** Compact icon navigation with expanding active pills, context-sensitive **Simple / Expert** toggle (shown only where modes differ), traffic-light **ZBB** header pill (visible while the game is running), collapsible/compact **Live Metrics**, and a unified bottom **Activity Bar** with live progress and history for downloads, scans, and file actions.
- **Cover Grid View, Bundled Filters & Multi-Select Batch Actions (`LAUNCHER`):** Switch seamlessly between list and virtualized cover-grid view, access status filters and sorting in one `Filter` menu, collapse Workshop Discovery for full-width mod management, and long-press (or click the select icon + `Shift+Click`) to batch-enable, disable, update, lock/unlock, add to collections, or delete multiple mods at once.
- **Unified Inline Mod Detail Page, Screenshots & Package Modules:** Clicking any mod opens a full inline detail view (`Esc` / `Back`) with local and Steam Workshop screenshots (plus lightbox), clickable dependencies, a **Modules in this package** switcher with direct per-module toggles and inline `Save`, and multi-select backup deletion. Six core tools (`Smart Load Order`, `Manage Profiles`, `JRE Assistant`, `pzopt Releases`, `Storage Cleanup`, and `Mod Details`) now open inline inside the main window instead of spawning separate popups.
- **Cross-Profile Mod Deletion & Reliable Cleanup:** Deleting a mod now previews every affected profile (including default `Zomboid\mods`), cleanly removes local copies without breaking hardlinks, updates `default.txt` and saved profile mod lists, prunes orphaned Central Mod-Store slots, and fixes direct-downloaded Workshop mods in default `Zomboid\mods` failing to delete.
- **Multi-Module Clarity, Lock Propagation & Build `42.23` Refinements:** Collapsed Workshop packages with active sub-modules now show `ACTIVE (N modules)` instead of a misleading `BLOCKED` badge and expand on click. Conflict blocks propagate cleanly along `require=` dependencies and Workshop update locks apply across the full package. Build `42.23` scanning now recognizes the official `GameFile` API (preventing false `ModOptions.ini` alerts), hides finished patch clutter from the main list while keeping rollback in Mod Details, and adds a reversible **Mark as 42.23-OK** confirmation that automatically re-checks on newer Workshop updates.
- **Structured Mod Check Report, Flexible Mod-Radar & Profile Wizard Fixes:** The Pre-Flight **Mod Check** groups findings by category with 1-click fixes; **MOD-RADAR** adds a draggable split bar, collapsible log strip, and tachometer `Load` column aligned with **LIVE LOG**; Settings are consolidated into 5 tabs with 4-theme live titlebar sync; Profile Wizard now reliably copies selected savegames and shows Playstyle cards in Expert mode too.
- **Updated 14-Step Spotlight Guide & Tutorial 17 (`EN / DE / ES / PT`):** Expanded onboarding walkthrough, new **Tutorial 17**, and refreshed tips across all 4 languages.

## v3.3.3 (2026-12-26)
- **Built-in `ZombieBuddyBridge (ZBB) v1.4.1` (Fixes `zdk` on Build `42.23+`):** Updated the bundled Java bridge to resolve `Prototype.origin` (`ChunkOrigin`) on Build `42.23+` with full fallback for Build `41` and `<= 42.22`, fixed Kahlua `Double` number boxing in `getClosureInfo`, and aligned the in-game watermark and scanner reports to `1.4.1`.
- **Automatic Safe ZBB Refresh:** Existing SpiffoLab-managed `ZombieBuddy.jar` installations are updated automatically to `v1.4.1` when the game is closed — official signed upstream `ZombieBuddy` and third-party JARs remain untouched.

## v3.3.2 (2026-12-26)
- **Fixed Update Loop on Inactive Workshop Mods:** Mods updated via direct download inside the Workshop folder now stay cleanly recognized as up to date across refreshes and restarts — while genuine newer Workshop updates still appear immediately.
- **Legacy Workshop Junction Protection:** Existing directory-junction links inside `steamapps\workshop\content\108600` are safely detached before updating so shared Central Mod-Store slots are never overwritten in place.
- **Build `42.23` Compatibility Safeguards:** Added `nil`/empty filename guards to the Build `42.23` Lua compatibility shim and a new Pre-Flight warning when an active `42.x` mod subfolder is missing `mod.info` (and `common/mod.info`).

## v3.3.1 (2026-12-25)
- **Hotfix — Smart Load Order Crash Fixed:** Fixed a startup crash when opening **Smart Load Order** in the `v3.3.0` release build (`TypeLoadException: Method 'CompareTo' in type 'a'`).
- **Automated Release-Binary Verification:** Added automatic release-assembly checks (`GetTypes`, interface-map integrity, and a `Smart Load Order` smoke check) so obfuscation issues are caught before release.

## v3.3.0 (2026-12-25)
- **Smart Load Order & Custom Rules:** Automatically sort your active mods using dependencies (`require`, `loadAfter`/`loadBefore`), 11 categories, cycle/conflict detection, dry-run diff preview, and 1-click rollback via `default_txt_backups/`. Save your own ordering decisions globally or per profile, and import/export existing rules straight from **Mod Load Order Sorter [B42]** (`3423660713` `sorting_rules.txt`), vanilla modlist presets (`pz_modlist_settings.cfg`), or `.slbundle.json` bundles.
- **Complete Setup Transfer (Built for Build Pauses & Updates):** Save your entire active setup as a **Mod Collection** or **Server Bundle** — including exact load order, sorting rules, in-game mod settings (`Lua/` & `mod_storage/`, including `.lua` configs with explicit trust notice & opt-out), and sandbox presets — and load the complete package into a fresh profile in the Profile Wizard. Sit out updates safely during a build pause, or move your entire setup onto a new game build in minutes without rebuilding from scratch.
- **Seamless Game Settings Inheritance:** Newly created isolated profiles now inherit `options.ini`, controls, and template configs directly from your active profile instead of falling back to minimal defaults, while keeping the 0-byte `Workshop` junction pinned to your central Workshop folder.
- **Help Center Tutorial 16 & Tips:** Added step-by-step **Tutorial 16**, direct **Open Smart Load Order** jump button, FAQ, and tip across `EN / DE / ES / PT`.

## v3.2.1 (2026-12-25)
- **Build `42.23+` Central Mod-Store Compatibility Fix (0-Byte NTFS Hardlinks):** All mods linked from the Central Mod-Store into your profiles now use 0-byte NTFS file hardlinks instead of directory junctions — preventing Build `42.23+` prefix errors on mods with tile geometry, depthmaps, or similar assets while keeping zero extra disk usage across profiles.
- **Automatic Self-Healing for Existing Profiles:** Existing Central Mod-Store links in your profiles are converted automatically on scan or game launch with no manual steps required.
- **Safe Rollbacks, Updates & Storage Cleanup:** Mod version rollbacks, marker updates, and the Storage & Uninstall Cleanup Wizard fully support hardlink-backed profile mods without touching shared files in other profiles.

## v3.2.0 (2026-12-23)
- **Guided JRE Assistant With Build-Specific Recommendations:** Find, verify, and download official Java runtimes (SHA-256 checked, live progress) straight from `TUNING`, `Settings -> Launcher`, or Profile Wizard Step 1 (returning straight to Step 1 with your chosen runtime). Era tabs show exact requirements at a glance: **Build `42.13.0+` (incl. `42.23`)** strictly requires Java 25 (**GraalVM 25**, full JVM tuning & `pzopt`); **Build `41.78`** recommends **GraalVM 25**, **Eclipse Temurin 21 LTS** fallback, or **GraalVM 21 LTS** (no `pzopt`); **Retro `B19–B40`** uses **Eclipse Temurin 8** (64-bit for `B34–B40`, 64-/32-bit for `<= B29`).
- **Retro Build Live Log & Active Process Monitoring (`B19–B40`):** Historical builds like Build 19 now stream console output directly into **`LIVE LOG`** and report real Active status, CPU, RAM, and Disk I/O inside SpiffoLab CC — with automatic safe memory caps for 32-bit Java 8.
- **Automatic 0-Byte Workshop Upload Sharing for Isolated Profiles:** Mod creators can test and publish directly from any isolated profile without duplicating files. SpiffoLab CC links your central `Workshop` folder into isolated profiles safely with zero extra disk usage (and protects custom folders and deletion).
- **Help Center Tutorial 15 & Updated Guides Across All 4 Languages:** Added step-by-step **Tutorial 15** with 4 fresh screenshots, a direct **Open JRE Assistant** jump button inside the Help Center, and refreshed Build 19 & Build 41 Java FAQs across `EN / DE / ES / PT`.

## v3.1.0 (2026-12-16)
- **All Builds With All Mods — Mod Time Machine, Public Index & Author Archives:** Automatically match and download compatible historical Steam Workshop mod releases for Build `41.78.21`, `<= 42.22`, or `42.23+` right into isolated profiles (using your local `Steam\depotcache` plus the optional 0-byte public metadata index `haf-hunter/SpiffoLab-ModIndex` and read-only GitHub Releases / Nexus Mods author archive links). Restore matching versions in one click with **`Load matching build versions`**, automatically backed up, security-scanned, and isolated to the active profile while hiding mismatched newer-build update alerts.
- **Workshop Classics Finder & Cross-Build Search:** Browse dedicated **Classics** filters (`B41 only`, `B40 / Retro only`, `Frozen > 1 year`) and search directly across *For You*, *Popular*, and *Newest* with automatic profile build scoping and mismatch protection before installation.
- **Build 41 Windows 11 Java Fix & GraalVM-Only Tuning Guard:** Automatically avoids Build 41's crashing 2021 Zulu 17 runtime on Windows 11 by preferring **GraalVM (25 / 21)** (including full JVM tuning) and offering an official SHA-256-verified **Eclipse Temurin 21 LTS** 1-click download as fallback. SpiffoLab's advanced JVM tuning options are now cleanly restricted to GraalVM runtimes and reset automatically when switching to any other JRE, keeping `Original / Default`, `PZ_Optimization (pzopt)`, and process priority always available.
- **Profile Wizard & Isolated Mod Protection Fixes:** Fixes isolated `-cachedir` first-launch mod resets (`reset-mods` protection), enables missing game build downloads straight from the Profile Wizard with 1-click return navigation, adds scrollable build pickers and clear launch error dialogs, and adds **Tutorial 14** & **Build 41 Java FAQ** across all 4 languages (`EN / DE / ES / PT`).

## v3.0.1 (2026-12-14)
- **Reverse Pre-Flight Check & Reversible 1-Click `42.22` Compat Patch:** Players downgrading to Build `42.22.2` (or older `42.x` builds) now get an automatic, target-build-aware safety scan in **Verification / Report** that inspects only the folders `<= 42.22` actually loads (ignoring `42.23/` subfolders). Mods using newer `42.23` saving can be patched in one click inside your isolated profile (`Pre-42.22-Compat` rollback snapshot included), broken `renamedFromId` chains trigger targeted warnings only when needed, and hard `42.22` incompatibilities are clearly flagged red.
- **Build Downgrade Safeguards in Game Builds:** Switching from `42.23+` back to `42.22.2` or `41.78.21` now displays clear save-protection guidance inside **Game Builds** and the launch dialog so older saves are not opened prematurely in `42.23`.
- **Expanded Spotlight Guide & New `Build & Pre-Flight` Mini-Tour:** Added a dedicated Pre-Flight step to the interactive onboarding walkthrough plus a 3-step `Build & Pre-Flight` mini-tour alongside updated 4-language Help Center guides (`EN / DE / ES / PT`), `START` tips, and refreshed screenshots.
- **Reliable Delta-Update Anchor & Companion Mod Packaging:** `v3.0.1` establishes the clean base anchor for lightweight ~3–5 MB delta updates (`.sld`) from `v3.0.2+` onward and bundles the Companion Mod cleanly without extra steps.

## v3.0.0 (2026-12-14)
- **New `.NET 10` Platform & Universal Installer (`v3.0.0`) with Automatic First-Run Update:** Fresh setups now start straight on `v3.0.0` (`SpiffoLab-Setup.exe`) and automatically check for newer updates on first launch before opening the app. Existing `v2.x` players upgrade cleanly in one click via the built-in updater with no manual reinstall needed.
- **Lightweight Future Delta Updates (`.sld`):** Regular updates after `v3.0.0` transfer only changed files (~3–5 MB instead of ~150 MB), falling back seamlessly to the full update package whenever required.
- **Official Build `42.23.0 Stable` Support (25 Archived Game Builds):** Added Project Zomboid `42.23.0 Stable` directly to the Game Build Manager alongside verified `Build 41 (41.78.21)` and `42.22.2` downloads — verified ready against the final `42.23.0` engine release.
- **Refreshed Comic-Spiffo Visuals & New Steam Workshop Page (`3856297291`):** Updated the Companion Mod preview, posters, and icons with the new Comic-Spiffo artwork and pointed Help Center links across all 4 languages (`EN / DE / ES / PT`) to the new Steam Workshop item (`3856297291`).

## v2.18.4 (2026-12-13)
- **Always-Available Live `Pre-Release` Downloads & `Pre-Release (Live)` in Profile Wizard:** The pinned **Pre-Release** card in **Game Builds** now always lets you download the newest Steam `pre-release` branch build (`42.23.0-RC4` and newer) even when older local RC snapshots are already backed up — while keeping all downloaded RC snapshots visible at the top of Build 42. You can also select **Pre-Release (Live)** directly when creating new profiles in the Profile Wizard.
- **Build `42.23.0-RC4` Compatibility & `renamedFromId` Support:** Verified and updated SpiffoLab CC's Build `42.23` 1-click patcher and scanner against `42.23.0-RC4`'s final `ModStorage` rules — forwarding the directory argument in `listFilesInZomboidLuaDirectory(dir)` fixes, adding automatic `renamedFromId=` writing during Expert Mod-ID repair so mods keep reading existing `mod_storage` data after an ID cleanup, and outputting ready-to-paste `mod.info` snippets for mod authors (`TelemetrieClient v2.1.10` remains 100% compatible).
- **Consistent `MOD-RADAR` Toolbar & Updated Docs:** Aligned the **`Clear`** button in the embedded `MOD-RADAR` log view directly left of **`INFO`** to match `LIVE LOG`, and updated the 4-language Help Center (`EN / DE / ES / PT`).

## v2.18.3 (2026-12-13)
- **Dismiss Individual Mod Updates (Until a Newer Version Releases):** Skip optional Steam Workshop updates directly from the mod card (**Dismiss update**) or inside **Updates & Versions** (**Dismiss** / **Show again**, shown as `DISMISSED`) without permanently locking updates. Dismissed packages are excluded from your update counter and **Update All**, reappear automatically as soon as a strictly newer Workshop release arrives, and can be restored anytime inside the active **Updates** filter via **X dismissed — Show again**.
- **Quick Filter for Newly Installed Mods (`New (N)`):** Isolate newly installed mods from Steam Workshop or *For You* in one click, cleanly grouping multi-module Workshop packages so sub-modules are not double-counted. The `NEW` badge behind the mod name clears automatically when you activate or deactivate a mod (including sibling sub-modules), after 7 days, on game launch, or via **Mark as seen**.
- **Cleaner Launcher Header & Mod Cards:** Moved **Refresh** / **Update All** directly left of **X new updates**, placed the **Report** status button neatly beside **Last scan**, swapped **New (N)** for **X dismissed — Show again** whenever the **Updates** filter is active, and removed duplicate right-hand `NEW`/`TODAY` badges from mod cards.
- **Help Center & 4-Language Localization:** Updated launcher documentation and all new tooltips and labels across `EN / DE / ES / PT`.

## v2.18.2 (2026-12-13)
- **Reliable Profile Switching with `PZ_Optimization` (`pzopt`) & `No Profile`:** `No Profile` now remembers its game build consistently like any other profile. Switching to a profile with a `pzopt` overlay automatically switches to the matching local build backup when available, falls back cleanly to Vanilla (clearing leftover `pzopt` JVM arguments) if a build backup is unavailable, aborts atomically if a build restore fails, and displays all profile-switch notices cleanly across `EN / DE / ES / PT`.
- **Maximized Startup & Non-Clipping `START` Screen:** SpiffoLab CC now launches maximized by default (with a `1360x860` restored window size) and uses a scrollable, non-overlapping `START` layout so `Continue Last Run`, Session Metrics, `Quick Actions`, `Did You Know?`, and the hero banner remain fully readable even at higher UI scaling or smaller window sizes.
- **Zero Theme Flash & Faster Launch:** Saved custom color themes, font selection, and language are preloaded before the main window renders — removing the brief default-purple flash on startup — and WebView2 panels (`LIVE LOG`, `MOD-RADAR`, `REPORT`, Live Metrics) initialize lazily when opened instead of all at once on launch.

## v2.18.1 (2026-12-12)
- **Header Update Pill & Live Download Progress:** Whenever a new SpiffoLab CC release is available, a compact clickable **`Update vX.Y.Z`** pill now appears directly in the top header (right next to the `ZBB` status badge) and remains accessible even if you choose *Later*. Downloading an update now displays live progress (`%` and MB) instead of an indeterminate wait, with a longer network timeout and automatic silent retry.
- **Spotlight Guide Update Integration (Collision-Free & Abort-Safe):** First-run update prompts no longer collide with the interactive **Spotlight Guide**. The final step of the guide now includes a live update status card (**Update now** / **Check now** / **Up to date**), and if you skip or close the guide early, any pending update prompt follows cleanly right afterward.
- **Streamlined In-Game Welcome Dialog (`TelemetrieClient v2.1.10`):** Players who subscribe on Steam Workshop before installing the desktop app now see a jargon-free "Step 1 of 2 done" welcome dialog with a direct button to open the 2-minute Steam Setup Guide inside the Steam Overlay (plus automatic `https://spiffolab.com` clipboard fallback) and a fairer reminder rhythm instead of permanently muting on the first *Later* click — updated across all 4 languages (`EN / DE / ES / PT`) for Build 41 and Build 42.
- **Updated 4-Language Help Center:** Refreshed the `Onboarding`, `Settings`, and `First-Time Setup` Help Center articles across `EN / DE / ES / PT` to document the Header Update Pill and Spotlight Guide update step.

## v2.18.0 (2026-12-11)
- **Interactive In-App Spotlight Guide (Replaces Old Setup Dialog):** First-time launches — and anytime via the new **`Guide`** button on `START`, **`Settings`**, or the **`?` Help Center** — now walk you directly across the live interface by dimming the background and highlighting interactive controls one step at a time. Choose **Beginner Mode** (guided presets) or **Expert Mode** up front, configure **Language**, **Theme**, **Font & UI Scaling**, and optional **Telemetry** right in **Settings**, and tour `START`, `LAUNCHER` (`+ New Profile` & `Build:`), `LIVE LOG` / `MOD-RADAR`, `REPORT`, and `TUNING` — plus focused mini-tours for **Creating Profiles** and **`PZ_Optimization (pzopt)` Tuning**.
- **Guided `Simple | Expert` Toggle & 1-Click `PZ_Optimization (pzopt)` Setup in `TUNING`:** Switch smoothly between a clean **Simple** view and the full **Expert** view (persisted across the app, with automatic Expert expansion when jumping straight to Java or Overlay cards). Simple mode presents 4 clear cards — **Original / Default**, **Balanced**, **Ultra Smooth (Low Stutter)**, and **With `PZ_Optimization (pzopt)`** — automatically activating or helping you download a compatible `pzopt` overlay and configuring conflict-free settings with one click while keeping process priority highlights intact.
- **Guided `Simple | Expert` Profile Creation (`+ New Profile`):** Simple mode guides players through three jargon-free steps — **Playstyle & Name** (*Solo with Mods*, *Multiplayer / Co-op Server*, or *Vanilla / Clean Test Profile*), **Mods & Saves** (protected profile folder reassurance + 1-click *Copy Currently Active Mods*), and **Performance & Finish** (the same 4 clear cards including in-place 1-click `pzopt` release download for your target build) — while keeping every Expert control intact on demand.
- **Updated Help Center & `START` Tip 23 Across All 4 Languages:** Refreshed Help Center chapters and Tutorials (`First-Time Setup`, `Create a Profile`, and `PZ_Optimization`) with direct interactive tour buttons and added **Tip 23** on `START` across `EN / DE / ES / PT`.

## v2.17.0 (2026-12-09)
- **Redesigned Report Center & 4-Axis Executive Summary:** The **`REPORT`** view and exported reports now open with a clear 4-axis summary (**Stability**, **Frame Pacing**, **Mod Efficiency**, **Bytecode Integrity**) that automatically adapts to `Uncapped`, `VSync`, or your configured FPS cap (`60` / `120`+ FPS) — with collapsible accordion sections for world load times, clearances, error stacktraces, and your full mod list instead of one long wall of text.
- **5 Purpose-Built Share Profiles & Offline HTML Charts:** Switch directly between **Full / Archive**, **Forum / Performance Comparison**, **Developer / Bug Report**, **Discord Summary** (kept strictly under 1,950 characters on **Copy** with intact formatting), and **Bytecode Integrity** (including a 1-click **Export Integrity Report** shortcut inside **Verification / Report**), complete with an embedded offline SVG chart fallback and crisp light/dark theme contrast.
- **Configurable Benchmarks (60s Default) & Cross-Profile / Cross-Build A/B Comparison:** Pick `15–600s` benchmark durations directly in the `REPORT` toolbar and compare any two saved runs side by side (`Baseline` + `Pin` vs. `vs. Run`) — even across different profiles, `PZ_Optimization` overlays, or game builds — showing linear frametime delta (`ms`), engine timings, comparability rating, and changed settings.
- **Sharper Live Telemetry & Help Center Tutorial 13:** Fixes `1% Low` zero distortions during startup warmup, prevents false critical mod alerts on high-refresh `120 FPS` caps, updates Companion Mod `v2.1.9` for exact 1-second telemetry windows, and adds step-by-step **Tutorial 13** with 7 fresh screenshots across all 4 languages (`EN / DE / ES / PT`).

## v2.16.0 (2026-12-06)
- **Active Crash Shield & Hook Health Traffic Light (`ZBB`):** Intercepted in-game mod patch errors are now safely contained instead of crashing your session and surfaced clearly across the compact clickable **`ZBB`** header traffic light (Green / Yellow / Red), **`LIVE LOG`**, **`MOD-RADAR`** (both with a dedicated **`ZBB-SCHUTZ`** filter toggle), and Diagnostic Reports — backed by prioritized, crash-shielded hooks in Companion Mod `v2.1.8`.
- **Mod Security Scanner with Plain-Language Risk Guide:** Scans mods both before launch and at runtime for outbound network calls, external program launches, dynamic code loading, and sensitive OS/JVM access, translating technical patterns into plain-language explanations with detected targets/context and expandable technical evidence. Officially signed upstream `ZombieBuddy` packages and SpiffoLab's own `ZBB` runtime are cryptographically verified to avoid noise, while unsigned or modified forks continue to be scanned in full.
- **1-Click "Mark as Reviewed" with Update Change Detection:** Acknowledge reviewed mod security findings or hook warnings to silence known alerts, while SpiffoLab automatically re-alerts you if a mod changes on update or triggers new runtime behavior.
- **Inspection Report Bridge & Help Center Tutorial 12:** Added a direct **Open in Report** button inside **Verification / Report**, made the `DEBUG` filter button optional via **Settings -> Live Log** (hidden by default), localized all remaining inspection notices across all 4 languages, and added step-by-step **Tutorial 12** with 4 screenshots covering crash protection and mod security judging.

## v2.15.2 (2026-12-04)
- **Live Drive / SSD Metrics:** Added a real-time **Disk I/O (MB/s)** card to the Live Metrics strip (active by default) plus an optional **SSD / Disk (% Active Time)** card (configurable in `Settings -> Live Metrics`), both fully compatible with all 4 themes and the 2-color metric gradient.
- **Accurate Mod-Radar Attribution in Isolated Profiles:** Mods running from isolated `-cachedir` profiles and the Central Mod-Store now resolve cleanly to their real Mod ID instead of falling back to a `C:` bucket.
- **Build 42 Depthmap Compatibility for Central Mod-Store:** Mods containing `media/depthmaps/` now link automatically via 0-byte NTFS file hardlinks instead of directory junctions (with automatic self-healing for existing profiles), preventing Build 42 `TileDepthTextures` prefix errors while keeping full storage deduplication.

## v2.15.1 (2026-12-04)
- **Multi-Mod Workshop Package Updates & Locks Fixed:** Updating or locking a multi-module Workshop mod (such as *Real Body Shape*) via **Updates & Versions -> Save** now updates or locks all outdated modules of that Workshop package together in one download, automatically heals previously split packages, and clears the entry from the Updates list immediately.
- **Includes all Build `42.23` (`ModStorage`) highlights from `v2.15.0`:** Target-build-aware `42.23` Compatibility Traffic Light in **Verification / Report** (with optional on-demand check for `42.21` / `42.22` profiles), reversible 1-click and batch mod upgrades strictly isolated per profile with `Pre-42.23-Patch` rollback snapshots, optional settings migration into `mod_storage`, Profile Wizard `42.23` auto-patching, Companion Mod `v2.1.7` native `ModStorage` support, and Help Center **Tutorial 11** across all 4 languages (see `v2.15.0` below for full details).

## v2.15.0 (2026-12-03)
- **Build `42.23` Compatibility Traffic Light (Target-Build Aware):** SpiffoLab CC now scans your mods against Project Zomboid Build `42.23`'s new **`ModStorage`** architecture and Mod-ID validation rules automatically whenever a profile targets `42.23` or `Pre-Release` — while keeping older profiles (`42.21` / `42.22`) clutter-free with an optional on-demand readiness check inside **Verification / Report**.
- **Reversible 1-Click Mod Upgrade & Profile Isolation:** Yellow mods using legacy file saving can be upgraded individually or in batch (`Patch all safe mods for 42.23`) strictly inside your isolated profile copy — leaving your Steam Workshop cache, Central Mod-Store, and `42.21`/`42.22` profiles untouched, saving an automatic **`Pre-42.23-Patch`** rollback snapshot, optionally migrating existing settings into `mod_storage`, and notifying you as soon as a mod author ships an official Workshop update.
- **Warned Expert ID Repair & Ready-to-Copy Author Reports:** Red mods highlight exact affected script locations with a 1-click **Copy author note** report and **Notify on Workshop** shortcut, plus an explicitly warned Expert ID-repair option for isolated local `42.23` testing.
- **Build `42.23` Support in the Profile Wizard & Companion Mod `v2.1.7`:** Creating an isolated `42.23` / `Pre-Release` profile shows per-mod `42.23` readiness badges in Step 2 and can automatically patch your selected 1-click candidates cleanly during profile setup, while `TelemetrieClient v2.1.7` supports `ModStorage` natively and syncs automatically to isolated profiles.
- **New Build `42.23` Help Center Tutorial & Screenshots:** Added step-by-step **Tutorial 11** (`Prepare mods for Build 42.23`) with 4 fresh screenshots, updated FAQs, and `START` tip across all 4 languages (EN / DE / ES / PT), plus localized report severity badges and consistent yellow warning indicators.

## v2.14.1 (2026-12-02)
- **Live `Pre-Release` Channel in Game Build Manager (Ready for `42.23.0-RC1`):** A dedicated `Pre-Release` section now sits permanently at the top of the Game Build Manager. Download the latest Steam `Pre-Release` branch head cleanly into your local archive without hunting for manual manifest IDs, spot new Pre-Release updates right away via a live green indicator badge, and keep your `42.22.2` main game and saves completely untouched.
- **Test Pre-Release Builds Safely in Isolated Profiles:** Activate or switch to your downloaded `Pre-Release` build anytime and create isolated profiles specifically tailored to it, so you can try out `42.23.0-RC1` alongside your stable saves with zero risk.
- **Logical `Build -> Mods -> Tuning` Profile Wizard Flow:** The Profile Wizard now lets you choose your target game build (including locally downloaded Pre-Release builds) and Java runtime in Step 1 first. Step 2 then checks mod compatibility specifically against that exact build before you pick your profile name, isolation folder, and mod list.
- **Guaranteed Clean `Vanilla` & Performance-Preset Profiles:** Choosing `Vanilla (No Overlay)` or one of SpiffoLab's 1-click performance presets (`Balanced` or `Low-Stutter`) in Step 3 ensures your new profile stays completely isolated from any external optimizer folders or settings you may have used elsewhere.
- **Updated Help Center Guides & Step-by-Step Wizard Screenshots:** Added 3 crisp step-by-step screenshots covering the new Profile Wizard workflow across all 4 languages (EN / DE / ES / PT) with cleaner tutorial headings.

## v2.14.0 (2026-12-01)
- **Workshop Discover, Live Search & 1-Click Install:** Browse `For You`, `Popular`, and `Newest` with already-installed mods automatically hidden, search the entire Steam Workshop live (`B42` or `All Builds` with automatic 2/3-width focus), inspect full descriptions, file sizes, and changelogs inline, and install new mods in one click via the Central Mod-Store (automatically enabled in your active profile and ready to toggle in other profiles).
- **Smart Workshop Links & Clickable IDs:** Every Workshop ID across the mod list, detail view, and versions dialog — plus the unified **Open in Workshop** button — now opens directly in your Steam client when running, or falls back cleanly to your browser when Steam is closed.
- **1-Click `PZ_Optimization` Overlay Updates:** Automatic detection of compatible `PZ_Optimization` releases directly in the `TUNING` tab with one-click verified updates and automatic rollback snapshots.
- **Automatic "Did You Know?" Carousel, Instant Snapshot Deletion & Tutorial 10:** Smooth rotating feature tips carousel (18 tips) on the `START` tab, immediate snapshot deletion confirmation, complete 4-language dialog localization, and a new step-by-step Workshop Discover tutorial with fresh screenshots across EN/DE/ES/PT.

## v2.13.0 (2026-11-29)
- **Central Mod-Store & Deduplication:** Store each mod version physically only once (`%USERPROFILE%\Zomboid\spiffolab_mod_store`) and link it into profiles via 0-byte NTFS junctions — keeping full profile isolation while saving dozens of gigabytes across profiles, including one-click deduplication and orphan garbage collection.
- **Storage & Windows Uninstall Cleanup Wizard:** Inspect all SpiffoLab storage locations with exact folder sizes (`spiffolab_mod_store`, `spiffolab_profiles`, app data, Registry & desktop shortcut), safely materialize Store junctions back into `Zomboid\mods` before cleanup, and trigger the same interactive cleanup choice automatically from Windows *Add or Remove Programs* uninstall.
- **Redesigned Profile Manager & Mod Sizes:** Reorganized top bar (`Profile / Build / Java / PZ_opt`), inline mod sizes in the top-right corner of detail views and overview cards, green `Store` indicator badges, and preserved mod version snapshots without clutter.
- **Non-Blocking Updates, Cancel Support & Close Guard:** Batch updates run off the UI thread with responsive progress indicators, per-task cancellation, close confirmation when background jobs are active, and dynamic preset highlight styling.
- **Expanded 4-Language Help Center:** Added tutorials for *Central Mod-Store & Deduplication* and the *Storage & Uninstall Cleanup Wizard*, expanded FAQs, and refreshed screenshots across English, German, Spanish, and Portuguese.

## v2.12.1 (2026-11-29)
- **Direct Workshop Mod Updates (Stale Steam Cache Fallback):** When Steam holds back a Workshop download or update lock is enabled, SpiffoLab now downloads the latest mod version directly from Steam into your active profile cleanly and removes temporary staging files automatically.
- **Guaranteed Local Profile Mod Priority In-Game:** Modern Project Zomboid builds (B41 & B42) launched directly via SpiffoLab now receive `-modfolders mods,steam,workshop` automatically so frozen and directly updated profile mods always take priority over older Steam Workshop cache copies (respecting custom `-modfolders` launch arguments).
- **Unified Atomic Mod-Root Handling (Multi-Version B42 & `common` Mods):** Fixed update loops, nested `common` subfolders, and partial updates on multi-version Build 42 mods (`42.12`–`42.22`, `common`, dual `41`/`42`, and multi-module Workshop packs), added automatic self-healing for previously nested folders and duplicate markers, improved read-only backup restores, and reduced redundant downloads on multi-module updates.
- **Reliable Startup Mod Count & Honest Version Display:** Fixed a startup scan race condition that could briefly show wrong active/update counts right after opening SpiffoLab, and ensured the Versions dialog always displays the actual on-disk mod version instead of guessing from online changelogs.

## v2.12.0 (2026-11-28)
- **Per-Profile Optimizer Overlays (`PZ_Optimization` / `pzopt`) & Clean Build Switching:** Save `PZ_Optimization` (`pzopt`) setups as lightweight snapshots bound cleanly to individual profiles (`Vanilla` <-> `pzopt`), keep AOT caches separated per profile, automatically back up overwritten game files (`vanilla_originals`), and switch game builds (`42.22.2` <-> `42.21` <-> `B41`) with zero leftover files.
- **Built-In `PZ_Optimization` Release Browser with 5-Step Security Gate:** Browse and download compatible `pzopt` class archives straight from GitHub (`xD3I/PZ_Optimization`) inside the `TUNING` tab — SpiffoLab never executes third-party scripts and verifies SHA-256 checksums, file types, optional Windows Defender scan, and change previews before importing.
- **Faster Tuning Access & Smarter Profile Wizard:** Click the active Java runtime or `Overlay:` chip in the Launcher header to jump straight to the highlighted target card in `TUNING`, browse locally stored builds highlighted in green during profile creation, pick `Vanilla` or a compatible overlay in Step 3, and freeze only active mods in isolated profiles.
- **Dedicated `PZ_Optimization` Help Center Tutorial & Updated Screenshots:** Step-by-step Help Center walkthrough covering safe `pzopt` installation, recommended tuning settings alongside `pzopt`, and per-profile switching, plus refreshed `TUNING` and Live Metrics screenshots across all 4 languages.

## v2.11.0 (2026-11-28)
- **Redesigned Profile Manager, Workshop Packages & Mod Protection:** Cleaner launcher header with a prominent **+ New Profile** button, inline collapsible multi-mod Workshop packages with automatic poster inheritance and cleaner descriptions, single-card accordion browsing, and instant mod-list synchronization whenever you switch profiles.
- **Smart Conflict Lock & Clickable Mod Links:** Mods blocked by an active incompatible mod now lock cleanly to prevent crash-prone combinations, while **Dependencies** and **Incompatible With** entries highlight active blockers vs. inactive mods and jump straight to the target mod on click.
- **Full Performance Tuning in the Profile Wizard & Per-Profile Optimizer Opt-Out:** Pick 1-click tuning presets, configure advanced memory/GC options directly when creating a profile, and optionally exclude external JVM optimizers cleanly per profile inside both the wizard and the **TUNING** tab — plus silent background Java cleanup before game launch.
- **Custom 2-Color Live-Metrics Chart Gradients:** Customize a smooth `Low` -> `High` color gradient across all 14 Live-Metrics charts in one compact Custom Theme Studio row — featuring 6 quick presets, hex inputs, live preview, and 1-click Color Wheel access.

## v2.10.2 (2026-11-27)
- **Critical Build 42 Version Detection Fix (`25.0.5` -> `42.22.2`):** Fixed a critical bug on fresh installations where SpiffoLab could read Project Zomboid's bundled Java 25 version (`25.0.5`) from `console.txt` instead of the actual game build (`42.22.2`), causing Build 42 STABLE to be flagged as an outdated retro build and blocking automatic Telemetry/ZombieBuddy setup. SpiffoLab now strictly matches the real game version line, prioritizes known Steam build manifests directly, and automatically repairs previously misdetected setups.

## v2.10.1 (2026-11-26)
- **4-Zone Responsive Live Log Toolbar & Centered Badges:** Reorganized the Live Log toolbar into four clear zones (`Clear / INFO / WARN / ERROR / DEBUG`, `Pause`, `All Mods / Search Mod`, `Copy Sel. / Copy Filtered / Sidebar »`) with clean multi-row wrapping for 9:16 portrait and narrow windows, plus centered `WARN` / `ERROR` count badges without text overlap.
- **Stable Proportions & Clean Layout Above `100%` UI Scale:** Eliminated extra spacing below the Live Metrics strip at higher scaling, kept thumbnails, header logo, and outer chrome margins steady regardless of font size, and fixed `Total Updates` badge wrapping on the `START` tab.
- **Live Metric Card Borders & Help Center Polish:** Added subtle borders to Live Metric cards so individual cards stay crisply separated across all themes, removed stray Markdown syntax in Help Center articles, and added the new Theme Studio, Color Wheel, and Font Settings screenshots.

## v2.10.0 (2026-11-26) — Make Your Own Lab
- **Custom Theme Studio (5 Independent Color Layers & HSV Color Wheel):** Customize **Background**, **Main Panels**, **Sub-Areas & Fields**, **Accent Color**, and **Text Color** independently. Switch cleanly between curated 4-dark / 4-light **Color Presets** and a native interactive **HSV Color Wheel** with brightness control, `#RRGGBB` hex input, live WCAG contrast checks (`AA` / `AAA`), one-click resets, and saveable custom theme presets.
- **Curated Fonts, Free `80% – 150%` UI Scaling & System-Wide Theme Sync:** Pick your preferred UI font family, scale both the app chrome and embedded views freely in `5%` steps from `80%` to `150%` with a 5-layer live preview, enjoy matching Windows 11 title bars and borders on every window/dialog, and carry your theme everywhere (`Live Log`, `Mod-Radar`, `Metrics`, `Help Center`, and exported HTML diagnostic reports).
- **Responsive Header & Active Highlight Across All Views:** The header automatically switches to a compact navigation dropdown on narrower screens or high zoom (`120%–150%`) without squeezing game controls, and the active accent highlight now covers `?` (**Help Center**) and the gear icon (**Settings**) too — alongside cleaner Settings sections with prominent **Maintenance, Updates & System** cards.
- **Collapsible Live Log Sidebar & `MOD-RADAR` Rename:** Collapse **Mod Rank** and **Lag Spikes** individually (`▾`/`▸` with live counts) or hide the whole sidebar for full-width logs (`Sidebar »`). Renamed `Dashboard` to **`MOD-RADAR`** / **`Mod-Radar`** and updated Help Center chapters across all 4 languages (`EN`, `DE`, `ES`, `PT`).

## v2.9.0 (2026-11-25)
- **New `START` Tab Command Center:** Dedicated launchpad left of `LAUNCHER` featuring a compact grunge-smoke hero banner (`Dark` & `Light` theme variants with theme-bound localized subtitles), configurable as your default startup tab in **Settings -> General**.
- **`Continue Last Run` with 30s Benchmark Hardfacts & Mod Updates Link:** Automatically detects your most recent save across both your default Zomboid folder and isolated `-cachedir` profiles in a clean 50/50 split — large save thumbnail, profile/mode/version pills, total available mod updates link (opens Mod Manager filtered to `Updates`), automatic profile switching on launch, and persisted 30s benchmark metrics (`Avg FPS`, `1% / 0.1% Low`, `Logic Time`, `CPU / GPU`, `Zombie AI`, `Heap RAM`) linking straight to the `REPORT` tab.
- **8 Quick Actions, 12 Rotating Tips & Live PZ News:** Balanced 2x2 overview with 8 instant shortcuts (including **Help Center & Cloud**), 12 rotating tips with clickable screenshots jumping into matching guides, and an anonymous Steam News / PZ Wiki fetcher (`AppID 108600`, 6h cache + offline fallback, toggleable in **Settings -> General**).
- **Updated Help Center & Screenshots:** Refreshed `START` and `Settings` Help Center chapters with new high-DPI screenshots across all 4 languages (`EN`, `DE`, `ES`, `PT`).

## v2.8.1 (2026-11-25)
- **Interactive Help Center Topic & Keyword Cloud:** Replaced the static keyword bar with a live interactive knowledge map right on the Help Center overview (25% live preview card with one-click **Maximize** into a full-screen explorer).
- **Visual Connections Across Guides & Tutorials:** Color-coded nodes for **Keywords**, **Guides**, and **Tutorials** highlight connected topics on hover with floating summaries, smooth zoom/pan/drag, and a slide-in Connected Topics drawer when clicking any keyword — adapting live across all 4 color themes and 4 languages.
- **Expanded Update Catalog Guide:** Added a dedicated Update Catalog & Update Lock guide block inside the Settings chapter with a direct **Open Update Catalog** jump button.

## v2.8.0 (2026-11-25)
- **Full Inline Settings Inside the Main Window:** All Settings tabs now open cleanly right inside SpiffoLab with a Back button (no separate popup window needed), keeping the interface seamless across every tab and theme.
- **Built-In App Update Catalog (`v2.5.2+`):** Browse available SpiffoLab releases directly inside the new **Updates** tab with readable release notes, version status badges, and one-click install or safe rollback to earlier versions (while preserving your latest Companion Mod files).
- **App Update Lock (Freeze Your App Version):** Lock your current SpiffoLab version right alongside your frozen game builds and mods. Startup update alerts still notify you when a new release is out, while preventing any accidental installation until you unlock it in the Update Catalog.
- **Updated Help Center & 4-Language Support:** Full localization across English, German, Spanish, and Portuguese, plus updated Settings documentation directly reachable via `?`.

## v2.7.1 (2026-11-24)
- **Clean Help Center Display Across All Tabs:** Fixed a visual overlap where opening the built-in Help Center from `LIVE LOG`, `DASHBOARD`, or `REPORT` could let the background view bleed through around the edges.
- **Cleaner In-App Update Notes:** The built-in update prompt now formats release highlights cleanly with readable bullet points instead of showing raw Markdown symbols.

## v2.7.0 (2026-11-24)
- **All-New Built-In Help Center (Inline & Pop-Out):** Opens directly inside SpiffoLab with a clean back button or in its own resizable window — automatically starting in the topic matching your current view.
- **Instant Search, Quick-Start Cards & 10 Feature Guides:** Search all guides and FAQs in real time, jump straight in via clickable topic tags or problem-oriented quick-start cards, and browse 10 complete chapters including **First-Time Setup** and **Settings** with zoomable high-DPI screenshots.
- **6 Interactive Step-by-Step Tutorials:** Follow practical walkthroughs for safe profile isolation, switching builds back to 2013 B19, locking mods, diagnosing FPS drops, and performance tuning — complete with direct one-click buttons to launch each action right inside SpiffoLab.
- **Seamless Theme & Live Language Sync:** Automatically adapts to all 4 built-in color themes (`Dark Purple`, `Light Blue`, `Rainbow Dark`, `Rainbow Light`) and switches languages live across English, German, Spanish, and Portuguese.

## v2.6.1 (2026-11-23)
- **Full Tooltips Across Build Manager & Profile Wizard:** Added helpful tooltips to every button, setting, search box, filter, and mod setup option across all 4 languages — including dynamic mod compatibility tooltips explaining why each mod matches (or conflicts with) your target build.
- **Instant Live Language Switching:** Switching between German, English, Spanish, and Portuguese now updates the entire open Build Manager, Profile Wizard, and status bar live right away without needing to reopen panels.

## v2.6.0 (2026-11-23)
- **Play Classic Builds Back to 2013 (B19 – B40):** Full support for historical Project Zomboid builds with automatic legacy Java 8 detection, smart launch presets (including direct offline/NoSteam support for B19), and guided hints when an external Java 8 runtime is needed.
- **Redesigned Build Manager Inside the Launcher:** Now opens in full view directly inside the Launcher with 4 clear era groups (`Build 42`, `Build 41`, `Build 34–40`, `Build 19–29`), curated release highlights for all 24 builds, and one-click **Patch Notes (PZ Wiki)** links.
- **Smart Profile Wizard with Integrated Mod Compatibility Picker:** Create isolated setups in a spacious two-column view with automatic mod compatibility checks for your chosen build — pick **No Mods**, **Take All Compatible**, or **Choose Manually** with instant search and status filters.
- **Profile Bar Sync Fix & Companion Mod Polish:** Fixed the Launcher profile dropdown resetting after refreshing mods, and streamlined the in-game Companion Mod prompt to copy the download link cleanly to your clipboard with clear setup instructions in EN / DE / ES / PT-BR.

## v2.5.5 (2026-11-22)
- **Critical Build 42 Main Menu Fix (Companion Mod):** Fixed a Lua Mod Options error in `SpiffoLab_Onboarding.lua` that could block the Project Zomboid Build 42 main menu from loading on fresh installations. Now uses native `PZAPI.ModOptions:addButton` with full `pcall` safety guards.
- **Build 41 Companion Mod Polish:** Synced the improved download prompt (`openURl` browser launch + centered buttons) and added missing DE/EN/ES/PT-BR translations to all Build 41 `UI_*.txt` files.

## v2.5.4 (2026-11-22)
- **Instant External Optimizer Memory Settings on First Launch:** Switching profiles alongside external performance tools (such as `pzopt`) now preserves custom `-Xms`, `-Xmx`, and `-XX:+AlwaysPreTouch` settings right away — no second game launch required.
- **Cleaner Launch Configs:** Prevents stale profile memory flags from overriding an active external optimizer, keeps external settings intact when selecting SpiffoLab's `Default (Off)` tuning preset, and removes duplicate JVM unlock flags automatically.

## v2.5.3 (2026-11-22)
- **External AOT Optimizer Conflict Guard:** Prevents Java 25 startup aborts when switching profiles or launching alongside external AOT optimizers (such as `pzopt`), and automatically heals affected launch configs.
- **In-Game Setup Prompt & Mod Poster Update:** Fixed the in-game "Open Download" button not opening the browser, completed all DE/EN/ES/PT-BR prompt translations, and refreshed the mod poster with a clear `B41 & B42` badge.

## v2.5.2 (2026-11-21)
- **Self-Contained Windows Installer:** `SpiffoLab-Setup.exe` now bundles everything needed out of the box — no external `.NET` runtime download required.
- **Per-Profile External Optimizer Preservation:** Third-party performance setups (such as `pzopt` / Java AOT caches) are now safely preserved per profile when switching profiles or game builds.
- **More Accurate Zombie AI & Benchmark Advice:** Zombie AI telemetry now measures total AI load per frame, and the 30-second Benchmark highlights Zombie AI, Chunk, and Collision spikes with practical tips.
- **Polished Tuning Tab & Floating Tooltips:** Clear active preset highlight, cleaner graphics advice text, and metric tooltips that never clip at window edges.
- **In-Game Setup Prompt Hotfix (Workshop Mod):** Fixed the in-game "Open Download" button not launching the browser and added missing translations (DE, EN, ES, PT-BR).

## v2.5.1 (2026-11-21)
- **Live GPU Load & Dedicated VRAM:** Reliable real-time GPU usage tracking plus a dedicated VRAM metric card with accurate 64-bit GPU memory detection.
- **Clean Idle Reset & Unified Colors:** All live metrics and charts reset cleanly to `--` when the game is not running, with consistent theme colors and dynamic FPS-cap scaling.
- **Automatic Conflict Detection:** Detects third-party JVM/AOT optimizers automatically and warns before applying conflicting settings.

## v2.5.0 (2026-11-20)
- **New `TUNING` Tab:** 1-click performance presets tailored to your PC memory, granular Java tuning toggles, easy Java/GraalVM switching, and live graphics settings advice.

## v2.4.0 – v2.4.1 (2026-11-20)
- **In-App Game Build Downloader:** Download archived Project Zomboid builds (B42 back to 2013 Build 19) directly inside SpiffoLab with live progress and Steam Guard support.
- **Safer Profile Switching:** Checks for unsaved mod changes, preserves custom Java runtimes per profile, and displays a clean loading overlay during build switches.
- **Refreshed Loading Branding & Full Translations:** Updated splash branding and completed 4-language coverage across dialogs.

## v2.3.0 – v2.3.4 (2026-11-18 – 2026-11-19)
- **4 Built-In Color Themes:** Choose between `Dark Purple`, `Light Blue`, `Rainbow Dark`, and `Rainbow Light`.
- **Full 4-Language Support:** Complete English, German, Spanish, and Portuguese UI, dialogs, and diagnostic reports.
- **Cleaner Mod Manager & Live Log:** Unified badges, faster mod filtering, and smoother auto-scrolling during heavy log bursts.

## v2.2.0 (2026-11-18)
- **Offline `NoSteam` Launch Mode:** Launch Project Zomboid directly without Steam (`-nosteam`), including a 1-click fallback prompt if Steam is not running.

## v2.0.0 – v2.1.6 (2026-11-16 – 2026-11-17)
- **Signed Automatic In-App Updates:** Seamless one-click updates via cryptographically verified `.slupd` packages after initial installation.
- **Guided 5-Step Setup Wizard & Workshop Companion:** Smooth first-time setup, Steam health checks, and automatic detection of Project Zomboid and installed mods.

## v1.45.0 – v1.47.0 (2026-11-14 – 2026-11-15)
- **Isolated Launcher Profiles & Profile Wizard:** Run completely separate Solo, Testing, and Multiplayer setups with isolated save/config folders (`-cachedir`) and custom Java runtimes.
- **Mod Update Locks & Workshop Grouping:** Lock individual mods or multi-mod Workshop packs against updates, browse local rollback snapshots, and review Steam changelogs before updating.
- **Windows Installer & Clean Uninstaller:** Dedicated Windows setup with opt-in shortcuts and a clean uninstaller that safely removes Steam update locks on uninstall.

## v1.40.0 – v1.44.0 (2026-11-10 – 2026-11-14)
- **Pre-Flight Mod Manager (`LAUNCHER` Tab):** Visual mod list with thumbnails, load-order sorting, active/inactive toggles, and pre-launch integrity checks.
- **Automatic Local Mod Freeze & Rollback:** Protects subscribed Workshop mods locally so forced Steam updates never break an active savegame.
- **24-Build Game Archive & Steam Update Locks:** Bundled archived manifests covering Build 19 (2013) through Build 42 with isolated build switching and optional Steam game/workshop update locks.
- **Build 42 Workshop Discovery Showcase:** Browse curated Build 42 Workshop picks (*For you*, *Popular*, *Newest*) right inside the launcher.

## v1.35.0 – v1.39.0 (2026-11-07 – 2026-11-10)
- **Automatic Update Checker & Setup Wizard:** Built-in update notifications and guided first-time configuration.
- **1-Click Companion Mod & ZombieBuddy Setup:** Automated health check and one-click installation of the in-game telemetry companion with non-destructive config backups.
- **Frame-Budget Dashboard & Rule-Based Advisor:** Measures per-mod frame cost against a 60 FPS (16.6 ms) budget, separates steady load from one-off spikes, and generates actionable optimization advice.

## v1.28.0 – v1.34.0 (2026-10-31 – 2026-11-06)
- **Error & Runtime Cascade Analysis:** Identifies root-cause mods behind multi-mod crash chains and frame-spike domino effects.
- **30-Second Benchmark Cockpit HUD:** Live in-game countdown overlay tracking FPS, frame-budget spikes, CPU, GPU, and RAM with real-time bar charts.
- **Modern Exportable HTML Diagnostic Report:** Shareable visual performance and error reports with charts for Discord or bug tracking.
- **High-Resolution Mod & Engine Profiling:** Microsecond-level Lua profiling plus engine timing hooks for main logic, rendering, Zombie AI, chunk streaming, and map collision (Build 41 & Build 42).

## v1.22.0 – v1.27.0 (2026-09-22 – 2026-10-04)
- **Live System & Graphics Telemetry:** Added real-time FPS, 1% / 0.1% Low FPS, GPU load, frame jitter, and heap memory monitoring.
- **First Diagnostic Reports & Global Hotkeys:** Exportable session summaries and keyboard shortcuts for quick benchmarking while playing.

## v1.8.0 – v1.14.0 (2026-09-19 – 2026-09-20)
- **First Mod Performance Evaluation Dashboard:** Introduced the dedicated dashboard view to rank mods by runtime cost, errors, and memory usage.
- **Companion Mod Integration (`TelemetrieClient`):** Connected the desktop app to the in-game Java telemetry companion for live per-mod profiling.
- **Themes, Persistent Settings & Built-In Help:** Added Dark/Light mode switching, saved user preferences, sortable tables, and in-app help documentation.

## v1.2.0 – v1.7.4 (2026-09-17 – 2026-09-19)
- **Launch & Stop Project Zomboid from the App:** Start and cleanly close the game directly from the monitor window.
- **Log Search, Filtering & Quick Copy:** Added live search, severity filters, lag log reset on startup, and one-click copy of selected log lines.

## v1.0.2 – v1.1.8 (2026-09-12 – 2026-09-15)
- **Initial Release (`PZLogMonitor.exe`, 219 KB):** The very first version — a lightweight, non-blocking real-time viewer for Project Zomboid's `console.txt` with live error highlighting and early Lua bridge experiments.
