# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v2.17.0` — REDESIGNED REPORT CENTER, 5 SHARE PROFILES & CROSS-PROFILE A/B BENCHMARKS**  
> A compact 4-axis Executive Summary, 5 purpose-built export profiles (including Discord <= 1,950-char copy and Bytecode Integrity), configurable benchmarks (`60s` default / `15–600s`), cross-profile & cross-build `Run A vs. Run B` comparison, and Help Center **Tutorial 13** are now live in SpiffoLab CC `v2.17.0`.

---

## Planned & In Progress

### 1. Direct In-Game Workshop Setup Notice
- Update the optional in-game reminder when the desktop app is not installed yet so players can jump straight to the Steam Workshop page cleanly across all 4 languages.

### 2. Smaller Incremental In-App Updates
- Streamline future in-app updates so regular releases only transfer changed files (~3–15 MB) instead of the full desktop runtime bundle.

---

## Recently Completed (Last 3 Milestones)

- **v2.17.0 — Report Center Overhaul, 5 Share Profiles & Cross-Profile A/B Benchmarking:** Redesigned the `REPORT` hub around a 4-axis Executive Summary (*Stability*, *Frame Pacing*, *Mod Efficiency*, *Bytecode Integrity*) with collapsible detail accordions, 5 share profiles (*Full / Archive*, *Forum / Performance Comparison*, *Developer / Bug Report*, *Discord Summary <= 1,950 chars*, *Bytecode Integrity* + direct Verification export), configurable `15–600s` benchmarks (`60s` default), cross-profile & cross-build `Baseline` vs. `vs. Run` comparison with linear frametime deltas, offline SVG charts, Companion Mod `v2.1.9` precision timing, and Help Center **Tutorial 13** across all 4 languages.

- **v2.16.0 — Crash Shield, Mod Security Scanning & Plain-Language Risk Guide:** Deeper in-game crash protection (`ZBB`) with the clickable header traffic light, `ZBB-SCHUTZ` filters in both `LIVE LOG` and `MOD-RADAR`, static and runtime mod security scanning with plain-language risk explanations, cryptographic framework verification, persistent 1-click **Mark as reviewed** acknowledgements with automatic update change detection, **Open in Report** export bridge, and Help Center **Tutorial 12** across all 4 languages.

- **v2.15.2 — Live Drive / SSD Metrics, Isolated Mod-Radar Fix & Build 42 Depthmap Hardlinks:** Added real-time **Disk I/O (MB/s)** (active by default) and optional **SSD / Disk (% Active Time)** live metrics, fixed Mod-Radar mod attribution for isolated `-cachedir` profiles and the Central Mod-Store, and switched `media/depthmaps/` Store mods automatically to 0-byte NTFS file hardlinks with self-healing for existing profiles.

For older milestones (`v1.0.2 – v2.15.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
