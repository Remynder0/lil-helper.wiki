*Language: [🇫🇷 Français](Draft-Advisor-FR)*

# 8. Draft Advisor — Combinatorial Optimizer

> **Key File**: [`draftAdvisor.ts`](file:///c:/dev/lil-helper/src/services/analytics/draftAdvisor.ts)

### Overview

The Draft Advisor evaluates **all possible combinations** of Picks + Lane Swaps:
- **Hero**: Current hero OR any available hero with enough matches
- **Lane**: Assigned lane OR swap with an ally on another lane

### Weighted Lane Score

$$\text{Score} = \frac{3.0 \times \text{LaneVsDirect} + 2.0 \times \text{LanePartnerSyn} + 1.5 \times \text{GenVsEnemy} + 1.0 \times \text{GenAllySyn} + 1.0 \times \text{PersonalBaseline}}{\text{TotalWeight}}$$

| Factor | Weight | Source |
|:---|:---:|:---|
| Direct lane history vs opponent | **3.0** | Lane-specific matchup history |
| Synergy with duo partner | **2.0** | Lane-specific ally history |
| Global winrate vs enemy (fallback) | **1.5** | General match history vs enemy |
| Global synergy with ally (fallback) | **1.0** | General ally synergy history |
| Personal baseline winrate | **1.0** | Overall hero win rate |

### 4 Possible Action Types

| Type | Description |
|:---|:---|
| `stay_current` | Keep the current hero and assigned lane |
| `switch_hero_only` | Switch hero, stay in the same lane |
| `swap_lane_only` | Request a lane swap with a teammate |
| `swap_lane_and_switch_hero` | Switch hero AND swap lane with a teammate |

### Two Final Options

| Option | Description | Control |
|:---|:---|:---|
| **Option 1** | Absolute best action (all permutations) | May require teammate approval |
| **Option 2** | Best action **without swap** | 100% under your control |

### Result Sorting

1. Priority to **representative** actions (≥ threshold matches)
2. Then sorted by **projected win rate** descending
3. Tie-breaker: prefer actions **without lane swap**

---
