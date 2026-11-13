*Langue : [🇬🇧 English](Storage-Persistence)*

# 13. Storage — Fusion par priorité & Persistance crash-resilient

> **Fichiers clés** : [`storage.rs`](file:///c:/dev/lil-helper/src-tauri/src/storage.rs), [`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts), [`cloudSync.ts`](file:///c:/dev/lil-helper/src/services/storage/cloudSync.ts), [`useProfileSync.ts`](file:///c:/dev/lil-helper/src/hooks/useProfileSync.ts)

### Hiérarchie de priorité des stockages

L'application lit trois stockages. Quand un même match existe dans plusieurs d'entre eux, **la source la plus prioritaire fait foi** :

| Priorité | Stockage | Pourquoi |
|:---:|:---|:---|
| 🥇 **Haute** | **Local** (disque Tauri `deadlock_matches_{id}.json` **ou** `localStorage` navigateur — une seule couche unifiée) | Les données les plus justes : annotations, lane, notes, replays récupérés |
| 🥈 Moyenne | **SupaCloud** (table Supabase `match_histories`) | Généralement une copie des données locales prise *avant* leurs dernières mises à jour |
| 🥉 Basse | **API Deadlock** | Matchs récents, mais souvent moins complets que les données locales |

```mermaid
flowchart LR
    API["API Deadlock<br/>(basse)"] --> MERGE["combineMatchesWithPriority(...sources)<br/>sources ordonnées basse → haute"]
    CLOUD["SupaCloud<br/>(moyenne)"] --> MERGE
    LOCAL["Local<br/>(haute)"] --> MERGE
    MERGE --> OUT["Liste dédupliquée<br/>triée par date décroissante"]
    OUT --> LOCAL
    OUT --> CLOUD
```

### Algorithme de fusion

```typescript
// Clé canonique : matchId > "api_<id>" > "pending_<id>" / "queue_<id>" > id brut
export function getMatchDeduplicationKey(m: Match): string;

// Les champs de la source prioritaire gagnent, mais les champs vides (undefined / null / '')
// sont complétés par la source moins prioritaire (préserve notes, lane, laneOutcome…)
export function mergeMatchRecords(lower: Match, higher: Match): Match;

// Les sources sont passées de la MOINS à la PLUS prioritaire
export function combineMatchesWithPriority(...sources: Match[][]): Match[];
```

- **`fetchAllMatches(accountId)`** : charge le local puis le cloud (si configuré), fusionne avec `combineMatchesWithPriority(cloud, local)`, réécrit le cache local et repousse vers le cloud si le local contenait des matchs absents du cloud. Le mode invité (`accountId = null`) est **100 % local**.
- **Bouton refresh (`handleSyncMatches`)** : point d'entrée unique de synchronisation. Interroge l'API Deadlock, fusionne les nouveaux matchs sous les existants (`combineMatchesWithPriority(apiMatches, existing)`), les persiste, réconcilie avec SupaCloud (`syncMatchesWithCloud`) puis complète les données ranked manquantes.

> [!IMPORTANT]
> L'API Deadlock n'est appelée **que** par le bouton refresh manuel (cooldown de 120 s). La connexion d'un profil ne déclenche plus de synchronisation API automatique.

### Garde d'écriture Saison 2

Tous les chemins d'écriture refusent les matchs de Saison 2 (voir [Saisons Ranked](Saisons-Ranked-FR)) :

| Fonction | Comportement |
|:---|:---|
| `persistMatch` | Retourne sans écrire si `isSeason2Match(match)` |
| `persistMatches` | Filtre les matchs S2 et ne retourne que ceux persistés |
| `importMatchesJson` | Ignore les entrées S2 ; lève une erreur si le fichier ne contient **que** des matchs S2 |
| `syncMatchesWithCloud` | Filtre la S2 côté local & cloud avant la fusion |
| `saveTrackedPendingMatch` | Ne suit jamais un match S2 en attente |

### Garanties de persistance locale (`storage.rs`)

1. **Isolation multi-comptes** : Les matchs sont isolés par compte Steam dans `deadlock_matches_{accountId}.json` (migration automatique depuis l'ancien `deadlock_matches.json`).
2. **Thread safety** : `static STORAGE_MUTEX: Mutex<()>` synchronise toutes les opérations fichier.
3. **Écritures atomiques** : Jamais d'écriture directe dans le fichier principal ; passage par `.tmp.{timestamp}`.
4. **Backup & récupération automatique** : Création d'un `.bak` avant écrasement et restauration automatique si le fichier principal est corrompu.
5. **Quarantaine** : Les fichiers irrécupérables sont renommés en `.corrupt.<timestamp>`.
6. **Schéma versionné** : le stockage navigateur utilise `{ version: 2, updatedAt, matches }` ; les anciens tableaux bruts sont migrés par `migrateMatchData`.

### Algorithme d'écriture atomique

```mermaid
flowchart TD
    A["Données à sauvegarder (account_id)"] --> B["1. Écriture dans .tmp.{timestamp}"]
    B --> C["2. flush() + sync_all()"]
    C --> D["3. Copie du fichier actuel -> .bak"]
    D --> E["4. rename(.tmp -> deadlock_matches_{id}.json)"]
    E --> F["✅ Sauvegarde terminée"]
    E -->|"Échec du rename (Windows)"| G["5. suppression du fichier principal"]
    G --> H["6. nouvel essai rename(.tmp -> fichier principal)"]
```

### Supabase Cloud (`cloudSync.ts`)

- **`fetchCloudMatchHistory` / `pushCloudMatchHistory`** : lecture et upsert de l'historique d'un compte. Quand la clé est un secret serveur (`sb_secret_…`), les appels passent par le proxy serverless (`/api/cloud/fetch`, `/api/cloud/push`).
- **Push en arrière-plan** : `persistMatch` / `persistMatches` poussent la liste mise à jour en tâche de fond quand un compte est connecté et Supabase configuré.
- **`syncMatchesWithCloud`** (réconciliation bidirectionnelle complète) est réservée au [mode développeur](Mode-Developpeur-FR).
- L'état réactif (`subscribeToCloudSync`, `getCloudSyncState`) expose `isConfigured`, `lastSyncedAt` et `lastError` à l'UI.

---
