*Langue : [🇬🇧 English](Ranked-Seasons)*

# 6. Saisons Ranked — Isolation Saison 1 & Blocage Saison 2

> **Fichiers clés** : [`seasonConfig.ts`](file:///c:/dev/lil-helper/src/services/ranked/seasonConfig.ts), [`deadlockApi.ts`](file:///c:/dev/lil-helper/src/services/api/deadlockApi.ts), [`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts), [`matchQueue.ts`](file:///c:/dev/lil-helper/src/services/logs/matchQueue.ts), [`useMatchStore.ts`](file:///c:/dev/lil-helper/src/stores/useMatchStore.ts)

### Frontière mondiale de la Saison 2

La Saison 2 ranked a introduit de nouvelles règles de progression (delta de base passé de **±300** à **±350**, règles de badges encore à l'étude). Tant que les règles Saison 2 ne sont pas implémentées, **seuls les matchs de Saison 1 sont enregistrés** :

| Constante | Valeur | Signification |
|:---|:---|:---|
| `SEASON_2_START_MATCH_ID` | `131890899` | Premier match ranked mondial de Saison 2 |
| `SEASON_2_START_TIMESTAMP_MS` | `1793912838000` | `2026-11-05T21:07:18.000Z` |
| `SEASON_1_RANKED_DELTA_BASE` | `300` | Variation de points de base en Saison 1 |
| `SEASON_2_RANKED_DELTA_BASE` | `350` | Variation de points de base en Saison 2 |

### Logique de détection (`isSeason2Match`)

Un match (`Match`, entrée API brute, métadonnées ou élément de file d'attente) est classé en Saison 2 dès qu'**un seul** de ces critères est vrai :

1. `matchId` / `match_id` / suffixe numérique de `id` $\ge 131890899$
2. `Math.abs(rankedDelta ?? ranked_delta ?? desired_progress_change) === 350`
3. `start_time` (secondes ou ms) $\ge 1793912838000$
4. Timestamp de `date` $\ge$ `2026-11-05T21:07:18.000Z`

Helpers : `isSeason1Match(candidate)` (`!isSeason2Match`) et `getMatchSeason(candidate)` (`1 | 2`).

### Points de blocage (défense en profondeur)

```mermaid
flowchart TD
    S2["Match avec isSeason2Match() === true"] --> API["deadlockApi.ts<br/>• fetchPlayerRankedMatches : filtré<br/>• fetchSingleMatchResultById : 'season_2_blocked'<br/>• backfillRankedDataForMatches : ignoré"]
    S2 --> QUEUE["matchQueue.ts & useProfileSync.ts<br/>• addMatchToQueue : rejeté<br/>• récupération file : stoppé et retiré"]
    S2 --> UI["UI & Formulaire<br/>• MatchForm.tsx : erreur de validation<br/>• ReplayRecoveryModal.tsx : ignoré<br/>• HistoryList.tsx & MatchQueuePanel.tsx"]
    S2 --> STORE["useMatchStore.ts & storage.ts<br/>• loadMatches : filtré<br/>• persistMatch / persistMatches / importMatchesJson<br/>• syncMatchesWithCloud & saveTrackedPendingMatch"]
```

---
