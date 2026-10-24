*Language: [🇫🇷 Français](Storage-FR)*

# 13. Storage — Crash-Resilient Local & Cloud Persistence

> **Key Files**: [`storage.rs`](file:///c:/dev/lil-helper/src-tauri/src/storage.rs), [`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts), [`cloudSync.ts`](file:///c:/dev/lil-helper/src/services/storage/cloudSync.ts)

### Local Persistence Guarantees (`storage.rs`)

1. **Multi-Account Scoping**: Matches are isolated per Steam account in `deadlock_matches_{accountId}.json` (with automatic migration from legacy `deadlock_matches.json`).
2. **Thread Safety**: `static STORAGE_MUTEX: Mutex<()>` synchronizes all file operations.
3. **Atomic Writes**: Never writes directly to the main file; stages to `.tmp.{timestamp}` first.
4. **Automatic Backup & Recovery**: Creates `.bak` before overwriting and auto-restores if the main file is corrupted.
5. **Quarantine**: Unrecoverable files are renamed to `.corrupt.<timestamp>`.

### Atomic Write Algorithm

```mermaid
flowchart TD
    A["Data to save (account_id)"] --> B["1. Write to .tmp.{timestamp}"]
    B --> C["2. flush() + sync_all()"]
    C --> D["3. Copy current file -> .bak"]
    D --> E["4. rename(.tmp -> deadlock_matches_{id}.json)"]
    E --> F["✅ Save complete"]
    E -->|"Failed rename (Windows)"| G["5. remove main file"]
    G --> H["6. retry rename(.tmp -> main file)"]
```

### Bidirectional Supabase Cloud Sync (`cloudSync.ts`)

- **Upsert & Merge**: Pushes local matches to Supabase (`matches` table) and merges remote matches down into local storage (`syncMatchesWithCloud`).
- **Offline Retry Queue**: If a single match save/delete fails while offline, the operation is queued in `deadlock_cloud_pending_sync_v1` and automatically flushed on the next sync.

---
