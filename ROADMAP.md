# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v3.2.0` — GUIDED JRE ASSISTANT, RETRO LIVE LOG & 0-BYTE WORKSHOP SHARING**  
> Download and verify the exact Java runtime for every era (**GraalVM 25** for `42.13.0+` & `pzopt`, **GraalVM 25/21** or **Temurin 21 LTS** for `41.78`, **Temurin 8** 64-/32-bit for Retro `B19–B40`), monitor Retro builds live in **`LIVE LOG`**, share your central Workshop upload folder across isolated profiles with 0 extra bytes, and follow the new **Tutorial 15** across `EN / DE / ES / PT`.

---

## Planned & In Progress

### 1. Dedicated Server Operator Suite (Live Monitoring, Handling & Mod/Config Distribution)
- Live server monitoring and operator controls (server logs, tick/TPS and player telemetry, crash/security alerts, and live administration), plus shareable 1-click server bundles distributing required mods, exact load order, target game build, and settings cleanly to players.

### 2. Visual `options.ini` Editor in SpiffoLab CC
- Edit key Project Zomboid graphics, performance, audio, and display settings per profile directly inside SpiffoLab CC — with automatic backups, safe validation, and direct links to the existing `options.ini` advisor.

### 3. Streamlined Layout & Shorter Click Paths (First-Time User Focus)
- Declutter layouts across core tabs, reduce visual density, and shorten common workflows so both new and veteran players find key actions effortlessly.

---

## Recently Completed (Last 3 Milestones)

- **v3.2.0 — Guided JRE Assistant, Retro Live Log & Monitoring, and 0-Byte Workshop Sharing:** Added the era-filtered JRE Assistant (SHA-256 verified downloads for **GraalVM 25**, **GraalVM 21 LTS**, **Temurin 21 LTS**, and **Temurin 8** 64-/32-bit) across `TUNING`, `Settings -> Launcher`, and Profile Wizard Step 1; enforced exact Java 25 requirements for `42.13.0+` and `pzopt`; added Retro `B19–B40` **`LIVE LOG`** streaming, active process monitoring, and safe 32-bit heap caps; enabled automatic 0-byte Workshop upload sharing in isolated profiles; and added Help Center **Tutorial 15** with 4 fresh screenshots across `EN / DE / ES / PT`.

- **v3.1.0 — All Builds With All Mods (Mod Time Machine, Public Index, Author Archives & Classics), Build 41 Win11 Java Fix & GraalVM-Only Tuning:** Added 1-click historical mod matching (`Load matching build versions`) powered by local `depotcache`, the 0-byte public `haf-hunter/SpiffoLab-ModIndex` metadata shards, and read-only GitHub/Nexus author archive links; added **Workshop Discovery -> Classics** + live cross-build search; added Build 41 Windows 11 crash protection (preferring GraalVM with tuning, SHA-256-verified Temurin 21 LTS 1-click fallback) plus automatic GraalVM-only JVM tuning lock/cleanup, isolated `reset-mods` protection, and Help Center **Tutorial 14**.

- **v3.0.1 — Reverse Pre-Flight Check (`<= 42.22`), 1-Click `42.22` Compat Patch, Downgrade Safeguards & `Build & Pre-Flight` Guide:** Added bidirectional `<= 42.22` compatibility scanning (ignoring `42.23/` subfolders, flagging hard limits red, warning only on broken `renamedFromId` chains, and offering a reversible 1-click `42.22` compat patch isolated per profile), build-downgrade save warnings in **Game Builds**, an expanded Spotlight Guide + 3-step `Build & Pre-Flight` mini-tour with refreshed 4-language Help Center docs and screenshots, and the clean base anchor for ~3–5 MB `.sld` delta updates from `v3.0.2+`.

For older milestones (`v1.0.2 – v3.0.0`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).