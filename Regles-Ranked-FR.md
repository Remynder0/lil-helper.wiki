*Langue : [???? English](Ranked-Rules)*

# 5. Règles du Ranked — Progression & Boucliers

> **Fichier clé** : [`rankedCalculator.ts`](file:///c:/dev/deadlock-analyse/src/services/rankedCalculator.ts)

### Structure des rangs

- Chaque **tier** contient **6 subranks** (I à VI)
- Chaque **subrank** = **1 000 points** (donc 6 000 pts par tier complet)
- Badge = `tier * 10 + subrank` (ex: badge `23` = tier 2, subrank 3)

### Barème des victoires consécutives (Win Streak)

| N° victoire consécutive | Points gagnés |
|:---:|:---:|
| 1ère | +300 |
| 2ème | +300 |
| 3ème | +370 |
| 4ème | +390 |
| 5ème | +410 |
| 6ème et + | +430 |

```typescript
export const WINSTREAK_POINTS: readonly number[] = [300, 300, 370, 390, 410, 430];
```

### Défaites

- **Perte standard** : −300 points
- La perte **ne peut pas** descendre en dessous de 0 total

### Mécanisme des boucliers de rétrogradation

```mermaid
flowchart TD
    LOSS["Défaite (-300 pts)"] --> CHECK{"Points au-dessus<br/>du plancher < 300 ?"}
    CHECK -->|Oui| SHIELD{"Boucliers > 0 ?"}
    SHIELD -->|Oui| CONSUME["Bouclier consommé ✨<br/>Points = plancher du subrank<br/>Perte effective limitée"]
    SHIELD -->|Non| DEMOTE["Rétrogradation ⬇️<br/>Perte complète de -300"]
    CHECK -->|Non| NORMAL["Perte normale<br/>-300 points"]
```

#### Plancher de subrank

```typescript
const subrankFloor = Math.floor(initialProgress / 1000) * 1000;
```

#### Attribution des boucliers

| Événement | Boucliers attribués |
|:---|:---:|
| **Promotion** vers subrank 1 d'un nouveau tier | **5** boucliers |
| **Promotion** vers tout autre subrank | **2** boucliers |
| **Rétrogradation** vers subrank 1 | **5** boucliers |
| **Rétrogradation** vers autre subrank | **2** boucliers |

### Calcul de la win streak avant un match

```typescript
export function calculateWinStreakBefore(matchDate: string, allMatches: Match[]): number {
  const sorted = allMatches
    .filter((m) => m.date < matchDate && m.result !== 'cancel')
    .sort((a, b) => b.date.localeCompare(a.date));

  let streak = 0;
  for (const m of sorted) {
    if (m.result === 'win') streak++;
    else break;
  }
  return streak;
}
```

---
