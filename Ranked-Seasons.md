*Language: [🇫🇷 Français](Saisons-Ranked-FR)*

# 6. Ranked Seasons — Season 1 Isolation & Season 2 Block

> **Key Files**: [`seasonConfig.ts`](file:///c:/dev/lil-helper/src/services/ranked/seasonConfig.ts), [`deadlockApi.ts`](file:///c:/dev/lil-helper/src/services/api/deadlockApi.ts), [`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts), [`matchQueue.ts`](file:///c:/dev/lil-helper/src/services/logs/matchQueue.ts), [`useMatchStore.ts`](file:///c:/dev/lil-helper/src/stores/useMatchStore.ts)

### Worldwide Season Boundary

Ranked Season 2 introduced new progression rules (base delta shifted from **±300** to **±350**, plus badge rules still under study). Until Season 2 rules are implemented, **only Season 1 matches are recorded**:

| Constant | Value | Meaning |
|:---|:---|:---|
| `SEASON_2_START_MATCH_ID` | `131890899` | First Season 2 ranked match worldwide |
| `SEASON_2_START_TIMESTAMP_MS` | `1793912838000` | `2026-11-05T21:07:18.000Z` |
| `SEASON_1_RANKED_DELTA_BASE` | `300` | Season 1 base point change |
| `SEASON_2_RANKED_DELTA_BASE` | `350` | Season 2 base point change |

### Detection Logic (`isSeason2Match`)

A match candidate (`Match`, raw API entry, metadata, or queue item) is classified as Season 2 if **any** of the following holds:

1. `matchId` / `match_id` / numeric suffix of `id` $\ge 131890899$
2. `Math.abs(rankedDelta ?? ranked_delta ?? desired_progress_change) === 350`
3. `start_time` (seconds or ms) $\ge 1793912838000$
4. `date` timestamp $\ge$ `2026-11-05T21:07:18.000Z`

Helpers: `isSeason1Match(candidate)` (`!isSeason2Match`) and `getMatchSeason(candidate)` (`1 | 2`).

### Enforcement Points (Defense-in-Depth)

```mermaid
flowchart TD
    S2["Match where isSeason2Match() === true"] --> API["deadlockApi.ts<br/>• fetchPlayerRankedMatches: filtered out<br/>• fetchSingleMatchResultById: 'season_2_blocked'<br/>• backfillRankedDataForMatches: skipped"]
    S2 --> QUEUE["matchQueue.ts & useProfileSync.ts<br/>• addMatchToQueue: rejected<br/>• queue recovery: stops polling & removes"]
    S2 --> UI["UI & Form<br/>• MatchForm.tsx: validation error<br/>• ReplayRecoveryModal.tsx: discarded<br/>• HistoryList.tsx & MatchQueuePanel.tsx"]
    S2 --> STORE["useMatchStore.ts & storage.ts<br/>• loadMatches: filtered<br/>• persistMatch / persistMatches / importMatchesJson<br/>• syncMatchesWithCloud & saveTrackedPendingMatch"]
```

---
