*Language: [🇫🇷 Français](Live-Log-Watcher-FR)*

# 11. Live Game Log Watcher — Source 2 Console

> **Key Files**: [`log_watcher.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/log_watcher.rs), [`logWatcher.ts`](file:///c:/dev/deadlock-analyse/src/services/logWatcher.ts)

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
