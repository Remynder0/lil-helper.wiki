*Langue : [🇬🇧 English](Live-Game-Log-Watcher)*

# 11. Live Game Log Watcher — Console Source 2

> **Fichiers clés** : [`log_watcher.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/log_watcher.rs), [`logWatcher.ts`](file:///c:/dev/deadlock-analyse/src/services/logWatcher.ts)

### State Machine

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Hideout : dl_hideout dǸtectǸ
    Hideout --> InGame : GameInProgress
    InGame --> Hideout : GameOver
    InGame --> Disconnected : Disconnect
    Hideout --> Disconnected : Process closes
```

*(Polling toutes les 2.5 secondes avec conversion UTF-8 lossy pour éviter les paniques Rust sur le binaire Source 2).*

---
