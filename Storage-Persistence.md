*Language: [🇫🇷 Français](Storage-FR)*

# 13. Storage — Priority Merge & Crash-Resilient Persistence

> **Key Files**: [`storage.rs`](file:///c:/dev/lil-helper/src-tauri/src/storage.rs), [`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts), [`cloudSync.ts`](file:///c:/dev/lil-helper/src/services/storage/cloudSync.ts), [`useProfileSync.ts`](file:///c:/dev/lil-helper/src/hooks/useProfileSync.ts)

### Storage Priority Hierarchy

The app reads from three storages. When the same match exists in several of them, the **higher-priority source wins** (*"fait foi"*):

| Priority | Storage | Why |
|:---:|:---|:---|
| 🥇 **Highest** | **Local** (Tauri disk `deadlock_matches_{id}.json` **or** browser `localStorage` — one unified layer) | The most accurate data: user annotations, lane, notes, recovered replays |
| 🥈 Medium | **SupaCloud** (Supabase `match_histories`) | Usually a copy of local data taken *before* the latest local updates |
| 🥉 Lowest | **Deadlock API** | Fresh matches, but often less complete than local records |

```mermaid
flowchart LR
    API["Deadlock API<br/>(lowest)"] --> MERGE["combineMatchesWithPriority(...sources)<br/>sources ordered low → high"]
    CLOUD["SupaCloud<br/>(medium)"] --> MERGE
    LOCAL["Local<br/>(highest)"] --> MERGE
    MERGE --> OUT["Deduplicated list<br/>sorted by date desc"]
    OUT --> LOCAL
    OUT --> CLOUD
```

### Merge Algorithm

```typescript
// Canonical key: matchId > "api_<id>" > "pending_<id>" / "queue_<id>" > raw id
export function getMatchDeduplicationKey(m: Match): string;

// Higher-priority fields win, but empty fields (undefined / null / '') are
// back-filled from the lower-priority record (preserves notes, lane, laneOutcome…)
export function mergeMatchRecords(lower: Match, higher: Match): Match;

// Sources are passed from LOWER to HIGHER priority
export function combineMatchesWithPriority(...sources: Match[][]): Match[];
```

- **`fetchAllMatches(accountId)`**: loads local, then cloud (if configured), merges with `combineMatchesWithPriority(cloud, local)`, rewrites the local cache and pushes back to the cloud if local had records the cloud was missing. Guest mode (`accountId = null`) is **local only**.
- **Refresh button (`handleSyncMatches`)**: the single sync entry point. Fetches the Deadlock API, merges new matches under existing ones (`combineMatchesWithPriority(apiMatches, existing)`), persists them, then reconciles with SupaCloud (`syncMatchesWithCloud`) and back-fills missing ranked data.

> [!IMPORTANT]
> The Deadlock API is **only** called by the manual refresh button (120 s cooldown). Connecting a profile no longer triggers an automatic API sync.

### Season 2 Write Guard

Every write path refuses Season 2 matches (see [Ranked Seasons](Ranked-Seasons)):

| Function | Behavior |
|:---|:---|
| `persistMatch` | Returns without writing if `isSeason2Match(match)` |
| `persistMatches` | Filters Season 2 matches out, returns only persisted ones |
| `importMatchesJson` | Ignores Season 2 entries; throws if the file contains **only** Season 2 matches |
| `syncMatchesWithCloud` | Filters Season 2 from both local & cloud before merging |
| `saveTrackedPendingMatch` | Never tracks a Season 2 pending match |

### Local Persistence Guarantees (`storage.rs`)

1. **Multi-Account Scoping**: Matches are isolated per Steam account in `deadlock_matches_{accountId}.json` (with automatic migration from legacy `deadlock_matches.json`).
2. **Thread Safety**: `static STORAGE_MUTEX: Mutex<()>` synchronizes all file operations.
3. **Atomic Writes**: Never writes directly to the main file; stages to `.tmp.{timestamp}` first.
4. **Automatic Backup & Recovery**: Creates `.bak` before overwriting and auto-restores if the main file is corrupted.
5. **Quarantine**: Unrecoverable files are renamed to `.corrupt.<timestamp>`.
6. **Versioned schema**: browser storage uses `{ version: 2, updatedAt, matches }`; legacy raw arrays are migrated by `migrateMatchData`.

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

### Supabase Cloud (`cloudSync.ts`)

- **`fetchCloudMatchHistory` / `pushCloudMatchHistory`**: read and upsert an account's match history. When the key is a server secret (`sb_secret_…`), calls are routed through the serverless proxy (`/api/cloud/fetch`, `/api/cloud/push`).
- **Background push**: `persistMatch` / `persistMatches` push the updated list in the background when an account is connected and Supabase is configured.
- **`syncMatchesWithCloud`** (full bidirectional reconcile) is restricted to [developer mode](Developer-Mode).
- Reactive state (`subscribeToCloudSync`, `getCloudSyncState`) exposes `isConfigured`, `lastSyncedAt` and `lastError` to the UI.

---
