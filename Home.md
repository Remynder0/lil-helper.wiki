*Language: [🇫🇷 Français](Home-FR)*

# 1. Home — Overview

**Lil Helper — Deadlock Companion** is an ultra-lightweight desktop and web companion application (**< 35 MB RAM** on desktop, zero FPS drop) designed for Valve's hero shooter/MOBA **Deadlock**.

### Main Features

| Feature | Description |
|:---|:---|
| 🎯 **Draft Assistant** | Real-time pick and lane swap recommendations with interactive SVG decision tree |
| 👁️ **Screen OCR** | Automatic Escape menu scanning via Win32 screen capture & Tesseract.js OCR |
| 📊 **Analytics** | Unified enemy matchups & ally synergies, lane performance, and streak tracking |
| 🏆 **Ranked Tracker** | Interactive MMR progression SVG chart, demotion shields, gap detection & global percentiles |
| 🎮 **Live Monitor & Logs** | Automatic game state detection via Source 2 `console.log` and Diagnostic Dashboard |
| 📼 **Replay Parser** | Offline match recovery via `.dem` files using the `boon-deadlock` Rust crate |
| 🔄 **API & Cloud Sync** | Automatic ranked match sync via Deadlock API + bidirectional **Supabase Cloud Sync** |

### Match Ingestion & Cloud Sync Pipeline

```mermaid
flowchart LR
    A["Manual<br/>(MatchForm)"] --> DB["Local Storage<br/>(deadlock_matches_{id}.json)"]
    B["Deadlock API<br/>(Profile Sync)"] --> DB
    C["Live Detection<br/>(Console Log)"] -->|Extracts Match ID| D{"Synchronization"}
    D -->|Web API| DB
    D -->|Fallback: .dem Replay| DB
    DB <-->|Bidirectional Upsert| CLOUD["☁️ Supabase Cloud<br/>(profiles & matches)"]
```

---
