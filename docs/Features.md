# ⭐ Features

Features are grouped by **when they ship**, not just what they do — this is the difference between a wishlist and a real plan.

---

## Phase 1 — MVP (Minimum Viable Product)

Goal: prove the app works, looks good, and is safe. No system-changing actions yet.

| Feature | Description | Risk |
|---|---|---|
| Dashboard | Live CPU, GPU, RAM, Disk, Temperature readout | Low (read-only) |
| Sidebar navigation | Dashboard / Optimizer / Settings / About | None |
| Settings | Theme (dark/light), language stub, startup-with-Windows toggle | Low |
| About | Version, changelog, links (Discord/GitHub/Website) | None |
| Local storage | SQLite for settings persistence | Low |

---

## Phase 2 — Optimizer (Core Value)

Goal: the first feature that actually does something, built on top of the Undo/Recovery system (see `Architecture.md §7`).

| Feature | Description | Risk |
|---|---|---|
| RAM Cleaner | Frees inactive memory | Medium |
| Temp Cleaner | Deletes temp files → app-managed quarantine folder (not permanent delete) | Medium |
| Activity Log / Undo | View & reverse the last N optimizer actions | — (this is the safety net) |
| DNS Flush | Requires UAC prompt, clearly labeled in UI | Medium |
| Startup Optimizer | Enable/disable startup apps, requires UAC prompt | Medium |

**Not in Phase 2:** Registry Cleaner, Cache Cleaner — deferred until the undo system has been tested in production with the safer features above.

---

## Phase 3 — Emulator Optimizer

| Feature | Description |
|---|---|
| BlueStacks detection & optimization | First emulator supported — largest user base |
| MSI App Player, LDPlayer, MuMu, GameLoop | Added one at a time after BlueStacks is stable, based on actual user demand |

---

## Phase 4 — AI Assistant

| Feature | Description |
|---|---|
| Chat interface | Text-based Q&A about PC performance |
| System-aware suggestions | AI reads current Dashboard stats and gives a plain-English recommendation |
| Single AI provider (Gemini) | See `Architecture.md §6` for why only one provider ships at first |

---

## Phase 5 — Packaging & Release

| Feature | Description |
|---|---|
| Windows installer (.exe) | via electron-builder |
| Auto-update | via electron-updater + GitHub Releases |
| Error logging | Local rotating logs |

---

## Future / Post-v1 (Not Scoped Yet)

These stay on the roadmap as vision, but have **no build date** until the above phases ship and get real user feedback:

- Cloud Sync (Supabase)
- Community Profiles / shared configs
- Registry Cleaner
- Driver Updater
- RGB Control
- Game Launcher
- Multi-AI-provider switching
- Mobile companion app
- Benchmark system / performance history graphs

---

## Explicitly Out of Scope

Stated clearly so nobody assumes these are "coming soon":

- macOS / Linux support (Windows-only product, per original vision)
- Tablet support (mentioned as "Future" in original UI.md — no committed date)
- In-app purchases beyond the two tiers defined in `Monetization.md`
