*Language: [🇫🇷 Français](Live-Log-Watcher-FR)*

# 11. Live Game Log Watcher — Source 2 Console

> **Key Files**: [`log_watcher.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/log_watcher.rs), [`logWatcher.ts`](file:///c:/dev/deadlock-analyse/src/services/logWatcher.ts)

### Auto-Path Detection

The module automatically scans:
1. **All drives** from C: to Z: (plus A: and B:)
2. **Common Steam paths**:
   - `SteamLibrary\steamapps\common\Deadlock\game\citadel\console.log`
   - `Program Files (x86)\Steam\steamapps\common\...`
3. Steam's **`libraryfolders.vdf`** for custom library drives.

### Optimized Tail Reading

- **Non-invasive** read (read-only, no file locks).
- **Lossy UTF-8** conversion to prevent panics on binary Source 2 bytes.
- Returns max **300 events** to keep the UI snappy.

### Detected Events

| Regex / Pattern | Type | Extracted Data |
|:---|:---|:---|
| `match_id`, `connected to`, `entering lobby` | `match_found` | Match ID |
| `hero`, `assigned_lane`, `citadel_player` | `hero_detected` | Hero and lane |
| `VMDL Camera Pose Success` | hero_detected | Source 2 Hero class |
| `OnGameStateChanged: GameInProgress` | status | Game state |
| `Created physics for dl_hideout` | status | Hideout detection |

### Game State Machine

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Hideout : dl_hideout detected
    Hideout --> InGame : GameInProgress
    InGame --> Hideout : GameOver
    InGame --> Disconnected : Disconnect
    Hideout --> Disconnected : Process closes
```

*(Polling every 2.5 seconds with lossy UTF-8 conversion to prevent panics on binary Source 2 bytes).*

---
