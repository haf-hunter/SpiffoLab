# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.3.2` — WORKSHOP UPDATE-LOOP FIX & BUILD `42.23` SAFEGUARDS**  
> Fixes repeated update alerts on inactive Workshop mods updated via direct download, protects legacy Workshop directory junctions from touching shared Mod-Store slots, and adds Build `42.23` missing-`mod.info` and Lua shim safety guards.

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

- **v3.3.2 — Workshop Update-Loop Fix, Junction Protection & Build `42.23` Safeguards:** Fixed repeated update alerts on inactive Workshop mods after direct downloads, protected legacy Workshop directory junctions from modifying shared Mod-Store slots, added `nil`/empty filename guards to the Build `42.23` Lua shim, and added a Pre-Flight warning for incomplete `42.x` subfolders missing `mod.info`.

- **v3.3.1 — Smart Load Order Hotfix & Release-Binary Audit:** Fixed the `v3.3.0` release-only crash when opening **Smart Load Order** and added automated interface/type verification against obfuscated release builds before publishing.

- **v3.3.0 — Smart Load Order, Mod Collections v2 & Complete Profile Transfer:** Added deterministic dependency/category sorting (11 categories, cycle/conflict detection, dry-run diff preview, 1-click rollback), persistent Global/Profile custom rules, **Mod Load Order Sorter [B42]** (`3423660713`) & preset import/export, shareable Mod Collections / Server Bundles with in-game mod settings (`Lua/` & `mod_storage/`, `.lua` trust notice & opt-out), Profile Wizard collection picker, active-profile `options.ini` inheritance, and Help Center **Tutorial 16** across `EN / DE / ES / PT`.

For older milestones (`v1.0.2 – v3.2.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).