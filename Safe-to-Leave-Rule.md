*Language: [🇫🇷 Français](Safe-to-Leave-FR)*

# 17. Safe to Leave / Abandon Rule

> **Key File**: [`deadlockApi.ts`](file:///c:/dev/lil-helper/src/services/api/deadlockApi.ts) — `convertToAppMatch`

### `player_match_outcome === 5` Logic

When a player has `player_match_outcome === 5` (Safe to Leave / Abandon detected):

```mermaid
flowchart TD
    STL["player_match_outcome = 5<br/>(Safe to Leave)"] --> WINNER{"Did player's team<br/>win?"}
    WINNER -->|Yes| WIN["result = 'win' ✅"]
    WINNER -->|No| LEAVER{"Did an ally abandon?<br/>(abandon_match_time_s > 0)"}
    LEAVER -->|Yes| CANCEL["result = 'cancel' ⚪<br/>(no ranked penalty)"]
    LEAVER -->|No| LOSS["result = 'loss' ❌<br/>(enemy left, match counts)"]
```

| Scenario | Result |
|:---|:---|
| Safe to Leave + **victory** | `win` |
| Safe to Leave + defeat + **ally left** | `cancel` (immune) |
| Safe to Leave + defeat + **enemy left** | `loss` (counts normally) |

---

> [!TIP]
> This wiki is generated from an exhaustive analysis of the source code. For any rule modification, reference files are linked at the top of each section.
