*Language: [🇫🇷 Français](Live-Log-Watcher-FR)*

# 11. Live Game Log Watcher — Source 2 Console

> **Key Files**: [`log_watcher.rs`](file:///c:/dev/lil-helper/src-tauri/src/log_watcher.rs), [`logWatcher.ts`](file:///c:/dev/lil-helper/src/services/logs/logWatcher.ts), [`useDeadlockGameState.ts`](file:///c:/dev/lil-helper/src/hooks/useDeadlockGameState.ts), [`ConsoleLogsPanel.tsx`](file:///c:/dev/lil-helper/src/components/logs/ConsoleLogsPanel.tsx)
>
> **Note**: While live detection runs in the background for all users (driving the Hideout quote visibility and auto-Draft switch), the Diagnostic Dashboard (`logs` tab) is restricted to [Developer Mode](Developer-Mode), and Season 2 match IDs are filtered before queuing.

### Auto-Path Detection

The module automatically scans:
1. **All drives** from C: to Z: (plus A: and B:)
2. **Common Steam paths**:
   - `SteamLibrary\steamapps\common\Deadlock\game\citadel\console.log`
   - `Program Files (x86)\Steam\steamapps\common\...`
   - `Steam\steamapps\common\...`
   - `Games\SteamLibrary\...`, `Jeux\SteamLibrary\...`
3. Steam's **`libraryfolders.vdf`** for custom library drives.

### Optimized Tail Reading

```rust
let seek_offset = if file_len > max_bytes {
    file_len - max_bytes  // Reads only the last ~128KB
} else { 0 };
```

- **Non-invasive** read (read-only, no file locks).
- **Lossy UTF-8** conversion to prevent panics on binary Source 2 bytes.
- Returns max **300 events** to keep the UI snappy.

### Detected Events (Frontend)

| Regex / Pattern | Type | Extracted Data |
|:---|:---|:---|
| `match_id`, `connected to`, `entering lobby` | `match_found` | Match ID |
| `hero`, `assigned_lane`, `citadel_player` | `hero_detected` | Hero and lane |
| `VMDL Camera Pose Success` | `hero_detected` | Source 2 Hero class |
| `OnGameStateChanged: GameInProgress` | `status` | Game state |
| `Created physics for dl_hideout` | `status` | Hideout detection |

### Game State Machine & Adaptive Polling (`GAME_LOG_POLLING_CONFIG`)

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Hideout : dl_hideout detected
    Hideout --> InGame : GameInProgress
    InGame --> Hideout : GameOver
    InGame --> Disconnected : Disconnect
    Hideout --> Disconnected : Process closes
```

Polling intervals are centralized in [`src/config.ts`](file:///c:/dev/lil-helper/src/config.ts):
- **Active Match (`in_game` / `draft`)**: `2,000 ms`
- **Hideout Idle (`hideout`)**: `4,000 ms`
- **Disconnected Heartbeat**: `10,000 ms`
- **Background / Hidden Window**: `15,000 ms`

---
