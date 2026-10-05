*Language: [???? Fran�ais](Home-FR)*

# 1. Home — Overview

**Deadlock Draft & Match Analyzer** is an ultra-lightweight desktop application (**< 35 MB RAM**, zero FPS drop) designed as a companion for Valve's hero shooter/MOBA **Deadlock**.

### Main Features

| Feature | Description |
|:---|:---|
| 🎯 **Draft Assistant** | Real-time pick and lane swap recommendations |
| 👁️ **Screen OCR** | Automatic Escape menu scanning via Tesseract OCR |
| 📊 **Analytics** | Enemy matchups, ally synergies, lane performance |
| 🏆 **Ranked Tracker** | MMR progression, shields, global percentiles |
| 🎮 **Live Monitor** | Automatic game state detection via Source 2 console.log |
| 📼 **Replay Parser** | Offline import via `.dem` files using the `boon-deadlock` crate |
| 🔄 **API Sync** | Automatic synchronization of ranked matches via Deadlock API |

### Match Ingestion — 3 Channels

```mermaid
flowchart LR
    A["Manual<br/>(MatchForm)"] --> DB["deadlock_matches.json"]
    B["Deadlock API<br/>(Profile Sync)"] --> DB
    C["Live Detection<br/>(Console Log)"] -->|Extracts Match ID| D{"Synchronization"}
    D -->|Web API| DB
    D -->|Fallback: .dem Replay| DB
```

---
