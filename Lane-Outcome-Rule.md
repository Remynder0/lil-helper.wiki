*Language: [🇫🇷 Français](Lane-Outcome-FR)*

# 6. Lane Outcome Rule — Heuristics

> **Key File**: [`laneOutcome.ts`](file:///c:/dev/lil-helper/src/services/api/laneOutcome.ts) — `computeLaneOutcome` & `calculateLaneOutcome`

### Decision Algorithm

The heuristic is **source-agnostic**: it works identically with Deadlock API metadata and offline `.dem` replay data.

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

### Detailed Rules

| # | Condition | Result |
|:---:|:---|:---:|
| 1 | Soul difference ≥ **5,000** | **Won** |
| 1 | Soul difference ≤ **−5,000** | **Lost** |
| 2 | Guardian advantage ≥ **240s** (4 min) | **Won** |
| 2 | Guardian advantage ≤ **−240s** | **Lost** |
| 3 | Soul diff ≥ **3,000** AND Guardian advantage ≥ **120s** (2 min) | **Won** |
| 3 | Soul diff ≤ **−3,000** AND Guardian advantage ≤ **−120s** | **Lost** |
| 4 | Otherwise | **Even** |

### Reference Timestamp

- **Preferred**: T = 720s (12 minutes)
- **Fallback**: T = 540s (9 minutes) if 12-min data is unavailable

### Guardian Advantage

```text
guardianTimeAdvantage = myGuardianDeathTime − enemyGuardianDeathTime
```

*(Note: This strictly compares the Tier 1 Guardians on the player's specific lane, not the entire map).*

- **Positive** = our guardian survived longer (good)
- **Negative** = our guardian fell first (bad)

---
