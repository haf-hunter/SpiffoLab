# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.1.0` — ALL BUILDS WITH ALL MODS (MOD TIME MACHINE & CLASSICS), BUILD 41 WIN11 JAVA FIX & GRAALVM-ONLY TUNING**  
> Play Build `41.78.21`, `42.22.2`, `42.23.0`, or Retro builds with matching historical mod releases via 1-click **Load matching build versions** (local `depotcache` + 0-byte public `SpiffoLab-ModIndex` + GitHub/Nexus author archives), discover forgotten gems in **Classics**, fix Build 41's Windows 11 crash via GraalVM or 1-click Temurin 21 LTS, and keep non-GraalVM JRE tuning cleanly guarded.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. JRE Download Helper with Build & Tuning Recommendations
- Guided in-app Java runtime assistant (with SHA-256 verification) providing clear build and tuning recommendations per Project Zomboid version: **GraalVM (25 / 21)** preferred with JVM tuning for Build 42 and Build 41.78, **Eclipse Temurin 21 LTS** as reliable Windows 11 Build 41 fallback, and **Eclipse Temurin 8** for Retro builds (`<= B40`).

### 3. Modder & Developer Convenience
- Automatic 0-byte Workshop upload folder sharing (`Workshop`) inside isolated `-cachedir` profiles so mod creators can test and publish directly from any isolated profile without duplicating files.

---

## Recently Completed (Last 3 Milestones)

- **v3.1.0 — All Builds With All Mods (Mod Time Machine, Public Index, Author Archives & Classics), Build 41 Win11 Java Fix & GraalVM-Only Tuning:** Added 1-click historical mod matching (`Load matching build versions`) powered by local `depotcache`, the 0-byte public `haf-hunter/SpiffoLab-ModIndex` metadata shards, and read-only GitHub/Nexus author archive links; added **Workshop Discovery -> Classics** + live cross-build search; added Build 41 Windows 11 crash protection (preferring GraalVM with tuning, SHA-256-verified Temurin 21 LTS 1-click fallback) plus automatic GraalVM-only JVM tuning lock/cleanup, isolated `reset-mods` protection, and Help Center **Tutorial 14**.

- **v3.0.1 — Reverse Pre-Flight Check (`<= 42.22`), 1-Click `42.22` Compat Patch, Downgrade Safeguards & `Build & Pre-Flight` Guide:** Added bidirectional `<= 42.22` compatibility scanning (ignoring `42.23/` subfolders, flagging hard limits red, warning only on broken `renamedFromId` chains, and offering a reversible 1-click `42.22` compat patch isolated per profile), build-downgrade save warnings in **Game Builds**, an expanded Spotlight Guide + 3-step `Build & Pre-Flight` mini-tour with refreshed 4-language Help Center docs and screenshots, and the clean base anchor for ~3–5 MB `.sld` delta updates from `v3.0.2+`.

- **v3.0.0 — `.NET 10` Platform, Lightweight Delta Updates, Official Build `42.23.0 Stable` & Comic-Spiffo Refresh (`3856297291`):** Upgraded SpiffoLab CC to `.NET 10 LTS` with a new `v3.0.0` Universal Installer (automatic First-Run Update Bootstrap, `~79.7 MB`) and `.sld` delta updates (~3–5 MB for future releases), added official Project Zomboid `42.23.0 Stable` alongside verified `Build 41 (41.78.21)` and `42.22.2` builds (`25` builds total), and refreshed the Companion Mod artwork and Help Center links for Steam Workshop `3856297291`.

For older milestones (`v1.0.2 – v2.18.4`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).