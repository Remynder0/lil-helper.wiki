*Langue : [🇬🇧 English](Analytics-Engine)*

# 10. Analytics Engine — Matchups, Synergies & Lanes

> **Fichiers clés** : [`matchups.ts`](file:///c:/dev/lil-helper/src/services/analytics/matchups.ts), [`lanes.ts`](file:///c:/dev/lil-helper/src/services/analytics/lanes.ts), [`global.ts`](file:///c:/dev/lil-helper/src/services/analytics/global.ts), [`cache.ts`](file:///c:/dev/lil-helper/src/services/analytics/cache.ts), [`AnalyticsView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/AnalyticsView.tsx), [`HeroMatchupsAndSynergiesView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/HeroMatchupsAndSynergiesView.tsx), [`LanePerformanceView.tsx`](file:///c:/dev/lil-helper/src/components/analytics/LanePerformanceView.tsx)

### Composants & Templates unifiés

- **[`HeroFilter.tsx`](file:///c:/dev/lil-helper/src/components/HeroFilter.tsx)** : Barre partagée de filtre par héros et faction réutilisée dans Historique, Matchups/Synergies et Lanes.
- **[`HeroTable.tsx`](file:///c:/dev/lil-helper/src/components/template/HeroTable.tsx)** : Template générique de tableau triable gérant la séparation entre échantillons représentatifs et petits échantillons via une bannière de seuil.
- **Sélection cross-onglets** : `AnalyticsView` conserve `selectedPlayerHeroId`, si bien que sélectionner un héros dans **Overview** filtre directement **Matchups & Synergies** et **Lanes** ; cliquer sur les cartes Top Partner / Rival bascule directement sur l'onglet **Lanes**.

### Global Stats & Overview

- **Win Rate** : Calculé sur les matchs décidés uniquement (`wins + losses`), les **cancels sont exclus** du dénominateur.
- **Streaks** : Meilleure série de victoires et pire série de défaites, avec dates et navigation cliquable vers les matchs de la série.
- **Patron Stats** : Winrate comparé entre The Hidden King et The Archmother.
- **Hero Performance & petits échantillons** : Détail par héros joué, partitionné selon `OVERVIEW_LOW_SAMPLE_THRESHOLD = 5` (`< 5` matchs isolés sous la bannière de seuil).
- **Familiar Face** : Héros le plus fréquemment rencontré (allié + ennemi), avec taux de présence.

### Matchups (Nemesis / Favorable)

```typescript
// Partitionné par getSampleThreshold(totalMatches) (5 ou 10 — voir Règle de représentativité)
// Un "Nemesis" = adversaire avec winrate < 50% sur matchs représentatifs
// Un "Favorable" = adversaire avec winrate > 50% sur matchs représentatifs
```

### Architecture Lane Analytics (`analytics/lanes/` & `analytics/vials/`)

`LanePerformanceView` est découpé en sous-modules spécialisés :

| Module | Responsabilité |
|:---|:---|
| [`LaneVialsSection.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneVialsSection.tsx) / [`LaneVialCard.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneVialCard.tsx) | Distribution et résultats sur les 3 lanes |
| [`LaneConversionSection.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneConversionSection.tsx) | % de victoires globales quand la lane est Won / Lost / Even |
| [`LaneMatchupsTable.tsx`](file:///c:/dev/lil-helper/src/components/analytics/lanes/LaneMatchupsTable.tsx) | Tableaux triables adversaires directs & partenaires de lane via [`HeroTable.tsx`](file:///c:/dev/lil-helper/src/components/template/HeroTable.tsx) |
| [`laneTypes.ts`](file:///c:/dev/lil-helper/src/components/analytics/lanes/laneTypes.ts) | Score de dominance normalisé & classification chromatique en 5 paliers |

#### Score de dominance normalisé (`laneTypes.ts`)

Pour supprimer le biais du volume de matchs, le score cumulé (`Win: +2, Even: +1, Loss: -2`) est normalisé en un **taux de dominance sur 0–100 %** :

```typescript
avgScore  = (laneWins * 2 + laneEvens - laneLosses * 2) / total; // [-2, +2]
dominance = Math.round(((avgScore + 2) / 4) * 100);               // [0, 100]%
```

| Palier | Dominance | Signification |
|:---|:---:|:---|
| **Dominant** | $\ge 80\%$ | Avantage écrasant en lane |
| **Advantage** | $65\%\text{–}79\%$ | Pression positive régulière |
| **Balanced** | $50\%\text{–}64\%$ | Équilibre neutre |
| **Contested** | $35\%\text{–}49\%$ | Léger déficit |
| **Vulnerable** | $< 35\%$ | Désavantage fort en lane |

#### Fioles alchimiques de lane (`analytics/vials/`)

L'utilisateur peut choisir entre deux moteurs d'affichage via `vialDisplayMode` dans [`userSettings.ts`](file:///c:/dev/lil-helper/src/services/storage/userSettings.ts) :

| Mode | Composant | Rendu |
|:---|:---|:---|
| `'echarts'` *(défaut)* | [`EChartsVialGauge.tsx`](file:///c:/dev/lil-helper/src/components/analytics/vials/EChartsVialGauge.tsx) | Vagues liquides animées dans des récipients thématiques des districts de Deadlock ([`vialDistrictThemes.ts`](file:///c:/dev/lil-helper/src/components/analytics/vials/vialDistrictThemes.ts)) : **York** (*Bullion Vault* / Fairfax Foundry), **Broadway** (*Neon Tube* / Times Sq. Subway), **Greenwich** (*Elm Cauldron* / Umbria Academy) |
| `'classic'` | [`ClassicVialGauge.tsx`](file:///c:/dev/lil-helper/src/components/analytics/vials/ClassicVialGauge.tsx) | Fioles alchimiques SVG plates graduées |

---
