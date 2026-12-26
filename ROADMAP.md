# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.4.0` — STREAMLINED UI/UX, INLINE MOD DETAILS, CROSS-PROFILE DELETE & BUILD `42.23` POLISH**  
> Introduces compact icon navigation, a cover-grid mod library, long-press multi-select, unified inline Mod Details with screenshots and **Modules in this package** toggles, cross-profile deletion with preview, multi-module status clarity, lock propagation, `GameFile` API detection, reversible **Mark as 42.23-OK**, a 14-step Spotlight Guide, and **Tutorial 17**.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. Visual `options.ini` & Mod Settings Editor in SpiffoLab CC
- Edit key Project Zomboid graphics, performance, audio, and display settings — plus installed mod settings (`mods_options.ini`, `ModOptions.ini`, `Lua/`, and `mod_storage/`) — per profile directly inside SpiffoLab CC with automatic backups, safe validation, and direct links to the existing `options.ini` advisor.

### 3. Hide Unwanted Mods & Submodules
- Allow hiding unwanted mods or unused submodules per profile (including a filter toggle to reveal/restore hidden entries and batch hiding via multi-select).

### 4. In-App Feedback & Bug Reporting
- Built-in low-friction feedback and bug-report dialog with optional system/build/Java summary and relevant log snippet to speed up troubleshooting.

### 5. Website & Steam Workshop Refresh (Bundled with Fresh `v3.4.0` Screenshots)
- Coordinated refresh of `spiffolab.com`, `README.md`, and Steam Workshop (`3856297291`) with fresh screenshots from the new workspace.

---

## Recently Completed (Last 3 Milestones)

- **v3.4.0 — Streamlined UI/UX, Inline Mod Details, Cross-Profile Deletion & Build `42.23` Polish:** Compact icon nav, context-sensitive **Simple / Expert** toggle, traffic-light **ZBB** pill, collapsible Live Metrics, bottom **Activity Bar**, cover-grid view, bundled `Filter` popover, multi-select batch actions, 6 inline tools including Mod Details (`Modules in this package`, screenshots, backup multi-delete), cross-profile deletion & `Zomboid\mods` direct-install fix, `ACTIVE (N modules)` package status, transitive conflict/update lock propagation, `GameFile` API detection + reversible **Mark as 42.23-OK**, categorized Mod Check report, flexible `MOD-RADAR` split aligned with `LIVE LOG`, Savegame copy fix, **14-step Spotlight Guide**, and **Tutorial 17**.

- **v3.3.3 — `ZBB v1.4.1` (`zdk` / `Prototype.origin` Fix & Unified Watermark) + Automatic Safe Refresh:** Updated bundled **ZombieBuddyBridge (ZBB)** to `v1.4.1` for Build `42.23+` (`Prototype.origin` reflection + Kahlua `Double` boxing + unified `1.4.1` watermark/scanners) and added automatic safe refreshes for SpiffoLab-managed `ZombieBuddy.jar` installs while leaving upstream/third-party JARs untouched.

- **v3.3.2 — Workshop Update-Loop Fix, Junction Protection & Build `42.23` Safeguards:** Fixed repeated update alerts on inactive Workshop mods after direct downloads, protected legacy Workshop directory junctions from modifying shared Mod-Store slots, added `nil`/empty filename guards to the Build `42.23` Lua shim, and added a Pre-Flight warning for incomplete `42.x` subfolders missing `mod.info`.

For older milestones (`v1.0.2 – v3.3.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
