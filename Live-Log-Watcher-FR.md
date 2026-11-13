*Langue : [🇬🇧 English](Live-Game-Log-Watcher)*

# 11. Live Game Log Watcher — Console Source 2

> **Fichiers clés** : [`log_watcher.rs`](file:///c:/dev/lil-helper/src-tauri/src/log_watcher.rs), [`logWatcher.ts`](file:///c:/dev/lil-helper/src/services/logs/logWatcher.ts), [`useDeadlockGameState.ts`](file:///c:/dev/lil-helper/src/hooks/useDeadlockGameState.ts), [`ConsoleLogsPanel.tsx`](file:///c:/dev/lil-helper/src/components/logs/ConsoleLogsPanel.tsx)
>
> **Note** : La détection en direct s'exécute en arrière-plan pour tous les utilisateurs (visibilité de la citation du Hideout et bascule auto vers le Draft), mais le Dashboard de Diagnostic (onglet `logs`) est réservé au [Mode Développeur](Mode-Developpeur-FR) et les matchs de Saison 2 sont filtrés avant mise en file d'attente.

### Détection automatique du chemin

Le module scanne automatiquement :
1. **Tous les lecteurs** de C: à Z: (puis A: et B:)
2. **Chemins Steam courants** :
   - `SteamLibrary\steamapps\common\Deadlock\game\citadel\console.log`
   - `Program Files (x86)\Steam\steamapps\common\...`
   - `Steam\steamapps\common\...`
   - `Games\SteamLibrary\...`, `Jeux\SteamLibrary\...`
3. **`libraryfolders.vdf`** de Steam pour les bibliothèques personnalisées

### Lecture tail optimisée

```rust
let seek_offset = if file_len > max_bytes {
    file_len - max_bytes  // Lit seulement les derniers ~128KB
} else { 0 };
```

- Lecture **non-invasive** (read-only, pas de lock)
- Conversion **lossy UTF-8** pour éviter les panics sur les bytes binaires Source 2
- Maximum **300 événements** retournés pour garder l'UI fluide

### Événements détectés (Frontend)

| Regex / Pattern | Type | Donnée extraite |
|:---|:---|:---|
| `match_id`, `connected to`, `entering lobby` | `match_found` | ID du match |
| `hero`, `assigned_lane`, `citadel_player` | `hero_detected` | Héro et lane |
| `VMDL Camera Pose Success` | `hero_detected` | Classe Source 2 du héro |
| `OnGameStateChanged: GameInProgress` | `status` | État de la partie |
| `Created physics for dl_hideout` | `status` | Détection du Hideout |

### Machine à états & Polling adaptatif (`GAME_LOG_POLLING_CONFIG`)

```mermaid
stateDiagram-v2
    [*] --> Disconnected
    Disconnected --> Hideout : dl_hideout detected
    Hideout --> InGame : GameInProgress
    InGame --> Hideout : GameOver
    InGame --> Disconnected : Disconnect
    Hideout --> Disconnected : Process closes
```

Les intervalles de polling sont centralisés dans [`src/config.ts`](file:///c:/dev/lil-helper/src/config.ts) :
- **En partie (`in_game` / `draft`)** : `2 000 ms`
- **Au Hideout (`hideout`)** : `4 000 ms`
- **Jeu fermé (`disconnected`)** : `10 000 ms`
- **Fenêtre en arrière-plan** : `15 000 ms`

---
