*Language: [???? Fran�ais](Safe-to-Leave-FR)*

# 17. Safe to Leave / Abandon Rule

> **Key File**: [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts) — `convertToAppMatch`

### `player_match_outcome === 5` Logic

When a player has `player_match_outcome === 5` (Safe to Leave / Abandon detected):

| Scenario | Result |
|:---|:---|
| Safe to Leave + **victory** | `win` |
| Safe to Leave + defeat + **ally left** | `cancel` (immune) |
| Safe to Leave + defeat + **enemy left** | `loss` (counts normally) |
