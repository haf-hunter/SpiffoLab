# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.3.3` — `ZBB v1.4.1` BUILD `42.23+` `zdk` FIX & AUTOMATIC REFRESH**  
> Bundles **ZombieBuddyBridge (ZBB) `v1.4.1`**, fixing `zdk` (`NoSuchFieldError` / Kahlua `Double` boxing on `Prototype.origin`), unifying the in-game watermark to `1.4.1`, and safely refreshing SpiffoLab-managed `ZombieBuddy.jar` installs when the game is closed.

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

- **v3.3.3 — `ZBB v1.4.1` (`zdk` / `Prototype.origin` Fix & Unified Watermark) + Automatic Safe Refresh:** Updated bundled **ZombieBuddyBridge (ZBB)** to `v1.4.1` for Build `42.23+` (`Prototype.origin` reflection + Kahlua `Double` boxing + unified `1.4.1` watermark/scanners) and added automatic safe refreshes for SpiffoLab-managed `ZombieBuddy.jar` installs while leaving upstream/third-party JARs untouched.

- **v3.3.2 — Workshop Update-Loop Fix, Junction Protection & Build `42.23` Safeguards:** Fixed repeated update alerts on inactive Workshop mods after direct downloads, protected legacy Workshop directory junctions from modifying shared Mod-Store slots, added `nil`/empty filename guards to the Build `42.23` Lua shim, and added a Pre-Flight warning for incomplete `42.x` subfolders missing `mod.info`.

- **v3.3.1 — Smart Load Order Hotfix & Release-Binary Audit:** Fixed the `v3.3.0` release-only crash when opening **Smart Load Order** and added automated interface/type verification against obfuscated release builds before publishing.

For older milestones (`v1.0.2 – v3.3.0`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).