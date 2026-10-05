*Language: [???? Fran�ais](API-Deadlock-FR)*

# 14. Deadlock API — REST Client & Rate Limiting

> **Key File**: [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts)

### Endpoints Used

| Endpoint | Method | Purpose |
|:---|:---:|:---|
| `/v1/players/steam-search` | GET | Profile search |
| `/v1/players/{id}/match-history` | GET | History (filtered `match_mode === 4`) |
| `/v1/matches/{id}/metadata` | GET | 12 players, timeline, objectives |
| `/v1/players/{id}/rank` | GET | Badge, subrank, progression |
| `/v1/analytics/badge-distribution` | GET | Global rank distribution |

### Error Management

| HTTP Code | Diagnosis | Action |
|:---:|:---|:---|
| 404 | Match not found | Try via `.dem` |
| 429 | Rate limit (3 req/h/IP) | Cooldown with `retryAfterSeconds` |
| 503 | Steam coordinator down | Auto-retry (1.5s backoff) |

### Protections

- **UI Cooldown**: 2 minutes between manual syncs.
- **Batching**: Syncs in chunks of 4 parallel matches.
- **API Key**: Optional support via `X-API-KEY` header.

---
