*Language: [🇫🇷 Français](API-Deadlock-FR)*

# 14. Deadlock API — Modular REST Client & Rate Limiting

> **Key Directory**: [`src/services/api/`](file:///c:/dev/lil-helper/src/services/api/)

### Modular Architecture

| Module | Responsibility |
|:---|:---|
| [`apiClient.ts`](file:///c:/dev/lil-helper/src/services/api/apiClient.ts) | Instrumented `apiFetch` client, headers (`X-API-KEY`), and telemetry logging |
| [`steamSearch.ts`](file:///c:/dev/lil-helper/src/services/api/steamSearch.ts) | `SteamID64` / `AccountID` extraction and Steam profile search |
| [`laneOutcome.ts`](file:///c:/dev/lil-helper/src/services/api/laneOutcome.ts) | Source-agnostic lane outcome algorithm (12m/9m souls + Guardian timings) |
| [`rankStanding.ts`](file:///c:/dev/lil-helper/src/services/api/rankStanding.ts) | Official rank badge, subrank progress, demotion shields & server percentiles |
| [`deadlockApi.ts`](file:///c:/dev/lil-helper/src/services/api/deadlockApi.ts) | Ranked match history sync, metadata enrichment & barrel re-exports |
| [`apiLogger.ts`](file:///c:/dev/lil-helper/src/services/api/apiLogger.ts) | Ring-buffer HTTP telemetry store for the Diagnostic Dashboard |

### Endpoints Used

| Endpoint | Method | Description |
|:---|:---:|:---|
| `/v1/players/steam-search` | GET | Steam profile search by persona name or ID |
| `/v1/players/{id}/match-history` | GET | Match history filtered by `match_mode === 4` (ranked) **and Season 1 only** (`!isSeason2Match`) |
| `/v1/matches/{id}/metadata` | GET | 12 players, timeline, objectives, ranked badges |
| `/v1/players/{id}/rank` | GET | Badge, subrank, progression, shields |
| `/v1/analytics/badge-distribution` | GET | Global rank distribution (percentiles) |

### Error Handling & Protections

| HTTP Status | Diagnostic | Action |
|:---:|:---|:---|
| 200 | OK | Normal processing |
| 404 | Match not found | Fallback recovery via `.dem` replay |
| 429 | Rate limit (3 req/h/IP) | Cooldown with `retryAfterSeconds` |
| 503 | Steam coordinator down | Automatic retry (1.5s backoff) |

### Single-Match Import Diagnostics (`fetchSingleMatchResultById`)

| `error` | Meaning | Queue / UI handling |
|:---|:---|:---|
| `not_ranked` | Match exists but `match_mode !== 4` | Status `not_ranked`, removed from queue |
| `season_2_blocked` | Ranked match belongs to **Season 2** | Status `failed` with explanation, removed from queue, no replay fallback |
| `not_in_match` | Connected account did not play this match | Status `failed`, removed from queue |
| `rate_limited` | HTTP 429 | Status `failed` until `retryAfterSeconds` |
| `steam_unavailable` / `not_found` / `server_error` / `network_error` | Transient or not yet indexed | Kept in queue as incomplete (retry or `.dem` recovery) |

### Manual-Only Refresh Policy

- The API is **never called automatically** (no sync on profile connection or app start). The header refresh button is the only trigger.
- API results have the **lowest storage priority**: they never overwrite local or SupaCloud data (see [Storage](Storage-Persistence)).
- `backfillRankedDataForMatches` skips Season 2 matches.

### Rank Standing Specifics (`rankStanding.ts`)

- **Eternus** (`rank === 11` or flat progress ≥ 70,000): progress is shown as **absolute ladder points** (`progressMax = 0`) instead of `progress % 1000`.
- **Above Eternus I** (`rank === 11 && subrank > 1`): demotion shields are forced to **0** (percentile ladder, no shield system).

- **UI Cooldown**: 120 seconds (`MANUAL_API_REFRESH_COOLDOWN_SECONDS` in [`config.ts`](file:///c:/dev/lil-helper/src/config.ts)) between manual syncs.
- **Batching**: Syncs metadata in chunks of 4 parallel matches.
- **Audit**: Every request is logged in `apiLogger.ts` and inspectable in `ApiTelemetryPanel.tsx`.

---
