# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.4.2` — ACKNOWLEDGE ALL MOD CHECK NOTICES, PERMANENT PER-ALERT BANNER MUTE & IN-GAME MOD SYNC**  
> Confirm remaining Mod Check notices individually or via **Acknowledge visible**, permanently mute specific live security banners next to **Close**, and keep in-game `default.txt` changes automatically synced with smoother Activity Bar progress and faster non-blocking mod deletion.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. Visual `options.ini` & Mod Settings Editor in SpiffoLab CC
- Edit key Project Zomboid graphics, performance, audio, and display settings — plus installed mod settings (`mods_options.ini`, `ModOptions.ini`, `Lua/`, and `mod_storage/`) — per profile directly inside SpiffoLab CC with automatic backups, safe validation, and direct links to the existing `options.ini` advisor.

### 3. In-App Feedback & Bug Reporting
- Built-in low-friction feedback and bug-report dialog with optional system/build/Java summary and relevant log snippet to speed up troubleshooting.

### 4. Website & Steam Workshop Refresh (Bundled with Fresh Screenshots)
- Coordinated refresh of `spiffolab.com`, `README.md`, and Steam Workshop (`3856297291`) with fresh screenshots from the current workspace.

---

## Recently Completed (Last 3 Milestones)

- **v3.4.2 — Acknowledge All Mod Check Notices, Permanent Live Banner Mute, In-Game Mod Sync & Faster Deletion:** Confirm all remaining Mod Check notices individually or via **Acknowledge visible** (with change detection & reset), permanently mute individual live security banners with **Don't show again** next to **Close** (resettable under **Reviewed / accepted notices**), automatically sync in-game `default.txt` changes across profiles, auto-clear Activity Bar progress, and delete mods asynchronously with hidden-mod & Workshop cleanup.

- **v3.4.1 — Hide Mods & Sub-Modules per Profile (Separate View) & 1-Click `42.x` Subfolder Cleanup:** Per-profile hiding with a strictly separated `Hidden (N)` view and banner (`Restore all to main pool` / `Back to all mods`), active-mod protection with automatic restore when enabled by dependencies/collections/load order/`default.txt`, single and batch controls across list, grid, and Mod Details (`Modules in this package`), plus 1-click profile-local cleanup for incomplete Build `42.x` subfolders with safety snapshots (`EN / DE / ES / PT`).

- **v3.4.0 — Streamlined UI/UX, Inline Mod Details, Cross-Profile Deletion & Build `42.23` Polish:** Compact icon nav, context-sensitive **Simple / Expert** toggle, traffic-light **ZBB** pill, collapsible Live Metrics, bottom **Activity Bar**, cover-grid view, bundled `Filter` popover, multi-select batch actions, 6 inline tools including Mod Details (`Modules in this package`, screenshots, backup multi-delete), cross-profile deletion & `Zomboid\mods` direct-install fix, `ACTIVE (N modules)` package status, transitive conflict/update lock propagation, `GameFile` API detection + reversible **Mark as 42.23-OK**, categorized Mod Check report, flexible `MOD-RADAR` split aligned with `LIVE LOG`, Savegame copy fix, **14-step Spotlight Guide**, and **Tutorial 17**.

For older milestones (`v1.0.2 – v3.3.3`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
