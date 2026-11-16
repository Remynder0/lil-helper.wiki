*Language: [🇫🇷 Français](Safe-to-Leave-FR)*

# 17. Safe to Leave / Abandon Rule

> **Key File**: [`deadlockApi.ts`](file:///c:/dev/lil-helper/src/services/api/deadlockApi.ts) — `PLAYER_MATCH_OUTCOME` & `convertToAppMatch`

### Official `EPlayerMatchOutcome` Enum (`0–5`)

From Deadlock's Source 2 protobuf schema (`boon-proto`):

| Value | Valve Constant | Meaning | App Result |
| :---: | :--- | :--- | :---: |
| `0` | `k_EPlayerMatchOutcome_Invalid` | Undefined / fallback to `winning_team` or `match_result` | `win` / `loss` / `cancel` |
| `1` | `k_EPlayerMatchOutcome_Win` | Standard victory *(unless player abandoned)* | `win` |
| `2` | `k_EPlayerMatchOutcome_Loss` | Standard defeat | `loss` |
| `3` | `k_EPlayerMatchOutcome_Penalized` | Player abandoned / AFK / disconnected too long | **`loss`** *(always)* |
| `4` | `k_EPlayerMatchOutcome_PenalizedParty` | Pre-made party member abandoned (anti-boosting penalty) | **`loss`** *(always)* |
| `5` | `k_EPlayerMatchOutcome_NotScored` | Safe to Leave / Not Scored | See decision tree |

### Decision Logic in `convertToAppMatch`

```mermaid
flowchart TD
    OUT["player_match_outcome / myPlayerMeta"] --> AB{"Self abandoned<br/>(abandon_match_time_s > 0)<br/>OR outcome ∈ {3, 4}?"}
    AB -->|Yes| LOSS_AB["result = 'loss' ❌<br/>(always penalized)"]
    AB -->|No| CODE{"outcome?"}
    CODE -->|"1 (Win)"| WIN1["result = 'win' ✅"]
    CODE -->|"2 (Loss)"| LOSS1["result = 'loss' ❌"]
    CODE -->|"5 (NotScored)"| WINNER{"Did player's team<br/>win?"}
    WINNER -->|Yes| WIN2["result = 'win' ✅"]
    WINNER -->|No| LEAVER{"Did ANOTHER ally abandon?<br/>(p != self, abandon_match_time_s > 0)"}
    LEAVER -->|Yes| CANCEL["result = 'cancel' ⚪<br/>(safe to leave immunity)"]
    LEAVER -->|No| LOSS2["result = 'loss' ❌<br/>(enemy left, match counts)"]
```

| Scenario | Result |
| :--- | :--- |
| Player abandoned (`3`, or self `abandon_match_time_s > 0`), even if team won 5v6 | `loss` |
| Party member abandoned (`4`), even if team won 5v6 | `loss` |
| Safe to Leave (`5`) + **victory** | `win` |
| Safe to Leave (`5`) + defeat + **another ally left** | `cancel` (immune) |
| Safe to Leave (`5`) + defeat + **enemy left** | `loss` (counts normally) |

---

> [!TIP]
> Deadlock also tracks abandon penalties in `EPenaltyReason` (`Abandon`, `DisconnectedTooLong`, `Afk`, `DisconnectedTooLongPregame`), `ranked_delta_abandon`, matchmaking cooldowns (`k_eFeatureBanReason_MatchAbandons`), and Low Priority Queue (`low_pri_pool`).
