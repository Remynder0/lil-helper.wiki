*Language: [🇫🇷 Français](Lane-Outcome-FR)*

# 6. Lane Outcome Rule — Heuristics

> **Key File**: [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts) — `computeLaneOutcome`

### Decision Algorithm

The heuristic is **source-agnostic**: it works identically with API data and `.dem` data.

```mermaid
flowchart TD
    START["Duo souls @ T=720s<br/>+ Guardian Timestamps"] --> R1{"Soul diff >= 5000?"}
    R1 -->|Yes| WON1["✅ Lane Won"]
    R1 -->|"Soul diff <= -5000"| LOST1["❌ Lane Lost"]
    R1 -->|No| R2{"Guardian advantage<br/>>= 240s (4 min)?"}
    R2 -->|Yes| WON2["✅ Lane Won"]
    R2 -->|"<= -240s"| LOST2["❌ Lane Lost"]
    R2 -->|No| R3{"Soul diff >= 3000<br/>AND Guardian >= 120s?"}
    R3 -->|Yes| WON3["✅ Lane Won"]
    R3 -->|"<= -3000 AND <= -120s"| LOST3["❌ Lane Lost"]
    R3 -->|No| EVEN["⚖️ Lane Even"]
```

### Guardian Advantage

```
guardianTimeAdvantage = myGuardianDeathTime − enemyGuardianDeathTime
```
*(Note: This strictly compares the Tier 1 Guardians on the player's specific lane, not the entire map)*

- **Positive** = our guardian survived longer (good)
- **Negative** = our guardian fell first (bad)

### Reference Timestamp

- **Preferred**: T = 720s (12 minutes)
- **Fallback**: T = 540s (9 minutes) if 12-min data is unavailable

---
