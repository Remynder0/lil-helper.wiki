*Language: [???? Fran�ais](Regles-Ranked-FR)*

# 5. Ranked Rules — Progression & Shields

> **Key File**: [`rankedCalculator.ts`](file:///c:/dev/deadlock-analyse/src/services/rankedCalculator.ts)

### Rank Structure

- Each **tier** contains **6 subranks** (I to VI)
- Each **subrank** = **1,000 points** (6,000 points per full tier)
- Badge = `tier * 10 + subrank` (e.g. badge `13` = tier 1, subrank 3)

### Win Streak Points System

| Consecutive Win # | Points Earned |
|:---:|:---:|
| 1st | +300 |
| 2nd | +300 |
| 3rd | +370 |
| 4th | +390 |
| 5th | +410 |
| 6th+ | +430 |

### Defeats

- **Standard loss**: −300 points
- Total points **cannot** drop below 0.

### Demotion Shield Mechanism

```mermaid
flowchart TD
    LOSS["Defeat (-300 pts)"] --> CHECK{"Points above<br/>floor < 300?"}
    CHECK -->|Yes| SHIELD{"Shields > 0?"}
    SHIELD -->|Yes| CONSUME["Shield consumed ✨<br/>Points = subrank floor<br/>Effective loss limited"]
    SHIELD -->|No| DEMOTE["Demotion ⬇️<br/>Full -300 loss"]
    CHECK -->|No| NORMAL["Normal loss<br/>-300 points"]
```

#### Subrank Floor

```typescript
const subrankFloor = Math.floor(initialProgress / 1000) * 1000;
```

#### Shield Allocation

| Event | Shields Granted |
|:---|:---:|
| **Promotion** to subrank 1 of a new tier | **5** shields |
| **Promotion** to any other subrank | **2** shields |
| **Demotion** to subrank 1 | **5** shields |
| **Demotion** to any other subrank | **2** shields |

---
