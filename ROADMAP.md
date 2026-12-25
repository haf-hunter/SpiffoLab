# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.3.0` — SMART LOAD ORDER & COMPLETE PROFILE/COLLECTION TRANSFER**  
> Automatically sort active mods with custom rules and **Mod Load Order Sorter [B42]** (`3423660713`) import, save complete setups (exact load order, rules, in-game mod settings & sandbox presets) as Mod Collections or Server Bundles, and transfer them straight into new profiles with inherited `options.ini` settings — built to breeze through build pauses and game updates.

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

- **v3.3.0 — Smart Load Order, Mod Collections v2 & Complete Profile Transfer:** Added deterministic dependency/category sorting (11 categories, cycle/conflict detection, dry-run diff preview, 1-click rollback), persistent Global/Profile custom rules, **Mod Load Order Sorter [B42]** (`3423660713`) & preset import/export, shareable Mod Collections / Server Bundles with in-game mod settings (`Lua/` & `mod_storage/`, `.lua` trust notice & opt-out), Profile Wizard collection picker, active-profile `options.ini` inheritance, and Help Center **Tutorial 16** across `EN / DE / ES / PT`.

- **v3.2.1 — Build `42.23+` Central Mod-Store Compatibility Fix (0-Byte NTFS Hardlinks):** Switched all Central Mod-Store profile links from directory junctions to 0-byte NTFS file hardlinks to prevent Build `42.23+` prefix errors (including tile geometry and depthmap mods), added automatic self-healing for existing profiles on scan or game launch, and kept rollbacks, marker sync, and the Storage Cleanup Wizard fully isolated across profiles.

- **v3.2.0 — Guided JRE Assistant, Retro Live Log & Monitoring, and 0-Byte Workshop Sharing:** Added the era-filtered JRE Assistant (SHA-256 verified downloads for **GraalVM 25**, **GraalVM 21 LTS**, **Temurin 21 LTS**, and **Temurin 8** 64-/32-bit) across `TUNING`, `Settings -> Launcher`, and Profile Wizard Step 1; enforced exact Java 25 requirements for `42.13.0+` and `pzopt`; added Retro `B19–B40` **`LIVE LOG`** streaming, active process monitoring, and safe 32-bit heap caps; enabled automatic 0-byte Workshop upload sharing in isolated profiles; and added Help Center **Tutorial 15** with 4 fresh screenshots across `EN / DE / ES / PT`.

For older milestones (`v1.0.2 – v3.1.0`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).