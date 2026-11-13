*Language: [🇫🇷 Français](Analytics-Engine-FR)*

# 10. Analytics Engine — Matchups, Synergies & Lanes

> **Key Files**: [`matchups.ts`](file:///c:/dev/lil-helper/src/services/analytics/matchups.ts), [`lanes.ts`](file:///c:/dev/lil-helper/src/services/analytics/lanes.ts), [`global.ts`](file:///c:/dev/lil-helper/src/services/analytics/global.ts), [`cache.ts`](file:///c:/dev/lil-helper/src/services/analytics/cache.ts), [`AnalyticsView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/AnalyticsView.tsx), [`HeroMatchupsAndSynergiesView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/HeroMatchupsAndSynergiesView.tsx), [`LanePerformanceView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/LanePerformanceView.tsx)

### Unified Components & Templates

- **[`HeroFilter.tsx`](file:///c:/dev/lil-helper/src/components/HeroFilter.tsx)**: Shared hero-selection & side filter bar used across History, Matchups/Synergies, and Lanes.
- **[`HeroTable.tsx`](file:///c:/dev/lil-helper/src/components/template/HeroTable.tsx)**: Generic sortable table template supporting representative vs low-sample row partitioning with a visual threshold delimiter banner.
- **Cross-Tab Hero Selection**: `AnalyticsView` lifts `selectedPlayerHeroId`, so selecting a hero in **Overview** carries directly into **Matchups & Synergies** and **Lanes**; clicking Top Partner / Rival cards jumps directly to the **Lanes** tab.

### Global Stats & Overview

- **Win Rate**: Calculated on decided matches only (`wins + losses`), **cancels are excluded** from the denominator.
- **Streaks**: Best win streak and worst loss streak, with start/end dates and clickable navigation to the streak's matches.
- **Patron Stats**: Winrate compared between The Hidden King and The Archmother.
- **Hero Performance & Low-Sample Logic**: Breakdown per played hero, partitioned by `OVERVIEW_LOW_SAMPLE_THRESHOLD = 5` (`< 5` games separated under a delimiter banner).
- **Familiar Face**: Most frequently encountered hero (ally + enemy), with presence rate.

### Matchups (Nemesis / Favorable)

```typescript
// Partitioned by getSampleThreshold(totalMatches) (5 or 10 — see Representativeness Rule)
// A "Nemesis" = opponent with winrate < 50% over representative matches
// A "Favorable" = opponent with winrate > 50% over representative matches
```

### Lane Analytics Architecture (`analytics/lanes/` & `analytics/vials/`)

`LanePerformanceView` is decomposed into focused sub-modules:

| Module | Responsibility |
|:---|:---|
| [`LaneVialsSection.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneVialsSection.tsx) / [`LaneVialCard.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneVialCard.tsx) | 3-lane distribution & outcome display |
| [`LaneConversionSection.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneConversionSection.tsx) | Global win % when lane is Won / Lost / Even |
| [`LaneMatchupsTable.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneMatchupsTable.tsx) | Sortable direct opponents & lane partners backed directly by [`HeroTable.tsx`](file:///c:/dev/lil-helper/src/components/template/HeroTable.tsx) |
| [`laneTypes.ts`](file:///c:/dev/lil-helper/src/components/analytics/lanes/laneTypes.ts) | Normalized dominance scoring & 5-tier chromatic classification |

#### Normalized Lane Dominance Scoring (`laneTypes.ts`)

To avoid match-volume bias, cumulative lane score (`Win: +2, Even: +1, Loss: -2`) is normalized into a **0–100% Dominance Rating**:

```typescript
avgScore  = (laneWins * 2 + laneEvens - laneLosses * 2) / total; // [-2, +2]
dominance = Math.round(((avgScore + 2) / 4) * 100);               // [0, 100]%
```

| Tier | Dominance Range | Meaning |
|:---|:---:|:---|
| **Dominant** | $\ge 80\%$ | Overwhelming lane advantage |
| **Advantage** | $65\%\text{–}79\%$ | Consistent positive pressure |
| **Balanced** | $50\%\text{–}64\%$ | Neutral / even lane trade |
| **Contested** | $35\%\text{–}49\%$ | Slight deficit |
| **Vulnerable** | $< 35\%$ | Heavy lane disadvantage |

#### Alchemical Lane Vials (`analytics/vials/`)

Users can switch between two visual renderers via `vialDisplayMode` in [`userSettings.ts`](file:///c:/dev/lil-helper/src/services/storage/userSettings.ts):

| Mode | Renderer | Visuals |
|:---|:---|:---|
| `'echarts'` *(default)* | [`EChartsVialGauge.tsx`](file:///c:/dev/lil-helper/src/components/analytics/vials/EChartsVialGauge.tsx) | Animated liquidfill waves inside Deadlock district vessels ([`vialDistrictThemes.ts`](file:///c:/dev/lil-helper/src/components/analytics/vials/vialDistrictThemes.ts)): **York** (*Bullion Vault* / Fairfax Foundry), **Broadway** (*Neon Tube* / Times Sq. Subway), **Greenwich** (*Elm Cauldron* / Umbria Academy) |
| `'classic'` | [`ClassicVialGauge.tsx`](file:///c:/dev/lil-helper/src/components/analytics/vials/ClassicVialGauge.tsx) | Graduated flat SVG alchemical vials |

---
