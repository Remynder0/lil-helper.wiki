*Language: [🇫🇷 Français](Regle-des-5-10-FR)*

# 7. Representativeness Rule — The 5/10 Rule

> **Key Files**: [`global.ts`](file:///c:/dev/lil-helper/src/services/analytics/global.ts), [`config.ts`](file:///c:/dev/lil-helper/src/config.ts) (`ANALYTICS_SAMPLE_CONFIG`)

### Representativeness Thresholds (Matchups/Synergies)

| Total Matches Played | Minimum Threshold | Meaning |
|:---:|:---:|:---|
| < 100 matches | **5 matches** | Stats considered reliable after 5 encounters |
| ≥ 100 matches | **10 matches** | Threshold raised to prevent statistical anomalies |

```typescript
export function getSampleThreshold(totalMatches: number): number {
  return totalMatches < 100 ? 5 : 10;
}
```

### Representativeness Thresholds (Specific Lanes)

Lane encounters are rarer, so thresholds are **lower**:

| Total Matches | Lane Threshold |
|:---:|:---:|
| < 50 matches | **2 matches** |
| < 100 matches | **3 matches** |
| ≥ 100 matches | **5 matches** |

```typescript
export function getLaneSampleThreshold(totalMatches: number): number {
  if (totalMatches < 50) return 2;
  if (totalMatches < 100) return 3;
  return 5;
}
```

### System Impact

- **Non-representative** heroes are **excluded** from draft recommendations.
- Non-representative matchups are **grayed out** in the UI.
- The Draft Advisor **prioritizes** actions based on representative data.
- Switch candidate heroes must have `≥ threshold` matches played.

---
