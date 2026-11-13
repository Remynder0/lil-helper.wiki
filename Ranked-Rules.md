*Language: [🇫🇷 Français](Regles-Ranked-FR)*

# 5. Ranked Rules — Progression, Shields & Chart

> **Key Files**: [`rankedCalculator.ts`](file:///c:/dev/lil-helper/src/services/ranked/rankedCalculator.ts), [`rankedChart.ts`](file:///c:/dev/lil-helper/src/services/ranked/rankedChart.ts), [`RankedProgressionChart.tsx`](file:///c:/dev/lil-helper/src/components/ranked/RankedProgressionChart.tsx)

### Rank Structure & Flat Progress Ladder

- **11 Tiers**: Initiate (`1`), Seeker (`2`), Alchemist (`3`), Arcanist (`4`), Ritualist (`5`), Emissary (`6`), Archon (`7`), Oracle (`8`), Phantom (`9`), Ascendant (`10`), Eternus (`11`).
- Each **tier** contains **6 subranks** (`I` to `VI`).
- Each **subrank** = **1,000 points** (`6,000` points per full tier).
- Badge = `tier * 10 + subrank` (e.g. badge `85` = Oracle V, starting at `46,000` points; Eternus I starts at `60,000` points).

### Win Streak Points System

| Consecutive Win # | Points Earned |
|:---:|:---:|
| 1st | +300 |
| 2nd | +300 |
| 3rd | +370 |
| 4th | +390 |
| 5th | +410 |
| 6th+ | +430 |

```typescript
export const WINSTREAK_POINTS: readonly number[] = [300, 300, 370, 390, 410, 430];
```

### Defeats & Demotion Shield Mechanism

- **Standard loss**: −300 points (total points cannot drop below 0).
- When a loss would drop the player below their current **subrank floor** (`Math.floor(initialProgress / 1000) * 1000`):
  - If **shields > 0**: 1 shield is consumed, and progress is clamped at `subrankFloor` (effective loss is reduced to `subrankFloor - initialProgress`).
  - If **shields === 0**: no shield can be consumed; the player takes the full **−300** demotion into the lower subrank and their shields reset to **2**.

```mermaid
flowchart TD
    LOSS["Defeat (-300 pts)"] --> CHECK{"Points above<br/>subrank floor < 300?"}
    CHECK -->|Yes| SHIELD{"Shields > 0?"}
    SHIELD -->|Yes| CONSUME["Shield consumed ✨<br/>Points clamped at subrank floor<br/>Shields = Shields - 1"]
    SHIELD -->|No| DEMOTE["Demotion ⬇️<br/>Full -300 loss<br/>Shields reset to 2"]
    CHECK -->|No| NORMAL["Normal loss<br/>-300 points"]
```

#### Subrank Floor

```typescript
const subrankFloor = Math.floor(initialProgress / 1000) * 1000;
```

#### Shield Allocation Rules

| Event | Shields Set To |
|:---|:---:|
| **Promotion** to **Subrank I or Subrank II** (`newSubrank === 1 \|\| newSubrank === 2`) | **5** shields |
| **Promotion** to **Subranks III–VI** (`newSubrank >= 3`) | **2** shields |
| **Demotion** to a lower subrank (when losing at floor with 0 shields) | **2** shields |
| Any rank **above Eternus I** (Eternus II–VI) | **0** shields (percentile ladder, no shield system) |

```typescript
// rankedChart.ts
export function getMaxShieldsForRank(rank: number, subrank: number): number;
// rank === 11 && subrank > 1 → 0 · subrank I/II (incl. Eternus I) → 5 · subrank III–VI → 2
```

> [!NOTE]
> A floor loss is only treated as consuming a shield when the API did not explicitly report `consumed_demotion_protection: false`, and either the delta was clamped to 0 at the floor or a partial loss (< 300 pts) was absorbed by it. Promotion / demotion detection uses the **pre-match** progress (`initial_display_rank` is the badge *before* the match) to avoid off-by-one shield offsets.

### Eternus Display

- From Eternus, progression is shown as **absolute ladder points** rather than points within the subrank.
- Within Eternus (e.g. Eternus II → Eternus I), no subrank shield-reset badge is drawn on the curve.

### Seasons

These rules describe **Season 1** (300-point base). Season 2 uses a 350-point base and new rules that are **not implemented yet** — Season 2 matches are not recorded. See [Ranked Seasons](Ranked-Seasons).

### Calculating Win Streak Before a Match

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

### Chart Reconstruction & Dynamic Gap Detection (`rankedChart.ts`)

1. **Backward Pass from Official API Anchor**: When official `rankedProgress` snapshots exist, `buildChartMatchPoints` reconstructs intermediate matches backward from the latest anchor so historical badges align with actual in-game standing.
2. **Missing Matches Gap Detection (`isGapBefore`)**: If two consecutive recorded matches have a progress discrepancy that does not match the expected win/loss delta (indicating unrecorded games occurred between them), the chart automatically connects them with a **dashed line** and expands their horizontal spacing (`TIMELINE_GAP_SPACING_EXPANSION_MULTIPLIER = 2.2`).

---
