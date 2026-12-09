# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v2.16.0` — ACTIVE CRASH SHIELD, MOD SECURITY SCANNING & PLAIN-LANGUAGE RISK GUIDE**  
> Full in-game crash protection (`ZBB`), pre-launch & runtime mod security scanning with plain-language risk explanations, cryptographic framework verification, and 1-click **Mark as reviewed** acknowledgements with automatic update re-alerts are now live in SpiffoLab CC `v2.16.0`.

---

## Planned & In Progress

### 1. Smarter Diagnostic Reports & Share Profiles
- Redesign the `REPORT` view and exported reports into a crisp summary with expandable detail sections instead of one long wall of data, merging related insights (benchmark, bottleneck cause, engine advice, mod impact, Pre-Flight inspection findings, and Bytecode Integrity) into cleaner visual cards.
- Add purpose-built share profiles — such as a compact **Forum / Performance Comparison** view and a focused **Mod Developer / Bug Report** bundle covering selected mods, interactions, and crash traces.

---

## Recently Completed (Last 3 Milestones)

- **v2.16.0 — Crash Shield, Mod Security Scanning & Plain-Language Risk Guide:** Deeper in-game crash protection (`ZBB`) with the clickable header traffic light, `ZBB-SCHUTZ` filters in both `LIVE LOG` and `MOD-RADAR`, static and runtime mod security scanning with plain-language risk explanations, cryptographic framework verification, persistent 1-click **Mark as reviewed** acknowledgements with automatic update change detection, **Open in Report** export bridge, and Help Center **Tutorial 12** across all 4 languages.

- **v2.15.2 — Live Drive / SSD Metrics, Isolated Mod-Radar Fix & Build 42 Depthmap Hardlinks:** Added real-time **Disk I/O (MB/s)** (active by default) and optional **SSD / Disk (% Active Time)** live metrics, fixed Mod-Radar mod attribution for isolated `-cachedir` profiles and the Central Mod-Store, and switched `media/depthmaps/` Store mods automatically to 0-byte NTFS file hardlinks with self-healing for existing profiles.

- **v2.15.0 – v2.15.1 — Build `42.23` (`ModStorage`) Compatibility Traffic Light, Reversible 1-Click Mod Upgrade, Profile Wizard Auto-Patch & Multi-Mod Package Updates:** Target-build-aware compatibility scanning (Green / Yellow / Red) directly inside **Verification / Report** (plus on-demand check for `42.21`/`42.22` profiles), reversible 1-click and batch `42.23/` compatibility overlays strictly isolated to the active profile with automatic **`Pre-42.23-Patch`** rollback snapshots, optional config migration into `mod_storage`, official author-update detection, ready-to-copy Workshop author notes (plus warned Expert ID repair), automated `42.23` pre-patching in the **Profile Wizard**, bundle-wide multi-module Workshop updates & package locks, `TelemetrieClient v2.1.7` native `ModStorage` support, and **Tutorial 11** with 4 new screenshots across all 4 languages.

For older milestones (`v1.0.2 – v2.14.1`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
