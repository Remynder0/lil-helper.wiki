*Langue : [🇬🇧 English](Ranked-Rules)*

# 5. Règles du Ranked — Progression, Boucliers & Graphique

> **Fichiers clés** : [`rankedCalculator.ts`](file:///c:/dev/lil-helper/src/services/ranked/rankedCalculator.ts), [`rankedChart.ts`](file:///c:/dev/lil-helper/src/services/ranked/rankedChart.ts), [`RankedProgressionChart.tsx`](file:///c:/dev/lil-helper/src/components/ranked/RankedProgressionChart.tsx)

### Structure des rangs & Échelle de points

- **11 Tiers** : Initiate (`1`), Seeker (`2`), Alchemist (`3`), Arcanist (`4`), Ritualist (`5`), Emissary (`6`), Archon (`7`), Oracle (`8`), Phantom (`9`), Ascendant (`10`), Eternus (`11`).
- Chaque **tier** contient **6 subranks** (`I` à `VI`).
- Chaque **subrank** = **1 000 points** (soit `6 000` points par tier complet).
- Badge = `tier * 10 + subrank` (ex : badge `85` = Oracle V à `46 000` pts ; Eternus I commence à `60 000` pts).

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

### Défaites & Mécanisme des boucliers de rétrogradation

- **Perte standard** : −300 points (sans jamais descendre sous 0 au total).
- Lorsqu'une défaite ferait passer le joueur sous le **plancher de son subrank** (`Math.floor(initialProgress / 1000) * 1000`) :
  - Si **boucliers > 0** : 1 bouclier est consommé et les points sont bloqués au plancher `subrankFloor`.
  - Si **boucliers === 0** : aucun bouclier ne peut être consommé ; le joueur subit la défaite complète de **−300 points** (rétrogradation au subrank inférieur) et ses boucliers sont réinitialisés à **2**.

```mermaid
flowchart TD
    LOSS["Défaite (-300 pts)"] --> CHECK{"Points au-dessus<br/>du plancher < 300 ?"}
    CHECK -->|Oui| SHIELD{"Boucliers > 0 ?"}
    SHIELD -->|Oui| CONSUME["Bouclier consommé ✨<br/>Points = plancher du subrank<br/>Boucliers = Boucliers - 1"]
    SHIELD -->|Non| DEMOTE["Rétrogradation ⬇️<br/>Perte complète de -300<br/>Reset à 2 boucliers"]
    CHECK -->|Non| NORMAL["Perte normale<br/>-300 points"]
```

#### Plancher de subrank

```typescript
const subrankFloor = Math.floor(initialProgress / 1000) * 1000;
```

#### Attribution des boucliers

| Événement | Boucliers attribués |
|:---|:---:|
| **Promotion** vers **Subrank I ou Subrank II** (`newSubrank === 1 \|\| newSubrank === 2`) | **5** boucliers |
| **Promotion** vers **Subrank III à VI** (`newSubrank >= 3`) | **2** boucliers |
| **Rétrogradation** vers un subrank inférieur (défaite au plancher avec 0 bouclier) | **2** boucliers |
| Tout rang **au-dessus d'Eternus I** (Eternus II à VI) | **0** bouclier (ladder au percentile, pas de système de boucliers) |

```typescript
// rankedChart.ts
export function getMaxShieldsForRank(rank: number, subrank: number): number;
// rank === 11 && subrank > 1 → 0 · subrank I/II (incl. Eternus I) → 5 · subrank III–VI → 2
```

> [!NOTE]
> Une défaite au plancher n'est considérée comme consommant un bouclier que si l'API n'a pas explicitement renvoyé `consumed_demotion_protection: false`, et que le delta a été ramené à 0 au plancher ou qu'une perte partielle (< 300 pts) a été absorbée. La détection promotion / rétrogradation se base sur la progression **avant le match** (`initial_display_rank` est le badge *avant* la partie) pour éviter les décalages de boucliers.

### Affichage Eternus

- À partir d'Eternus, la progression est affichée en **points absolus du ladder** et non en points dans le subrank.
- À l'intérieur d'Eternus (ex : Eternus II → Eternus I), aucun badge de reset de boucliers n'est dessiné sur la courbe.

### Saisons

Ces règles décrivent la **Saison 1** (base de 300 points). La Saison 2 utilise une base de 350 points et de nouvelles règles **pas encore implémentées** — les matchs de Saison 2 ne sont pas enregistrés. Voir [Saisons Ranked](Saisons-Ranked-FR).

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

### Reconstruction du graphique & Détection des trous (`rankedChart.ts`)

1. **Passe arrière depuis l'ancre API** : Lorsqu'un match possède un `rankedProgress` officiel, `buildChartMatchPoints` recalcule les matchs précédents à rebours afin que les paliers affichés correspondent exactement aux rangs réels des parties.
2. **Détection dynamique des matchs manquants (`isGapBefore`)** : Si deux matchs consécutifs présentent un écart de points incompatible avec le delta théorique gagné/perdu (indiquant des parties non enregistrées entre les deux), le graphique les relie automatiquement en **pointillés** et élargit leur espacement horizontal (`TIMELINE_GAP_SPACING_EXPANSION_MULTIPLIER = 2.2`).

---
