*Language: [???? Fran�ais](Match-History-FR)*

# 12. Match History — Tracking & Recovery

> **Key File**: [`matchQueue.ts`](file:///c:/dev/deadlock-analyse/src/services/matchQueue.ts)

### History Statuses

| Status | Description |
|:---|:---|
| `pending` | Detected, waiting for sync |
| `syncing` | Sync in progress |
| `synced` | Successfully synced ✅ |
| `failed` | Sync failed (rate limit, 503, etc.) |
| `not_ranked` | Non-ranked match (automatically deleted from history) |

### Blocked Match Rule

```typescript
export function isMatchBlocked(match: QueuedMatch, now = Date.now()): boolean {
  return match.status !== 'synced' && (now - match.detectedAt >= FIVE_HOURS_MS);
}
```
> [!WARNING]
> A match is considered **blocked** if it was detected **more than 5 hours ago** and hasn't synced. The UI offers recovery via `.dem` parsing. Additionally, clicking "Sync" attempts to sync all pending matches in the history alongside fetching new matches.

---
