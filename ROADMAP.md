# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.3.1` — SMART LOAD ORDER HOTFIX & COMPLETE PROFILE/COLLECTION TRANSFER**  
> Fixes the **Smart Load Order** crash from `v3.3.0` and keeps automatic dependency/category sorting, **Mod Load Order Sorter [B42]** (`3423660713`) import, complete Mod Collection / Server Bundle transfer, and active-profile `options.ini` inheritance ready for build pauses and game updates.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. Visual `options.ini` & Mod Settings Editor in SpiffoLab CC
- Edit key Project Zomboid graphics, performance, audio, and display settings — plus installed mod settings (`mods_options.ini`, `ModOptions.ini`, `Lua/`, and `mod_storage/`) — per profile directly inside SpiffoLab CC with automatic backups, safe validation, and direct links to the existing `options.ini` advisor.

### 3. Streamlined Layout & Shorter Click Paths (First-Time User Focus)
- Declutter layouts across core tabs, reduce visual density, and shorten common workflows so both new and veteran players find key actions effortlessly.

---

## Recently Completed (Last 3 Milestones)

- **v3.3.1 — Smart Load Order Hotfix & Release-Binary Audit:** Fixed the `v3.3.0` release-only crash when opening **Smart Load Order** and added automated interface/type verification against obfuscated release builds before publishing.

- **v3.3.0 — Smart Load Order, Mod Collections v2 & Complete Profile Transfer:** Added deterministic dependency/category sorting (11 categories, cycle/conflict detection, dry-run diff preview, 1-click rollback), persistent Global/Profile custom rules, **Mod Load Order Sorter [B42]** (`3423660713`) & preset import/export, shareable Mod Collections / Server Bundles with in-game mod settings (`Lua/` & `mod_storage/`, `.lua` trust notice & opt-out), Profile Wizard collection picker, active-profile `options.ini` inheritance, and Help Center **Tutorial 16** across `EN / DE / ES / PT`.

- **v3.2.1 — Build `42.23+` Central Mod-Store Compatibility Fix (0-Byte NTFS Hardlinks):** Switched all Central Mod-Store profile links from directory junctions to 0-byte NTFS file hardlinks to prevent Build `42.23+` prefix errors (including tile geometry and depthmap mods), added automatic self-healing for existing profiles on scan or game launch, and kept rollbacks, marker sync, and the Storage Cleanup Wizard fully isolated across profiles.

For older milestones (`v1.0.2 – v3.2.0`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).