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
| `/v1/players/{id}/match-history` | GET | Historique filtré `match_mode === 4` (ranked) |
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

- **Cooldown UI** : 120 secondes (`MANUAL_API_REFRESH_COOLDOWN_SECONDS` dans [`config.ts`](file:///c:/dev/lil-helper/src/config.ts)) entre chaque sync manuelle.
- **Batching** : Sync en chunks de 4 matchs parallèles.
- **Audit** : Chaque requête est enregistrée dans `apiLogger.ts` et inspectable dans `ApiTelemetryPanel.tsx`.

---
