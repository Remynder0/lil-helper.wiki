*Language: [???? Fran�ais](Regles-Validation-FR)*

# 16. Validation Rules — Draft Input

> **Key File**: [`match.ts`](file:///c:/dev/deadlock-analyse/src/types/match.ts)

### Strict Rules

| Rule | Validation |
|:---|:---|
| **1 played hero** | `myHeroId` must be selected |
| **Exactly 5 allies** | `allies.length === 5` |
| **Exactly 6 enemies** | `enemies.length === 6` |
| **Side required** | `hidden_king` or `archmother` |
| **Result required** | `win`, `loss`, or `cancel` |
| **12 Unique Heroes** | No duplicates allowed anywhere |

---
