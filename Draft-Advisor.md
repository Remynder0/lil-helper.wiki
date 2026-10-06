*Language: [🇫🇷 Français](Draft-Advisor-FR)*

# 8. Draft Advisor — Combinatorial Optimizer

> **Key File**: [`draftAdvisor.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/draftAdvisor.ts)

The Draft Advisor evaluates **all possible combinations** of Picks + Lane Swaps.

### Weighted Lane Score

$$\text{Score} = \frac{3.0 \times \text{Direct} + 2.0 \times \text{Duo} + 1.5 \times \text{GenEnemy} + 1.0 \times \text{GenAlly} + 1.0 \times \text{Base}}{\text{TotalWeight}}$$

### Two Final Options

| Option | Description | Control |
|:---|:---|:---|
| **Option 1** | Absolute best action (all permutations) | May require teammate approval |
| **Option 2** | Best action **without swap** | 100% under your control |

---
