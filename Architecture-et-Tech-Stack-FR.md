*Langue : [🇬🇧 English](Architecture-and-Tech-Stack)*

# 2. Architecture & Tech Stack

### Stack technique

| Couche | Technologies | Responsabilités |
|:---|:---|:---|
| **Runtime desktop** | Tauri v2 + WebView2 | Shell Windows natif, IPC sécurisé, < 35 MB RAM |
| **Backend** | Rust 2021 (+ `sha2`) | I/O atomiques multi-comptes, Win32, captures d'écran, parsing `.dem`, vérification du poste développeur |
| **Frontend** | React 19 + TypeScript ~6.0 | Composants groupés par domaine, hooks personnalisés, typage strict |
| **Gestion d'état** | Zustand 5 | Stores réactifs (`useMatchStore`, `useUIStore`) & sélecteurs mémoïsés |
| **Cloud & Auth** | Supabase + Steam OpenID 2.0 | Miroir cloud des matchs, file de retry hors-ligne & auth serverless Vercel |
| **Graphiques** | ECharts 5 + `echarts-liquidfill` | Fioles alchimiques animées des lanes |
| **Style** | Tailwind CSS 4 + polices officielles Deadlock | Esthétique Art Deco / Occult / Victorian Metal, glassmorphism (`.steam-glass`) |
| **OCR** | Tesseract.js 7 | Reconnaissance optique côté client |
| **Replay** | `boon-deadlock` 0.15 (Rust) | Parsing natif des replays `.dem` Source 2 (incl. `player_slot`) |
| **Tests & Build** | Vitest 5 + Vite 8 | 24 suites de tests automatisés (197 tests), HMR & bundling rapides |

### Architecture frontend par domaine (`src/`)

- **`src/config.ts`** : Configuration développeur centralisée (`RANKED_CHART_CONFIG`, `ANALYTICS_SAMPLE_CONFIG`, `GAME_LOG_POLLING_CONFIG`, `API_AND_TELEMETRY_CONFIG`). Les préférences modifiables par l'utilisateur sont dans [`userSettings.ts`](file:///c:/dev/lil-helper/src/services/storage/userSettings.ts) (`shieldDisplayMode`, `draftMode`, `autoNavigateToDraft`, `vialDisplayMode`).
- **`src/components/`** : Organisé par domaine fonctionnel :
  - `ranked/`, `draft/`, `history/`, `profile/`, `logs/`
  - `analytics/` avec les sous-modules **`analytics/lanes/`** (cartes de lane, conversion, tableaux de matchups, score de dominance) et **`analytics/vials/`** (jauges ECharts / classiques & thèmes de districts)
  - **`template/`** : templates génériques réutilisables (`HeroTable.tsx`)
  - Racine : UI atomique partagée (`AppHeader.tsx`, `HeroFilter.tsx`, `HideoutSplashQuote.tsx`, `HeroAvatar.tsx`, `PlayerStateBadge.tsx`, …)
- **`src/services/`** : Organisé par domaine (`api/`, `storage/`, `ranked/`, `ocr/`, `logs/`, `analytics/`) plus le module transverse [`devSecurity.ts`](file:///c:/dev/lil-helper/src/services/devSecurity.ts).
  - `ranked/` contient désormais [`seasonConfig.ts`](file:///c:/dev/lil-helper/src/services/ranked/seasonConfig.ts) (voir [Saisons Ranked](Saisons-Ranked-FR)).

### Architecture hybride Desktop, Web & Cloud

```mermaid
flowchart TD
    subgraph Desktop["🖥️ Desktop (Tauri v2)"]
        TS["Frontend React + Zustand"] -->|"invoke()"| IPC["Pont IPC Tauri"]
        IPC --> RUST["Backend Rust"]
        RUST --> FS["JSON atomique par compte<br/>deadlock_matches_{id}.json"]
        RUST --> DEV["is_developer_authorized<br/>(SHA-256 salé)"]
    end
    subgraph Browser["🌐 Web Companion (Vercel)"]
        TS2["Frontend React + Zustand"] --> LS["localStorage"]
        TS2 --> STEAM["Steam OpenID 2.0 (/api/auth/steam)"]
    end
    FS --- LOCAL["Couche locale unifiée<br/>(priorité haute)"]
    LS --- LOCAL
    LOCAL <-->|"storage.ts + cloudSync.ts"| SUPA["☁️ Supabase PostgreSQL<br/>(priorité moyenne)"]
    API["API Deadlock<br/>(priorité basse, refresh manuel)"] --> LOCAL
```

L'application détecte son environnement via `'__TAURI_INTERNALS__' in window`. Le stockage disque Tauri et le `localStorage` navigateur sont traités comme **une seule couche locale**, isolée par `accountId` Steam.

### Shell de l'application & Header

| Élément | Comportement |
|:---|:---|
| **Navigation des sections** | Centrée dans le header (`md:absolute md:left-1/2 -translate-x-1/2`). Les onglets `logs` et `log_match` ne sont visibles qu'en [mode développeur](Mode-Developpeur-FR) |
| **Pilules de stats du compte** | Format pilule par défaut ; infobulles au survol `account matches` / `account winrate` |
| **Bouton refresh** | Icône seule au repos ; affiche un compte à rebours `m:ss` pendant le cooldown de 120 s. C'est le **point d'entrée unique de synchronisation** (l'ancien bouton « Sync with Supabase Cloud » a été supprimé) |
| **Citation du hideout** | [`HideoutSplashQuote.tsx`](file:///c:/dev/lil-helper/src/components/HideoutSplashQuote.tsx) : la phrase `hideoutRichPresence` du héros actif en police *Valve Oracle*, inclinée à +10°, ancrée sous le header contre le bord droit, rendue derrière l'interface (`z-[5]`) et visible à travers le glassmorphism. Masquée en `in_game` / `draft` |
| **Fond d'écran héros** | Résolu depuis le héros sélectionné → héros live → héros le plus joué → défaut (Celeste) |

> [!NOTE]
> Seule la police *Valve Oracle* est utilisée pour la citation ; les autres polices officielles Deadlock (`reaver`, `jost`, `valvepulp`) restent dans `public/fonts/` pour un usage futur.

---
