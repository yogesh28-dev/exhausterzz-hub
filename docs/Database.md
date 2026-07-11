# 🗄️ Database

## Overview

- **v1 (MVP → Phase 4):** SQLite, fully local, single file at `%APPDATA%/ExhausterzzHub/data.db`. No user accounts, no internet required.
- **v3+ (Future):** Supabase (Postgres) for cloud sync — mirrors the local schema, adds a `user_id` column to every table for multi-device sync. Not built until Phase 6+.

SQLite was kept (matches original docs) because it needs zero setup, works fully offline, and is the standard choice for Electron apps that store local state.

---

## Schema (v1 — Local SQLite)

### `settings`
Key-value store for app preferences. Simple by design — avoids a rigid schema for things that change often.

| Column | Type | Notes |
|---|---|---|
| `key` | TEXT (PK) | e.g. `"theme"`, `"language"`, `"start_with_windows"` |
| `value` | TEXT | Stored as string, parsed by type on read |
| `updated_at` | DATETIME | |

---

### `action_log`
The undo/recovery system's backbone (`Architecture.md §7`). Every optimizer action creates one row **before** the action runs.

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER (PK, autoincrement) | |
| `action_type` | TEXT | `"ram_clean"`, `"temp_clean"`, `"dns_flush"`, `"startup_toggle"` |
| `status` | TEXT | `"pending"`, `"success"`, `"failed"`, `"undone"` |
| `before_state` | TEXT (JSON) | Snapshot needed to undo (e.g. previous startup entry value) |
| `affected_files` | TEXT (JSON array) | For file operations — paths moved to quarantine |
| `requires_admin` | BOOLEAN | Whether this action needed UAC elevation |
| `created_at` | DATETIME | |
| `undone_at` | DATETIME (nullable) | |

---

### `system_snapshots`
Lightweight history for the Dashboard (not full time-series data — that's a "Future" benchmark feature, not MVP).

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER (PK) | |
| `cpu_percent` | REAL | |
| `ram_percent` | REAL | |
| `gpu_percent` | REAL (nullable) | Not all GPUs expose usage via standard APIs |
| `temp_celsius` | REAL (nullable) | |
| `captured_at` | DATETIME | |

Retention: keep last 24 hours only, auto-pruned on app start — this is a lightweight dashboard aid, not analytics storage.

---

### `emulator_profiles` (Phase 3)

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER (PK) | |
| `emulator_name` | TEXT | `"BlueStacks"`, `"LDPlayer"`, etc. |
| `detected_path` | TEXT | Install location found on disk |
| `recommended_ram_mb` | INTEGER | |
| `recommended_cpu_cores` | INTEGER | |
| `last_applied_at` | DATETIME (nullable) | |

---

### `ai_chat_history` (Phase 4)

| Column | Type | Notes |
|---|---|---|
| `id` | INTEGER (PK) | |
| `role` | TEXT | `"user"` or `"assistant"` |
| `message` | TEXT | |
| `created_at` | DATETIME | |

Stored locally only. Not sent anywhere except to the AI provider at the moment a message is sent (see `Architecture.md §6` — Security Model).

---

## Entity Relationships (v1)

```
settings           (standalone — no relations)
action_log         (standalone — queried by Activity Log UI)
system_snapshots   (standalone — queried by Dashboard)
emulator_profiles  (standalone — one row per detected emulator)
ai_chat_history    (standalone — one flat conversation, no multi-thread support in v1)
```

No foreign keys needed in v1 — every table is independently queried by a specific screen. Relations (e.g. linking chat history to a specific optimization event) can be added in v2 once there's a real use case, not speculatively now.

## Future (v3+): Cloud schema changes
- Add `user_id UUID` to every table above.
- Add a `devices` table (for "synced across N devices" UI).
- Migrate via Supabase's built-in migration tooling — not written now, since Supabase project doesn't exist yet.
