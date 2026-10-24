*Langue : [🇬🇧 English](Analytics-Engine)*

# 10. Analytics Engine — Matchups, Synergies & Lanes

> **Fichiers clés** : [`matchups.ts`](file:///c:/dev/lil-helper/src/services/analytics/matchups.ts), [`lanes.ts`](file:///c:/dev/lil-helper/src/services/analytics/lanes.ts), [`global.ts`](file:///c:/dev/lil-helper/src/services/analytics/global.ts), [`cache.ts`](file:///c:/dev/lil-helper/src/services/analytics/cache.ts), [`HeroMatchupsAndSynergiesView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/HeroMatchupsAndSynergiesView.tsx)

### Global Stats

- **Win Rate** : Calculé sur les matchs décidés uniquement (wins + losses), les **cancels sont exclus** du dénominateur
- **Streaks** : Meilleure série de victoires et pire série de défaites, avec dates de début/fin et IDs des matchs
- **Patron Stats** : Winrate comparé entre The Hidden King et The Archmother
- **Hero Performance** : Breakdown par héro joué (matchs, wins, losses, winrate)
- **Familiar Face** : Héro le plus fréquemment rencontré (allié + ennemi), avec taux de présence

### Lane Analytics

| Métrique | Description |
|:---|:---|
| **Distribution** | Nombre de matchs joués par lane (Yellow, Blue, Green) |
| **Lane Win Rate** | % de lanes gagnées par couleur |
| **Conversion Rate** | % de victoires globales quand la lane est Won / Lost / Even |
| **Direct Opponents** | Stats de lane spécifiques par adversaire direct |
| **Lane Partners** | Stats de duo spécifiques par partenaire de lane |

### Matchups (Nemesis / Favorable)

```typescript
// Un "Nemesis" = adversaire avec winrate < 50% sur matchs représentatifs
// Un "Favorable" = adversaire avec winrate > 50% sur matchs représentatifs
```

---
