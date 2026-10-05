*Langue : [???? English](Deadlock-API)*

# 14. API Deadlock — Client REST & Rate Limiting

> **Fichier clé** : [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts)

### Endpoints utilisés

| Endpoint | Méthode | Description |
|:---|:---:|:---|
| `/v1/players/steam-search` | GET | Recherche de profils Steam par pseudo/ID |
| `/v1/players/{id}/match-history` | GET | Historique filtré `match_mode === 4` (ranked) |
| `/v1/matches/{id}/metadata` | GET | 12 joueurs, timeline, objectifs, ranked data |
| `/v1/players/{id}/rank` | GET | Badge, subrank, progression, shields |
| `/v1/analytics/badge-distribution` | GET | Distribution globale des rangs (percentiles) |

### Gestion des erreurs

| Code HTTP | Diagnostic | Action |
|:---:|:---|:---|
| 200 | OK | Traitement normal |
| 404 | Match non trouvé | Tentative via `.dem` |
| 429 | Rate limit (3 req/h/IP) | Cooldown avec `retryAfterSeconds` |
| 503 | Steam coordinator down | Retry automatique (1.5s backoff) |
| 5xx | Erreur serveur | Message d'erreur affiché |

### Protections

- **Cooldown UI** : 2 minutes entre chaque sync manuelle
- **Batching** : Sync en chunks de 4 matchs parallèles
- **API Key** : Support optionnel via `X-API-KEY` header
- **Audit** : Chaque requête logguée dans `apiLogger.ts` (méthode, URL, status, durée)

---
