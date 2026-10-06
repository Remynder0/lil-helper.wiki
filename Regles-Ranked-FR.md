*Langue : [🇬🇧 English](Ranked-Rules)*

# 5. Règles du Ranked — Progression & Boucliers

> **Fichier clé** : [`rankedCalculator.ts`](file:///c:/dev/deadlock-analyse/src/services/rankedCalculator.ts)

### Structure des rangs

- Chaque **tier** comporte **6 sous-rangs** (I à VI)
- Chaque **sous-rang** = **1 000 points** (6 000 points pour un tier complet)
- Badge = `tier * 10 + subrank` (ex: badge `13` = tier 1, subrank 3)

### Système de points (Win Streak)

| Victoire consécutive | Points gagnés |
|:---:|:---:|
| 1ère | +300 |
| 2ème | +300 |
| 3ème | +370 |
| 4ème | +390 |
| 5ème | +410 |
| 6ème et + | +430 |

### Défaites

- **Défaite standard** : −300 points
- Le total des points **ne peut pas descendre sous 0**.

### Mécanisme des boucliers (Demotion Shield)

```mermaid
flowchart TD
    LOSS["Défaite (-300 pts)"] --> CHECK{"Points au-dessus<br/>du plancher < 300?"}
    CHECK -->|Oui| SHIELD{"Boucliers > 0?"}
    SHIELD -->|Oui| CONSUME["Bouclier consommé ✨<br/>Points = plancher exact<br/>Perte limitée"]
    SHIELD -->|Non| DEMOTE["Démotion ⬇️<br/>Perte totale de -300"]
    CHECK -->|Non| NORMAL["Perte normale<br/>-300 points"]
```

#### Plancher du sous-rang (Subrank Floor)

```typescript
const subrankFloor = Math.floor(initialProgress / 1000) * 1000;
```

#### Attribution des boucliers

| Événement | Boucliers attribués |
|:---|:---:|
| **Promotion** au sous-rang 1 d'un nouveau tier | **5** boucliers |
| **Promotion** à tout autre sous-rang | **2** boucliers |
| **Démotion** au sous-rang 1 | **5** boucliers |
| **Démotion** à tout autre sous-rang | **2** boucliers |

---
