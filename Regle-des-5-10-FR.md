*Langue : [🇬🇧 English](Representativeness-Rule)*

# 7. Règle de Representativité — La règle des 5/10

> **Fichiers clés** : [`global.ts`](file:///c:/dev/lil-helper/src/services/analytics/global.ts), [`config.ts`](file:///c:/dev/lil-helper/src/config.ts) (`ANALYTICS_SAMPLE_CONFIG`)

### Seuils de représentativité (matchups/synergies)

| Total de matchs joués | Seuil minimum | Signification |
|:---:|:---:|:---|
| < 100 matchs | **5 matchs** | Stats considérées fiables à partir de 5 confrontations |
| ≥ 100 matchs | **10 matchs** | Seuil relevé pour éviter les anomalies statistiques |

```typescript
export function getSampleThreshold(totalMatches: number): number {
  return totalMatches < 100 ? 5 : 10;
}
```

### Seuils de représentativité (lanes spécifiques)

Les lanes ont des seuils **plus bas** car les rencontres de lane sont plus rares :

| Total de matchs | Seuil lane |
|:---:|:---:|
| < 50 matchs | **2 matchs** |
| < 100 matchs | **3 matchs** |
| ≥ 100 matchs | **5 matchs** |

```typescript
export function getLaneSampleThreshold(totalMatches: number): number {
  if (totalMatches < 50) return 2;
  if (totalMatches < 100) return 3;
  return 5;
}
```

### Impact sur le système

- Les héros **non représentatifs** sont **exclus** des recommandations de draft
- Les matchups non représentatifs sont **affichés en grisé** dans l'UI
- Le Draft Advisor **priorise** les actions basées sur des données représentatives
- Les héros candidats au switch doivent avoir `≥ threshold` matchs joués

---
