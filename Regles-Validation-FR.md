*Langue : [???? English](Validation-Rules)*

# 16. Règles de Validation — Draft Input

> **Fichier clé** : [`match.ts`](file:///c:/dev/deadlock-analyse/src/types/match.ts) — fonction `validateMatchInput`

### Règles strictes

| Règle | Validation |
|:---|:---|
| **1 héro joué** | `myHeroId` doit être sélectionné |
| **5 alliés exactement** | `allies.length === 5` |
| **6 ennemis exactement** | `enemies.length === 6` |
| **Side requis** | `hidden_king` ou `archmother` |
| **Résultat requis** | `win`, `loss`, ou `cancel` |
| **12 héros uniques** | Aucun doublon autorisé entre les deux équipes |

```typescript
const duplicates = allHeroIds.filter((id, index) => allHeroIds.indexOf(id) !== index);
if (duplicates.length > 0) {
  errors.push({ field: 'draft', message: 'A hero cannot be picked more than once in the same match.' });
}
```

---
