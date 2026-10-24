*Langue : [🇬🇧 English](Architecture-and-Tech-Stack)*

# 2. Architecture & Tech Stack

### Stack technologique

| Couche | Technologies | Responsabilités |
|:---|:---|:---|
| **Desktop Runtime** | Tauri v2 + WebView2 | Shell natif Windows, IPC sécurisé, < 35 MB RAM |
| **Backend** | Rust 2021 | I/O atomique multi-comptes, Win32, screenshots, parsing `.dem` |
| **Frontend** | React 19 + TypeScript ~6.0 | Composants organisés par domaine, hooks, typage strict |
| **State Management** | Zustand 5 | Stores réactifs (`useMatchStore`, `useUIStore`) et sélecteurs mémoïsés |
| **Cloud & Auth** | Supabase + Steam OpenID 2.0 | Sync cloud bidirectionnelle, file d'attente offline et auth serverless Vercel |
| **Styling** | Tailwind CSS 4 | Esthétique Art Déco / Occultiste / Victorian Metal |
| **OCR** | Tesseract.js 7 | Reconnaissance optique de caractères côté client |
| **Replay** | `boon-deadlock` 0.8 (Rust) | Parsing natif des protobuf Source 2 `.dem` |
| **Tests & Build** | Vitest 4 + Vite 8 | 16 suites de tests automatisés (141 tests), HMR et bundling rapide |

### Architecture Frontend par Domaine (`src/`)

- **`src/config.ts`** : Configuration centralisée de l'application (`RANKED_CHART_CONFIG`, `ANALYTICS_SAMPLE_CONFIG`, `GAME_LOG_POLLING_CONFIG`, `API_AND_TELEMETRY_CONFIG`).
- **`src/components/`** : Découpé par domaine fonctionnel (`ranked/`, `analytics/`, `draft/`, `history/`, `profile/`, `logs/`) avec les composants atomiques transverses à la racine.
- **`src/services/`** : Découpé par domaine (`api/`, `storage/`, `ranked/`, `ocr/`, `logs/`, `analytics/`) sans aucun fichier isolé à la racine.

### Architecture Hybride Desktop, Web & Cloud

```mermaid
flowchart TD
    subgraph Desktop["🖥️ Desktop (Tauri v2)"]
        TS["Frontend React + Zustand"] -->|"invoke()"| IPC["Pont Tauri IPC"]
        IPC --> RUST["Backend Rust"]
        RUST --> FS["JSON Atomique par compte<br/>deadlock_matches_{id}.json"]
    end
    subgraph Browser["🌐 Web Companion (Vercel)"]
        TS2["Frontend React + Zustand"] --> LS["Fallback localStorage"]
        TS2 --> STEAM["Steam OpenID 2.0 (/api/auth/steam)"]
    end
    FS <-->|cloudSync.ts| SUPA["☁️ Supabase PostgreSQL"]
    LS <-->|cloudSync.ts| SUPA
```

L'application détecte automatiquement son environnement via `'__TAURI_INTERNALS__' in window`, isole le stockage local par `accountId` Steam et synchronise les données avec Supabase Cloud.

---
