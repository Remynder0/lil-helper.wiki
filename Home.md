*Language: [🇫🇷 Français](Home-FR)*

# 1. Home — Overview

**Lil Helper — Deadlock Companion** is an ultra-lightweight desktop and web companion application (**< 35 MB RAM** on desktop, zero FPS drop) designed for Valve's hero shooter/MOBA **Deadlock**.

### Main Features

| Feature | Description |
|:---|:---|
| 🎯 **Draft Assistant** | Real-time pick and lane swap recommendations with interactive SVG decision tree |
| 👁️ **Screen OCR** | Automatic Escape menu scanning via Win32 screen capture & Tesseract.js OCR |
| 📊 **Analytics** | Overview with low-sample partitioning, unified enemy matchups & ally synergies, lane performance with **normalized dominance scoring** and **alchemical lane vials** (ECharts liquidfill or classic SVG) |
| 🏆 **Ranked Tracker** | Interactive MMR progression SVG chart, demotion shields (disabled above Eternus I), gap detection & global percentiles |
| 🗓️ **Ranked Seasons** | Season 1 / Season 2 boundary detection — Season 2 matches are **not recorded** until Season 2 rules are implemented |
| 🎮 **Live Monitor & Logs** | Automatic game state detection via Source 2 `console.log` and Diagnostic Dashboard (**developer mode only**) |
| 📼 **Replay Parser** | Offline match recovery via `.dem` files using the `boon-deadlock` Rust crate |
| 🔄 **Unified Refresh** | One refresh button merges every storage with the priority **Local > SupaCloud > Deadlock API** |
| 🔐 **Developer Mode** | Salted SHA-256 workstation fingerprint gates the log dashboard, manual match logging and cloud sync |

### Match Ingestion & Storage Priority Pipeline

```mermaid
flowchart LR
    A["Manual<br/>(MatchForm, dev only)"] --> GATE{"Season 2 gate<br/>(isSeason2Match)"}
    B["Deadlock API<br/>(manual refresh only)"] --> GATE
    C["Live Detection<br/>(Console Log)"] -->|Match ID| Q["Match Queue"]
    Q -->|Web API| GATE
    Q -->|Fallback: .dem Replay| GATE
    GATE -->|Season 1| DB["Local Storage<br/>(highest priority)"]
    GATE -->|Season 2| X["Blocked / ignored"]
    DB <-->|"combineMatchesWithPriority"| CLOUD["☁️ Supabase Cloud<br/>(medium priority)"]
```

> [!NOTE]
> The Deadlock API is **never queried automatically** on profile connection: it is restricted to the header refresh button (120 s cooldown).

### Wiki Map

- [Architecture & Tech Stack](Architecture-and-Tech-Stack) — runtime, domain folders, app shell
- [Storage](Storage-Persistence) — priority merge & crash-resilient persistence
- [Ranked Rules](Ranked-Rules) · [Ranked Seasons](Ranked-Seasons)
- [Analytics Engine](Analytics-Engine) · [Representativeness Rule](Representativeness-Rule)
- [Developer Mode & Security](Developer-Mode)

---
