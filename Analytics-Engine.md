*Language: [🇫🇷 Français](Analytics-Engine-FR)*

# 10. Analytics Engine — Matchups, Synergies & Lanes

> **Key Files**: [`matchups.ts`](file:///c:/dev/lil-helper/src/services/analytics/matchups.ts), [`lanes.ts`](file:///c:/dev/lil-helper/src/services/analytics/lanes.ts), [`global.ts`](file:///c:/dev/lil-helper/src/services/analytics/global.ts), [`cache.ts`](file:///c:/dev/lil-helper/src/services/analytics/cache.ts), [`HeroMatchupsAndSynergiesView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/HeroMatchupsAndSynergiesView.tsx)

### Global Stats

- **Win Rate**: Calculated on decided matches only (`wins + losses`), **cancels are excluded** from the denominator.
- **Streaks**: Best win streak and worst loss streak, with start/end dates and match IDs.
- **Patron Stats**: Winrate compared between The Hidden King and The Archmother.
- **Hero Performance**: Breakdown per played hero (matches, wins, losses, winrate).
- **Familiar Face**: Most frequently encountered hero (ally + enemy), with presence rate.

### Lane Analytics

| Metric | Description |
|:---|:---|
| **Distribution** | Number of matches played per lane (Yellow, Blue, Green) |
| **Lane Win Rate** | % of won lanes per color |
| **Conversion Rate** | Global win % when the lane is Won / Lost / Even |
| **Direct Opponents** | Specific lane stats per direct opponent |
| **Lane Partners** | Specific duo stats per lane partner |

### Matchups (Nemesis / Favorable)

```typescript
// A "Nemesis" = opponent with winrate < 50% over representative matches
// A "Favorable" = opponent with winrate > 50% over representative matches
```

---
