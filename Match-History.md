*Language: [🇫🇷 Français](Match-History-FR)*

# 12. Match History — Tracking & Recovery

> **Key Files**: [`matchQueue.ts`](file:///c:/dev/lil-helper/src/services/logs/matchQueue.ts), [`HistoryList.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryList.tsx), [`HistoryRankStandingCards.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryRankStandingCards.tsx), [`HistoryMatchCard.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryMatchCard.tsx), [`ReplayRecoveryModal.tsx`](file:///c:/dev/lil-helper/src/components/history/ReplayRecoveryModal.tsx)

### History Statuses

| Status | Description |
|:---|:---|
| `pending` | Detected in `console.log` or manually queued, waiting for sync |
| `syncing` | Sync in progress |
| `synced` | Successfully synced ✅ |
| `failed` | Sync failed (rate limit, 503, or not yet indexed) |
| `not_ranked` | Non-ranked / casual match |

### Blocked Match Rule (> 5h)

```typescript
// matchQueue.ts
export const FIVE_HOURS_MS = 5 * 60 * 60 * 1000;

// HistoryList.tsx (handleSyncIncompleteMatch)
const elapsedMs = Date.now() - new Date(m.date).getTime();
const isOlderThan5h = elapsedMs >= FIVE_HOURS_MS;
```

> [!WARNING]
> An incomplete match is considered **blocked** if it started **more than 5 hours ago** (`FIVE_HOURS_MS`) and hasn't been indexed by the Valve API yet. Clicking "Synchronize" on a blocked match opens [`ReplayRecoveryModal.tsx`](file:///c:/dev/lil-helper/src/components/history/ReplayRecoveryModal.tsx) for offline `.dem` replay parsing.
>
> **Season 2 Protection**: [`addMatchToQueue`](file:///c:/dev/lil-helper/src/services/logs/matchQueue.ts) rejects Season 2 matches immediately, [`HistoryList.tsx`](file:///c:/dev/lil-helper/src/components/history/HistoryList.tsx) stops without fallback on `season_2_blocked`, and history filtering uses the unified [`HeroFilter.tsx`](file:///c:/dev/lil-helper/src/components/HeroFilter.tsx) bar (ranked Season 1 matches only).

### Pub/Sub Pattern

```typescript
const listeners = new Set<QueueListener>();
export function subscribeToMatchQueue(callback: QueueListener): () => void;
```

### Elapsed Duration Format

```text
≥ 1 day    : "7d 2h 15m"
≥ 1 hour   : "3h 45m"
< 1 hour   : "12m"
< 1 minute : "< 1m"
```

---
