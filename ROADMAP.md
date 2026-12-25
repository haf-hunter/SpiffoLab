# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.2.1` — BUILD `42.23+` CENTRAL MOD-STORE HARDLINK FIX**  
> All Central Mod-Store links in your profiles now use 0-byte NTFS file hardlinks (with automatic self-healing on scan or game launch) to prevent Build `42.23+` prefix errors while keeping zero extra disk usage — building on `v3.2.0`'s Guided JRE Assistant, Retro Live Log, and 0-byte Workshop sharing.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. Visual `options.ini` Editor in SpiffoLab CC
- Edit key Project Zomboid graphics, performance, audio, and display settings per profile directly inside SpiffoLab CC — with automatic backups, safe validation, and direct links to the existing `options.ini` advisor.

### 3. Streamlined Layout & Shorter Click Paths (First-Time User Focus)
- Declutter layouts across core tabs, reduce visual density, and shorten common workflows so both new and veteran players find key actions effortlessly.

### 4. Automated Mod Load-Order Sorting (Smart Load Order)
- Deterministic dependency- and category-based load-order sorting (`require`, `loadAfter`/`loadBefore`, Frameworks, Maps, Content, Patches) with cycle and conflict detection, dry-run diff preview, manual pin overrides, and 1-click rollback.

---

## Recently Completed (Last 3 Milestones)

- **v3.2.1 — Build `42.23+` Central Mod-Store Compatibility Fix (0-Byte NTFS Hardlinks):** Switched all Central Mod-Store profile links from directory junctions to 0-byte NTFS file hardlinks to prevent Build `42.23+` prefix errors (including tile geometry and depthmap mods), added automatic self-healing for existing profiles on scan or game launch, and kept rollbacks, marker sync, and the Storage Cleanup Wizard fully isolated across profiles.

- **v3.2.0 — Guided JRE Assistant, Retro Live Log & Monitoring, and 0-Byte Workshop Sharing:** Added the era-filtered JRE Assistant (SHA-256 verified downloads for **GraalVM 25**, **GraalVM 21 LTS**, **Temurin 21 LTS**, and **Temurin 8** 64-/32-bit) across `TUNING`, `Settings -> Launcher`, and Profile Wizard Step 1; enforced exact Java 25 requirements for `42.13.0+` and `pzopt`; added Retro `B19–B40` **`LIVE LOG`** streaming, active process monitoring, and safe 32-bit heap caps; enabled automatic 0-byte Workshop upload sharing in isolated profiles; and added Help Center **Tutorial 15** with 4 fresh screenshots across `EN / DE / ES / PT`.

- **v3.1.0 — All Builds With All Mods (Mod Time Machine, Public Index, Author Archives & Classics), Build 41 Win11 Java Fix & GraalVM-Only Tuning:** Added 1-click historical mod matching (`Load matching build versions`) powered by local `depotcache`, the 0-byte public `haf-hunter/SpiffoLab-ModIndex` metadata shards, and read-only GitHub/Nexus author archive links; added **Workshop Discovery -> Classics** + live cross-build search; added Build 41 Windows 11 crash protection (preferring GraalVM with tuning, SHA-256-verified Temurin 21 LTS 1-click fallback) plus automatic GraalVM-only JVM tuning lock/cleanup, isolated `reset-mods` protection, and Help Center **Tutorial 14**.

For older milestones (`v1.0.2 – v3.0.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).