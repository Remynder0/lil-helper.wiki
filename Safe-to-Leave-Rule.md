*Language: [???? Fran�ais](Safe-to-Leave-FR)*

# 17. Safe to Leave / Abandon Rule

> **Key File**: [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts) — `convertToAppMatch`

### `player_match_outcome === 5` Logic

When a player has `player_match_outcome === 5` (Safe to Leave / Abandon detected):

```mermaid
flowchart TD
    STL["player_match_outcome = 5<br/>(Safe to Leave)"] --> WINNER{"Did player team<br/>Win ?"}
    WINNER -->|Yes| WIN["result = 'win' ✅"]
    WINNER -->|No| LEAVER{"A teammate leaved ?<br/>(abandon_match_time_s > 0)"}
    LEAVER -->|Yes| CANCEL["result = 'cancel' ⚪<br/>(no points loss)"]
    LEAVER -->|No| LOSS["result = 'loss' ❌<br/>(ennemy leaved, count match)"]
```

| Scenario | Result |
|:---|:---|
| Safe to Leave + **victory** | `win` |
| Safe to Leave + defeat + **ally left** | `cancel` (immune) |
| Safe to Leave + defeat + **enemy left** | `loss` (counts normally) |
