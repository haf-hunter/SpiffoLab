# SpiffoLab CC — Roadmap

Here is what we are working on next for **SpiffoLab CC** (Project Zomboid Build 41 & Build 42).  
Have a feature request or bug report? Open an issue anytime in our [Issue Tracker](https://github.com/haf-hunter/SpiffoLab/issues).

---

> [!NOTE]
> **NOW AVAILABLE IN `v2.18.2` — RELIABLE `pzopt` PROFILE SWITCHING, MAXIMIZED LAYOUT & INSTANT STARTUP**  
> Consistent `No Profile` build tracking and atomic `PZ_Optimization` (`pzopt`) profile switching with clean Vanilla fallback, maximized startup with a clip-free `START` layout, and instant preloaded custom themes with lazy WebView2 startup are now live in SpiffoLab CC `v2.18.2`.

---

## Planned & In Progress

### 1. Mod Update Dismiss & Quick Filter for Newly Installed Mods
- Skip individual Steam Workshop mod updates without permanently locking them (only notifying again when a newer update releases), and add a one-click filter pill for newly installed mods across Steam Workshop and *For You*.

### 2. Smaller Incremental In-App Updates
- Streamline future in-app updates so regular releases only transfer changed files (~3–15 MB) instead of the full desktop runtime bundle.

---

## Recently Completed (Last 3 Milestones)

- **v2.18.2 — Reliable `pzopt` Profile Switching, Maximized Startup & Instant Theme Launch:** Persisted `No Profile` build state consistently, resolved `pzopt` target builds automatically on profile switches with clean Vanilla fallback and atomic abort on failed build restores (fully localized across `EN / DE / ES / PT`), defaulted startup to maximized (`1360x860` restore) with a scrollable, non-clipping `START` view, eliminated the default-theme flash by preloading custom themes, fonts, and language before window creation, and moved heavy WebView2 panels to lazy on-demand initialization.

- **v2.18.1 — Header Update Pill, Collision-Free Guide Updates & Streamlined In-Game Welcome (`TelemetrieClient v2.1.10`):** Added a clickable **`Update`** pill to the top header with live `%` / MB download progress and automatic retry on brief network timeouts, integrated live update checks into the interactive **Spotlight Guide** without colliding prompts (even if skipped early), refreshed the 4-language Help Center (`Onboarding`, `Settings`, `First-Time Setup`), and updated the in-game `TelemetrieClient` welcome dialog to open the 2-minute Steam Setup Guide inside the Steam Overlay across `EN / DE / ES / PT`.

- **v2.18.0 — Interactive In-App Spotlight Walkthrough, Guided `Simple | Expert` Modes & 1-Click `pzopt` Setup:** Replaced the modal first-run wizard with an interactive live-UI Spotlight Guide (choosing Beginner vs. Expert mode up front, configuring Language, Color Theme, Font & UI Scaling, and Telemetry inside `Settings`, then walking through every main tab plus quick topic mini-tours from `START`, `Settings`, and the `?` Help Center), and added a synced **Simple vs. Expert** toggle across both **`TUNING`** and **`+ New Profile`** with playstyle cards and **1-click `With PZ_Optimization (pzopt)`** conflict-free setup.

For older milestones (`v1.0.2 – v2.17.0`) and the full version-by-version history, see [CHANGELOG.md](CHANGELOG.md).
