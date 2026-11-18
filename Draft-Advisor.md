*Language: [🇫🇷 Français](Draft-Advisor-FR)*

# 8. Draft Advisor — Combinatorial Optimizer

> **Key Files**: [`draftAdvisor.ts`](file:///c:/dev/lil-helper/src/services/analytics/draftAdvisor.ts), [`config.ts`](file:///c:/dev/lil-helper/src/config.ts) (`DRAFT_ADVISOR_CONFIG`), [`DraftDecisionTree.tsx`](file:///c:/dev/lil-helper/src/components/draft/DraftDecisionTree.tsx)

### Overview

The Draft Advisor evaluates **all possible combinations** of:
- **Hero**: Current hero OR any available hero with enough matches
- **Lane**: Assigned lane OR swap with an ally on another lane

### Threshold-Gated Projected Win Rate (`%`, Zero Smoothing)

To guarantee **100% parity with Analytics**, the Draft Advisor **never** applies Bayesian smoothing or synthetic adjustments to match win rates. Every metric uses exact Analytics win rates (`wins / (wins + losses)`, excluding `'cancel'`), weighted by fixed constants once its representativeness threshold is met (**0% weight when below threshold**). Early-game `laneOutcome` is **never** mixed into `projectedWinRate`.

$$\text{ProjectedWR}(H, \text{lane}) = \frac{\sum_{i \in \text{representative factors}} w_i \cdot \text{WR}_i}{\sum_{i \in \text{representative factors}} w_i}$$

| Factor | Metric Used (Exact Analytics WR) | Threshold Rule | Fixed Weight (`DRAFT_ADVISOR_CONFIG`) |
| :--- | :--- | :--- | :---: |
| **1. Hero Mastery (`H`)** | Overall match WR on `H` | Always active once `decided > 0` (hero filtered by `5/10`) | **`10.0`** |
| **2. Direct Lane Opponents (`E1`, `E2`)** | Match WR when **laning** vs `E` (`laneOpponents`) | `getLaneSampleThreshold` (`2/3/5`); fallback global enemy (`5/10`) at `0.5×` | **`2.0`** *(or `1.0` fallback)* |
| **3. Direct Lane Partner (`P`)** | Match WR when **laning** with `P` (`laneAllyId`) | `getLaneSampleThreshold` (`2/3/5`); fallback global ally (`5/10`) at `0.5×` | **`1.5`** *(or `0.75` fallback)* |
| **4. Out-of-Lane 6v6 Enemies (×4)** | Match WR vs each enemy on the other 2 lanes | `getSampleThreshold` (`5/10`) | **`1.5`** each |
| **5. Out-of-Lane 6v6 Allies (×4)** | Match WR with each ally on the other 2 lanes | `getSampleThreshold` (`5/10`) | **`1.0`** each |
| **6. Lane Color Affinity (`L`)** | Match WR of `H` on `yellow`/`blue`/`green` | `getLaneSampleThreshold` (`2/3/5`); else account delta (`5/10`) | **`2.0`** *(or `1.5` account fallback)* |

### Separate Early-Game Lane Difficulty (`laneDifficulty`)

- Exposed separately on `DraftAction` (`'favorable' | 'neutral' | 'hard' | 'unknown'`) from historical `laneOutcome` (`won` / `even` / `lost`) via `calculateLaneDominance`.
- Requires at least `getLaneSampleThreshold` encounters against the target lane duo/opponents (otherwise `'unknown'`).
- Displayed as a badge (*Favorable lane*, *Neutral lane*, *Hard lane*) in [`DraftDecisionTree.tsx`](file:///c:/dev/lil-helper/src/components/draft/DraftDecisionTree.tsx) without distorting `projectedWinRate`.

### Lane Swap Decision & Two Final Options

When testing a lane swap with teammate `A`, **everything is recomputed** with the swapped duo, new direct lane opponents, updated 6v6 out-of-lane sets, and target lane color affinity.

| Option | Description | Control |
| :--- | :--- | :--- |
| **Option 1** (`bestOverallAction`) | Recommended only if best swap improves `bestSafeActionWithoutSwap` by **≥ `MIN_SWAP_GAIN_POINTS` (`+3 pts`)** | Explains gain (`swapReason`: matchup and/or lane conditions) |
| **Option 2** (`bestSafeActionWithoutSwap`) | Best action **without swap** | 100% under your control |

### Result Sorting

1. Priority to **representative** heroes (≥ `getSampleThreshold` matches)
2. Descending **projected win rate**
3. More favorable **`laneDifficulty`** (`favorable` > `neutral` > `unknown` > `hard`)
4. Tie-breaker: prefer actions **without lane swap**

---
