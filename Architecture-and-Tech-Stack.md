*Language: [🇫🇷 Français](Architecture-et-Tech-Stack-FR)*

# 2. Architecture & Tech Stack

### Technology Stack

| Layer | Technologies | Responsibilities |
|:---|:---|:---|
| **Desktop Runtime** | Tauri v2 + WebView2 | Native Windows shell, secure IPC, < 35 MB RAM |
| **Backend** | Rust 2021 | Multi-account atomic I/O, Win32, screenshots, `.dem` parsing |
| **Frontend** | React 19 + TypeScript ~6.0 | Domain-grouped components, custom hooks, strict typing |
| **State Management** | Zustand 5 | Reactive stores (`useMatchStore`, `useUIStore`) & memoized selectors |
| **Cloud & Auth** | Supabase + Steam OpenID 2.0 | Bidirectional cloud sync, offline retry queue & Vercel serverless auth |
| **Styling** | Tailwind CSS 4 | Art Deco / Occult / Victorian Metal aesthetics |
| **OCR** | Tesseract.js 7 | Client-side Optical Character Recognition |
| **Replay** | `boon-deadlock` 0.8 (Rust) | Native parsing of Source 2 protobuf `.dem` replays |
| **Testing & Build** | Vitest 4 + Vite 8 | 16 automated test suites (141 tests), fast HMR & bundling |

### Domain-Based Frontend Architecture (`src/`)

- **`src/config.ts`**: Centralized application configuration (`RANKED_CHART_CONFIG`, `ANALYTICS_SAMPLE_CONFIG`, `GAME_LOG_POLLING_CONFIG`, `API_AND_TELEMETRY_CONFIG`).
- **`src/components/`**: Organized by functional domain (`ranked/`, `analytics/`, `draft/`, `history/`, `profile/`, `logs/`) with reusable atomic UI components at the root.
- **`src/services/`**: Organized by domain (`api/`, `storage/`, `ranked/`, `ocr/`, `logs/`, `analytics/`) with zero loose files at the root.

### Hybrid Desktop, Web & Cloud Architecture

```mermaid
flowchart TD
    subgraph Desktop["🖥️ Desktop (Tauri v2)"]
        TS["React + Zustand Frontend"] -->|"invoke()"| IPC["Tauri IPC Bridge"]
        IPC --> RUST["Rust Backend"]
        RUST --> FS["Per-Account Atomic JSON<br/>deadlock_matches_{id}.json"]
    end
    subgraph Browser["🌐 Web Companion (Vercel)"]
        TS2["React + Zustand Frontend"] --> LS["localStorage fallback"]
        TS2 --> STEAM["Steam OpenID 2.0 (/api/auth/steam)"]
    end
    FS <-->|cloudSync.ts| SUPA["☁️ Supabase PostgreSQL"]
    LS <-->|cloudSync.ts| SUPA
```

The application automatically detects its runtime environment via `'__TAURI_INTERNALS__' in window`, scoping local persistence per Steam `accountId` and synchronizing changes with Supabase Cloud.

---
