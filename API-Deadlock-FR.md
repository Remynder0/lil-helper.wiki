*Langue : [🇬🇧 English](Deadlock-API)*

# 14. API Deadlock — Client REST Modulaire & Rate Limiting

> **Dossier clé** : [`src/services/api/`](file:///c:/dev/lil-helper/src/services/api/)

### Architecture modulaire

| Module | Responsabilité |
|:---|:---|
| [`apiClient.ts`](file:///c:/dev/lil-helper/src/services/api/apiClient.ts) | Client HTTP instrumenté (`apiFetch`), headers (`X-API-KEY`) et télémétrie |
| [`steamSearch.ts`](file:///c:/dev/lil-helper/src/services/api/steamSearch.ts) | Extraction `SteamID64` / `AccountID` et recherche de profils Steam |
| [`laneOutcome.ts`](file:///c:/dev/lil-helper/src/services/api/laneOutcome.ts) | Algorithme source-agnostique d'issue de lane (souls 12m/9m + timings Guardians) |
| [`rankStanding.ts`](file:///c:/dev/lil-helper/src/services/api/rankStanding.ts) | Badge officiel, progression de subrank, boucliers et percentiles serveur |
| [`deadlockApi.ts`](file:///c:/dev/lil-helper/src/services/api/deadlockApi.ts) | Synchronisation de l'historique ranked, enrichissement metadata et ré-exports |
| [`apiLogger.ts`](file:///c:/dev/lil-helper/src/services/api/apiLogger.ts) | Buffer circulaire de télémétrie HTTP pour le Dashboard de Diagnostic |

### Endpoints utilisés

| Endpoint | Méthode | Description |
|:---|:---:|:---|
| `/v1/players/steam-search` | GET | Recherche de profils Steam par pseudo/ID |
| `/v1/players/{id}/match-history` | GET | Historique filtré `match_mode === 4` (ranked) **et Saison 1 uniquement** (`!isSeason2Match`) |
| `/v1/matches/{id}/metadata` | GET | 12 joueurs, timeline, objectifs, ranked data |
| `/v1/players/{id}/rank` | GET | Badge, subrank, progression, shields |
| `/v1/analytics/badge-distribution` | GET | Distribution globale des rangs (percentiles) |

### Gestion des erreurs & Protections

| Code HTTP | Diagnostic | Action |
|:---:|:---|:---|
| 200 | OK | Traitement normal |
| 404 | Match non trouvé | Tentative via `.dem` |
| 429 | Rate limit (3 req/h/IP) | Cooldown avec `retryAfterSeconds` |
| 503 | Steam coordinator down | Retry automatique (1.5s backoff) |

### Diagnostics d'import d'un match (`fetchSingleMatchResultById`)

| `error` | Signification | Traitement file / UI |
|:---|:---|:---|
| `not_ranked` | Le match existe mais `match_mode !== 4` | Statut `not_ranked`, retiré de la file |
| `season_2_blocked` | Match ranked appartenant à la **Saison 2** | Statut `failed` avec explication, retiré de la file, pas de fallback replay |
| `not_in_match` | Le compte connecté n'a pas joué ce match | Statut `failed`, retiré de la file |
| `rate_limited` | HTTP 429 | Statut `failed` jusqu'à `retryAfterSeconds` |
| `steam_unavailable` / `not_found` / `server_error` / `network_error` | Transitoire ou pas encore indexé | Conservé dans la file comme incomplet (retry ou récupération `.dem`) |

### Politique de refresh manuel uniquement

- L'API n'est **jamais appelée automatiquement** (aucune sync à la connexion du profil ni au démarrage). Le bouton refresh du header est le seul déclencheur.
- Les résultats API ont la **priorité de stockage la plus basse** : ils n'écrasent jamais les données locales ou SupaCloud (voir [Storage](Storage-FR)).
- `backfillRankedDataForMatches` ignore les matchs de Saison 2.

### Spécificités du rang (`rankStanding.ts`)

- **Eternus** (`rank === 11` ou progression flat ≥ 70 000) : la progression est affichée en **points absolus du ladder** (`progressMax = 0`) au lieu de `progress % 1000`.
- **Au-dessus d'Eternus I** (`rank === 11 && subrank > 1`) : les boucliers sont forcés à **0** (ladder au percentile, pas de système de boucliers).

- **Cooldown UI** : 120 secondes (`MANUAL_API_REFRESH_COOLDOWN_SECONDS` dans [`config.ts`](file:///c:/dev/lil-helper/src/config.ts)) entre chaque sync manuelle.
- **Batching** : Sync en chunks de 4 matchs parallèles.
- **Audit** : Chaque requête est enregistrée dans `apiLogger.ts` et inspectable dans `ApiTelemetryPanel.tsx`.

---
