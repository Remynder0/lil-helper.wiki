*Langue : [🇬🇧 English](Developer-Mode)*

# 18. Mode développeur & Sécurité

> **Fichiers clés** : [`devSecurity.ts`](file:///c:/dev/lil-helper/src/services/devSecurity.ts), [`commands.rs`](file:///c:/dev/lil-helper/src-tauri/src/commands.rs), [`vite.config.ts`](file:///c:/dev/lil-helper/vite.config.ts), [`useUIStore.ts`](file:///c:/dev/lil-helper/src/stores/useUIStore.ts)

### Autorisation double couche du poste

Les outils développeur sont verrouillés afin que les builds release ou les machines tierces n'exposent ni les dashboards internes ni la synchronisation cloud directe, **sans jamais stocker d'identifiant ou nom de machine en clair dans le dépôt**.

1. **Couche compilation (`vite.config.ts`)** :
   - Calcule `SHA-256("${username}:${computername}:lil-helper-dev-workstation-salt-v1")` en minuscules et injecte le booléen `__DEV_MACHINE_AUTHORIZED__`.
   - Vérifié de manière synchrone par `isDeveloperAuthorizedSync()`.
2. **Couche native Rust (`src-tauri/src/commands.rs`)** :
   - La commande `is_developer_authorized()` exige à la fois `cfg!(debug_assertions)` (build debug uniquement) **et** la correspondance du hash SHA-256 salé (crate `sha2`) avec `AUTHORIZED_MACHINE_FINGERPRINT`.
   - Vérifié de manière asynchrone au montage par `isDeveloperAuthorized()` / le hook React `useDevAuthorization()`.

```mermaid
flowchart TD
    START["useDevAuthorization()"] --> SYNC{"__DEV_MACHINE_AUTHORIZED__<br/>(SHA-256 à la compilation)"}
    SYNC -->|false| OFF["Mode utilisateur standard"]
    SYNC -->|true| ENV{"Shell natif Tauri ?"}
    ENV -->|Non / Web dev| ON["Mode développeur actif"]
    ENV -->|Oui| RUST["invoke('is_developer_authorized')"]
    RUST -->|"debug_assertions && match SHA-256"| ON
    RUST -->|false| OFF
```

### Fonctionnalités protégées

| Surface | Utilisateur standard | Mode développeur |
|:---|:---|:---|
| **Onglet `logs`** (Diagnostic & Logs) | Masqué du header ; [`useUIStore.ts`](file:///c:/dev/lil-helper/src/stores/useUIStore.ts) redirige `#logs` → `history` | Visible & accessible |
| **Onglet `log_match`** (saisie manuelle de match) | Masqué ; redirige `#log_match` → `history` | Visible & accessible |
| **`syncMatchesWithCloud`** ([`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts)) | Retourne immédiatement sans sync distante | Fusion & push cloud bidirectionnels |
| **Cartes Supabase Cloud** (`ProfileConnectModal`, `ProfileDropdownMenu`) | Masquées | Visibles (`isDev &&`) |

> [!TIP]
> Les tests automatisés peuvent simuler l'état via `_setDevAuthorizedForTesting(boolean | null)` (voir [`devSecurity.test.tsx`](file:///c:/dev/lil-helper/src/test/devSecurity.test.tsx)).

---
