*Language: [🇫🇷 Français](Draft-Recommendations-FR)*

# 9. Draft Recommendations — Pick Scoring

> **Key File**: [`draftRecommendations.ts`](file:///c:/dev/lil-helper/src/services/analytics/draftRecommendations.ts)

### Composite Score

> [!NOTE]
> In Deadlock's current system, all players spawn simultaneously with a pre-selected hero (45s window to swap). Upon a successful OCR scan, the app captures the full 6v6 draft and always uses the full 3-factor calculation.
> The partial situations below are only triggered during manual draft simulation, or as future-proofing for an eventual sequential Ranked Draft mode.

| Context (Manual or OCR) | Baseline WR | Enemy Matchup | Ally Synergy |
|:---|:---:|:---:|:---:|
| **Full Draft (Standard Case)** | **Weight: 35%** | **Weight: 40%** | **Weight: 25%** |
| Only Enemies inputted manually | **Weight: 45%** | **Weight: 55%** | — |
| Only Allies inputted manually | **Weight: 55%** | — | **Weight: 45%** |
| No heroes inputted | **100%** | — | — |

### Experience Bonus

```typescript
if (totalGamesPiloted >= 30) {
  overallScore = Math.min(100, overallScore + 2);
}
```

**+2 point** bonus for heroes with 30+ matches played (high confidence).

### Filtering

- Only **representative** heroes (≥ 5/10 threshold) are recommended
- Heroes already picked or banned are excluded
- Primary reason is generated in natural language (e.g. "Counters Bebop & Haze (+15% WR)")

### Recommendation Categories

| Advantage | Meaning |
|:---|:---|
| `advantage ≥ +15%` and representative | **Strong Counter** |
| `advantage ≤ -15%` and representative | **Hard Countered** (warning) |
| `synergy ≥ +15%` and representative | **High Synergy** |

---
