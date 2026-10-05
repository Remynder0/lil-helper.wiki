*Language: [???? Fran�ais](Match-Queue-FR)*

# 12. Match Queue — Queue & Recovery

> **Key File**: [`matchQueue.ts`](file:///c:/dev/deadlock-analyse/src/services/matchQueue.ts)

### Match Statuses

| Status | Description |
|:---|:---|
| `pending` | Detected, waiting for sync |
| `syncing` | Sync in progress |
| `synced` | Successfully synced ✅ |
| `failed` | Sync failed (rate limit, 503, etc.) |
| `not_ranked` | Non-ranked match, ignored |

### Blocked Match Rule

```typescript
export function isMatchBlocked(match: QueuedMatch, now = Date.now()): boolean {
  return match.status !== 'synced' && (now - match.detectedAt >= ONE_DAY_MS);
}
```
> [!WARNING]
> A match is considered **blocked** if it was detected **more than 24 hours ago** and hasn't synced. The UI offers recovery via `.dem` parsing.

---
