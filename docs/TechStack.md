# 🛠 Tech Stack

App (Electron)
- React + Vite (renderer/UI)
- Electron (desktop shell + main process = backend, no separate Express server — see Architecture.md §1)
- Tailwind CSS
- TypeScript
- SQLite (local data, via better-sqlite3)

Website (separate project, website/)
- Next.js
- Vercel (deployment)

Database
- SQLite (local, v1)
- Supabase (cloud, Future — v3+, replaces earlier Firebase-or-Supabase indecision)

AI
- Gemini (MVP — single provider, see Architecture.md §6)
- Claude, ChatGPT (Future — behind a swappable provider interface, not built in v1)

Version Control
- Git
- GitHub (also hosts release builds for auto-update, see Architecture.md §10)

Design
- Figma

IDE
- VS Code

Language
- TypeScript

Package Manager
- npm

Packaging
- electron-builder (installer)
- electron-updater (auto-update)
- electron-log (error logging)
