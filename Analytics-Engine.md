*Language: [???? Fran�ais](Analytics-Engine-FR)*

# 10. Analytics Engine — Matchups, Synergies & Lanes

> **Key Files**: [`matchups.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/matchups.ts), [`lanes.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/lanes.ts), [`global.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/global.ts)

### Global Stats

- **Win Rate**: Calculated on decided matches only (**cancels are excluded** from the denominator).
- **Streaks**: Best win streak and worst loss streak, with dates and match IDs.
- **Patron Stats**: Winrate compared between The Hidden King and The Archmother.
- **Familiar Face**: Most frequently encountered hero (ally + enemy), with presence rate.

### Lane Analytics

| Metric | Description |
|:---|:---|
| **Distribution** | Number of matches played per lane (Yellow, Blue, Green) |
| **Lane Win Rate** | % of won lanes per color |
| **Conversion Rate** | Global win % when the lane is Won / Lost / Even |
| **Direct Opponents** | Specific lane stats per direct opponent |
| **Lane Partners** | Specific duo stats per lane partner |

---
