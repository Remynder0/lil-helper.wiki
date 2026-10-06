*Language: [🇫🇷 Français](API-Deadlock-FR)*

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

### Protections

- Handles Rate Limits (HTTP 429) with `retryAfterSeconds`.
- Handles Steam Coordinator down (HTTP 503) with auto-retry of 1.5s.
- **UI Cooldown**: 2 minutes between manual syncs.
- **Batching**: Syncs in chunks of 4 parallel matches.

---
