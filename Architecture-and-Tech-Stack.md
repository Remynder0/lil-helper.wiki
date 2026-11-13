*Language: [🇫🇷 Français](Architecture-et-Tech-Stack-FR)*

# 2. Architecture & Tech Stack

### Technology Stack

| Layer | Technologies | Responsibilities |
|:---|:---|:---|
| **Desktop Runtime** | Tauri v2 + WebView2 | Native Windows shell, secure IPC, < 35 MB RAM |
| **Backend** | Rust 2021 (+ `sha2`) | Multi-account atomic I/O, Win32, screenshots, `.dem` parsing, developer workstation check |
| **Frontend** | React 19 + TypeScript ~6.0 | Domain-grouped components, custom hooks, strict typing |
| **State Management** | Zustand 5 | Reactive stores (`useMatchStore`, `useUIStore`) & memoized selectors |
| **Cloud & Auth** | Supabase + Steam OpenID 2.0 | Cloud match mirror, offline retry queue & Vercel serverless auth |
| **Charts** | ECharts 5 + `echarts-liquidfill` | Animated alchemical lane vials |
| **Styling** | Tailwind CSS 4 + official Deadlock fonts | Art Deco / Occult / Victorian Metal aesthetics, glassmorphism (`.steam-glass`) |
| **OCR** | Tesseract.js 7 | Client-side Optical Character Recognition |
| **Replay** | `boon-deadlock` 0.15 (Rust) | Native parsing of Source 2 protobuf `.dem` replays (incl. `player_slot`) |
| **Testing & Build** | Vitest 5 + Vite 8 | 24 automated test suites (197 tests), fast HMR & bundling |

### Domain-Based Frontend Architecture (`src/`)

- **`src/config.ts`**: Centralized developer configuration (`RANKED_CHART_CONFIG`, `ANALYTICS_SAMPLE_CONFIG`, `GAME_LOG_POLLING_CONFIG`, `API_AND_TELEMETRY_CONFIG`). User-modifiable preferences live in [`userSettings.ts`](file:///c:/dev/lil-helper/src/services/storage/userSettings.ts) (`shieldDisplayMode`, `draftMode`, `autoNavigateToDraft`, `vialDisplayMode`).
- **`src/components/`**: Organized by functional domain:
  - `ranked/`, `draft/`, `history/`, `profile/`, `logs/`
  - `analytics/` with sub-modules **`analytics/lanes/`** (lane cards, conversion, matchup tables, dominance scoring) and **`analytics/vials/`** (ECharts / classic vial gauges & district themes)
  - **`template/`**: generic reusable templates (`HeroTable.tsx`)
  - Root: shared atomic UI (`AppHeader.tsx`, `HeroFilter.tsx`, `HideoutSplashQuote.tsx`, `HeroAvatar.tsx`, `PlayerStateBadge.tsx`, …)
- **`src/services/`**: Organized by domain (`api/`, `storage/`, `ranked/`, `ocr/`, `logs/`, `analytics/`) plus the cross-cutting [`devSecurity.ts`](file:///c:/dev/lil-helper/src/services/devSecurity.ts).
  - `ranked/` now contains [`seasonConfig.ts`](file:///c:/dev/lil-helper/src/services/ranked/seasonConfig.ts) (see [Ranked Seasons](Ranked-Seasons)).

### Hybrid Desktop, Web & Cloud Architecture

```mermaid
flowchart TD
    subgraph Desktop["🖥️ Desktop (Tauri v2)"]
        TS["React + Zustand Frontend"] -->|"invoke()"| IPC["Tauri IPC Bridge"]
        IPC --> RUST["Rust Backend"]
        RUST --> FS["Per-Account Atomic JSON<br/>deadlock_matches_{id}.json"]
        RUST --> DEV["is_developer_authorized<br/>(salted SHA-256)"]
    end
    subgraph Browser["🌐 Web Companion (Vercel)"]
        TS2["React + Zustand Frontend"] --> LS["localStorage"]
        TS2 --> STEAM["Steam OpenID 2.0 (/api/auth/steam)"]
    end
    FS --- LOCAL["Unified Local layer<br/>(highest priority)"]
    LS --- LOCAL
    LOCAL <-->|"storage.ts + cloudSync.ts"| SUPA["☁️ Supabase PostgreSQL<br/>(medium priority)"]
    API["Deadlock API<br/>(lowest priority, manual refresh)"] --> LOCAL
```

The application detects its runtime via `'__TAURI_INTERNALS__' in window`. Tauri disk storage and browser `localStorage` are treated as **one unified local layer**, scoped per Steam `accountId`.

### App Shell & Header

| Element | Behavior |
|:---|:---|
| **Section navigation** | Centered in the header (`md:absolute md:left-1/2 -translate-x-1/2`). `logs` and `log_match` tabs are only visible in [developer mode](Developer-Mode) |
| **Account stats pills** | Pill format by default; hover tooltips `account matches` / `account winrate` |
| **Refresh button** | Icon-only when idle; shows an `m:ss` countdown during the 120 s cooldown. It is the **single sync entry point** (the old "Sync with Supabase Cloud" button was removed) |
| **Hideout splash quote** | [`HideoutSplashQuote.tsx`](file:///c:/dev/lil-helper/src/components/HideoutSplashQuote.tsx): the active hero's `hideoutRichPresence` line in the *Valve Oracle* font, rotated +10°, anchored under the header at the right edge, rendered behind the UI (`z-[5]`) and glowing through glassmorphism. Hidden while `in_game` / `draft` |
| **Background artwork** | Resolved from the selected hero → live hero → most played hero → default (Celeste) |

> [!NOTE]
> Only the *Valve Oracle* font is used for the splash quote; the other official Deadlock fonts (`reaver`, `jost`, `valvepulp`) are kept in `public/fonts/` for future use.

---
