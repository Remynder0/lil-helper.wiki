*Language: [🇫🇷 Français](Regles-Validation-FR)*

# 16. Validation Rules — Draft Input

> **Key File**: [`match.ts`](file:///c:/dev/lil-helper/src/types/match.ts) — `validateMatchInput`

### Strict Rules

| Rule | Validation |
|:---|:---|
| **1 played hero** | `myHeroId` must be selected |
| **Exactly 5 allies** | `allies.length === 5` |
| **Exactly 6 enemies** | `enemies.length === 6` |
| **Side required** | `hidden_king` or `archmother` |
| **Result required** | `win`, `loss`, or `cancel` |
| **12 unique heroes** | No duplicates allowed across or within teams |

```typescript
const duplicates = allHeroIds.filter((id, index) => allHeroIds.indexOf(id) !== index);
if (duplicates.length > 0) {
  errors.push({ field: 'draft', message: 'A hero cannot be picked more than once in the same match.' });
}
```

---
