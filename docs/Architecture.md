# 🏗️ EXHAUSTERZZ HUB — Architecture

Version: 2.0 (Revised)
Status: Approved for development

---

## 1. Tech Stack (Final)

| Layer | Technology | Notes |
|---|---|---|
| Desktop shell | **Electron** | Gives the web UI access to the Windows OS (files, processes, registry). |
| UI framework | **React + Vite** | Vite replaces Next.js inside the app. Next.js is a web-server framework — Electron apps run locally with no server, so Next.js adds cost with no benefit here. |
| Styling | **Tailwind CSS** | Unchanged. |
| Language | **TypeScript** | Unchanged — catches bugs before runtime, important since this app touches the OS. |
| Local database | **SQLite** (via `better-sqlite3`) | Stores settings, logs, undo history. Works fully offline. |
| Cloud database (v3+, not MVP) | **Supabase** | Firebase removed to avoid maintaining two competing cloud backends. Supabase chosen because it's Postgres-based (easier to query/report on later) and has a generous free tier. |
| AI provider (MVP) | **One provider — Gemini API** | OpenAI/Claude kept as future options, not built in v1. Reason in §6. |
| Packaging | **electron-builder** | Builds the Windows installer (`.exe`). |
| Website (landing/download/docs) | **Next.js** | Next.js is correctly used here — a real website needs SEO and server rendering. This is a **separate project** from the app itself. |

> **Why the change from the original docs:** the original architecture had Next.js *and* a separate Express.js backend *and* Electron all in the same app. That's three overlapping runtimes doing overlapping jobs. Electron's "main process" already **is** a Node.js backend — a second Express server would just be a second app to run, secure, and debug for no added capability at MVP stage.

---

## 2. Two Processes — What They Are

Every Electron app has exactly two kinds of process running at once. Understanding this is the most important architectural concept in this whole project.

- **Main process** — plain Node.js. Runs in the background, has full OS access (files, registry, system commands). There is only **one** main process. This is your "backend."
- **Renderer process** — a Chrome browser window running your React UI. This is your "frontend." It has **no direct OS access** — that's a deliberate security boundary, not a limitation.

They talk to each other through **IPC (Inter-Process Communication)** — a message-passing channel. Example: the Dashboard (renderer) can't read CPU usage directly; it sends an IPC message asking the main process to read it, and the main process sends the answer back.

```
React UI (renderer)  --- IPC message --->  Node.js (main process)  ---> Windows OS
React UI (renderer)  <-- IPC response ---  Node.js (main process)  <--- Windows OS
```

Full channel list is documented in `API.md`.

---

## 3. Software Flow

```
User Opens App
      ↓
Splash Screen (Electron loads main window)
      ↓
Main process checks: SQLite DB exists? → create if first run
      ↓
Renderer (Dashboard) requests system info via IPC
      ↓
Main process reads CPU/RAM/GPU/Disk (native Node modules)
      ↓
Dashboard renders live data
      ↓
User clicks "Optimize" → Renderer sends IPC action request
      ↓
Main process: (a) logs the action to SQLite for undo, (b) performs the action
      ↓
Main process sends result back → UI shows success/failure
```

---

## 4. Folder Structure

```
EXHAUSTERZZ-HUB/
├── src/
│   ├── main/                       # Node.js side — the real backend
│   │   ├── index.ts                 # App entry: creates the window
│   │   ├── ipc/                      # One handler file per feature
│   │   │   ├── systemInfo.ipc.ts
│   │   │   ├── optimizer.ipc.ts
│   │   │   ├── emulator.ipc.ts
│   │   │   └── ai.ipc.ts
│   │   ├── services/                  # Actual logic — no Electron code here (testable)
│   │   │   ├── systemInfoService.ts
│   │   │   ├── optimizerService.ts
│   │   │   ├── emulatorService.ts
│   │   │   ├── aiService.ts
│   │   │   └── db.ts                    # SQLite connection + queries
│   │   ├── logger/                     # Error logging (see §8)
│   │   │   └── logger.ts
│   │   ├── updater/                    # Auto-update (see §7)
│   │   │   └── autoUpdater.ts
│   │   └── preload.ts                  # Security bridge — see §5
│   │
│   ├── renderer/                    # React app — the UI
│   │   ├── pages/                     # Dashboard.tsx, Optimizer.tsx, Settings.tsx...
│   │   ├── components/                 # Sidebar, Card, Button, Modal...
│   │   ├── hooks/                      # useSystemInfo(), useOptimizer()...
│   │   ├── styles/
│   │   └── App.tsx
│   │
│   └── shared/                      # Types/constants used by BOTH sides
│       ├── ipcChannels.ts             # Single source of truth for channel names
│       └── types.ts
│
├── assets/                          # icons, logo, fonts
├── website/                         # Separate Next.js project (landing/download)
├── docs/
├── build/                           # electron-builder config, icons, installer assets
├── tests/
├── package.json
└── tsconfig.json
```

---

## 5. Windows Administrator Permissions

Several planned features **require Administrator rights** on Windows — this was missing from the original docs and directly affects how the app is built and installed.

| Feature | Needs Admin? | Why |
|---|---|---|
| Reading CPU/RAM/GPU/Disk usage | ❌ No | Read-only system info is available to any user. |
| RAM Cleaner, Temp Cleaner | ⚠️ Partial | Can clean the *current user's* temp files without admin. Cleaning shared/system temp folders needs admin. |
| DNS Flush | ✅ Yes | `ipconfig /flushdns` requires elevated rights. |
| Startup Optimizer | ✅ Yes | Editing startup entries (registry/Task Scheduler) requires admin. |
| Registry Cleaner (future) | ✅ Yes | Always requires admin. Highest-risk feature in the whole app. |
| Emulator settings detection/read | ❌ No | Reading config files doesn't need admin. |
| Emulator settings write | ⚠️ Depends | Depends on where the emulator stores its config. |

**Implementation approach:**
- The app itself launches **without** admin rights (better first impression, fewer UAC prompts).
- Only when the user clicks an action that needs elevation, trigger a **UAC prompt for that single action** (via a small elevated helper process), not for the whole app.
- Every elevated action is logged (who/what/when) to the undo log described in §6.
- The UI must **clearly label** which buttons will trigger a UAC prompt, so users aren't surprised.

---

## 6. Security Model

Original docs claimed "No Malware, No Data Collection" as a bullet point with no supporting design. Here's the actual design that backs that claim:

- **Context isolation is mandatory.** The renderer (UI) never gets direct Node.js/OS access. All access goes through `preload.ts`, which exposes a **whitelisted, narrow API** (e.g. `window.exhausterzz.cleanTempFiles()`), not raw Node.js.
- **No remote code execution.** The renderer never runs code fetched from the internet. All UI code ships inside the app.
- **Principle of least privilege.** The app requests admin rights per-action, not globally (see §5).
- **No background data collection by default.** No telemetry ships in v1. If analytics are added later, it must be **opt-in**, disclosed in Settings, and documented in a real privacy policy — not just a docs bullet point.
- **AI feature data handling.** When the AI Assistant is used, only the specific question/system snippet the user sends is transmitted to the AI provider (Gemini). This must be disclosed in-app before first use ("Your message and basic system info will be sent to Google's Gemini API to generate a response").
- **Code signing (required before public release).** Windows Defender and antivirus software flag unsigned apps that touch the registry/startup as suspicious — often as a false-positive "PUP" (Potentially Unwanted Program). An **Authenticode code-signing certificate** is a hard requirement before distributing to real users, not a nice-to-have. Budget ~₹15,000–25,000/year. Until then, distribute only to a small trusted testing group.

---

## 7. Undo / Recovery System

This was entirely missing from the original docs, despite the Optimizer module deleting files and changing system settings — the single highest-risk part of the product.

**Design:**
- Every optimizer action writes a row to a local SQLite table (`action_log`, schema in `Database.md`) **before** performing the action.
- For **file deletions**: files aren't permanently deleted — they're moved to a hidden app-managed folder (`%APPDATA%/ExhausterzzHub/quarantine/`) for 7 days before permanent removal. This mirrors how a Recycle Bin works, but scoped to this app.
- For **setting changes** (DNS, startup entries): the previous value is recorded, and a "Restore Previous Settings" button appears in the action log.
- The user can view a full history under **About → Activity Log** and undo any single action.
- No undo is offered for registry edits until that feature ships with its own tested backup/restore mechanism — this is why Registry Cleaner stays in "Future," not MVP.

---

## 8. Error Logging

- All main-process errors are caught and written to a local rotating log file: `%APPDATA%/ExhausterzzHub/logs/app.log`.
- Logs never leave the device by default (matches the "no data collection" security claim in §6).
- Log levels: `INFO` (normal actions), `WARN` (recoverable issues), `ERROR` (failed action, shown to user with a friendly message + "View technical details" expandable section).
- Logs auto-rotate: keep the last 5 files, ~5MB each, delete older ones automatically.
- Recommended library: `electron-log` (handles rotation and main/renderer logging in one place).

---

## 9. Crash Reporting

- **v1 (MVP):** No third-party crash reporting service. Keep it simple — local error logs (§8) are enough for a small testing group where you can ask users directly for their log file.
- **v2+ (once there are real external users):** Add `electron-crash-reporter` or **Sentry** (has a free tier) to catch full app crashes (not just handled errors). This must be **opt-in** and disclosed, consistent with the "no data collection by default" principle.
- Reasoning for delaying this: crash reporting infrastructure is wasted effort while the app is only being tested by you/a small group who can just send you the log file directly.

---

## 10. Auto-Update Strategy

- Use **`electron-updater`** with releases published via **GitHub Releases** (free, and you're already using GitHub).
- Update flow: app checks GitHub Releases on startup → if a newer version exists, downloads in the background → prompts user "Restart to update" (never force-restarts mid-session).
- **Versioning:** Semantic Versioning (`MAJOR.MINOR.PATCH`) — e.g. `0.1.0` for first MVP build. Breaking/major redesigns bump MAJOR, new features bump MINOR, bug fixes bump PATCH.
- Once code signing (§6) is in place, signed updates prevent a tampered update from being installed — important for a security-sensitive app like this one.
- Not needed until Phase 5 (Packaging) — no point building an updater before there's a v1 to update *to*.

---

## 11. Future Architecture (Post-MVP)

Unchanged in direction from the original vision, sequenced realistically:

```
Stable MVP (local-only)
      ↓
Supabase Auth + Cloud Sync (settings backup across devices)
      ↓
Community Profiles (shared optimizer presets)
      ↓
Plugin System (third-party emulator/game modules)
```
