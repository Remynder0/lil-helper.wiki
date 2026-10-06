*Language: [🇫🇷 Français](Draft-Advisor-FR)*

# 8. Draft Advisor — Combinatorial Optimizer

> **Key File**: [`draftAdvisor.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/draftAdvisor.ts)

### Overview

The Draft Advisor evaluates **all possible combinations** of Picks + Lane Swaps:
- **Hero**: Current hero OR any available hero with enough matches
- **Lane**: Assigned lane OR swap with an ally on another lane

### Weighted Lane Score

$$\text{Score} = \frac{3.0 \times \text{Direct} + 2.0 \times \text{Duo} + 1.5 \times \text{GenEnemy} + 1.0 \times \text{GenAlly} + 1.0 \times \text{Base}}{\text{TotalWeight}}$$

| Factor | Weight | Source |
|:---|:---:|:---|
| Direct lane history vs opponent | **3.0** | Lane-specific matchup history |
| Synergy with duo partner | **2.0** | Lane-specific ally history |
| Global winrate vs enemy (fallback) | **1.5** | General match history vs enemy |
| Global synergy with ally (fallback) | **1.0** | General ally synergy history |
| Personal baseline winrate | **1.0** | Overall hero win rate |

### Two Final Options

| Option | Description | Control |
|:---|:---|:---|
| **Option 1** | Absolute best action (all permutations) | May require teammate approval |
| **Option 2** | Best action **without swap** | 100% under your control |

---
