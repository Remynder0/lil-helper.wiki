*Language: [🇫🇷 Français](Regle-des-5-10-FR)*

# 7. Representativeness Rule — The 5/10 Rule

> **Key File**: [`global.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/global.ts)

### Representativeness Thresholds (Matchups/Synergies)

| Total Matches Played | Minimum Threshold | Meaning |
|:---:|:---:|:---|
| < 100 matches | **5 matches** | Stats considered reliable after 5 encounters |
| >= 100 matches | **10 matches** | Threshold raised to prevent anomalies |

### Representativeness Thresholds (Specific Lanes)

Lane encounters are rarer, so thresholds are **lower**:

| Total Matches | Lane Threshold |
|:---:|:---:|
| < 50 matches | **2 matches** |
| < 100 matches | **3 matches** |
| >= 100 matches | **5 matches** |

### System Impact

- **Non-representative** heroes are **excluded** from draft recommendations.
- Non-representative matchups are **grayed out** in the UI.
- The Draft Advisor **prioritizes** actions based on representative data.
- Switch candidate heroes must have `>= threshold` matches played.

---
