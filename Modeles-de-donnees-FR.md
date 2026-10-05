*Langue : [???? English](Data-Model)*

# 15. Modèle de données — Match & Types

> **Fichier clé** : [`match.ts`](file:///c:/dev/deadlock-analyse/src/types/match.ts)

### Interface Match

| Champ | Type | Description |
|:---|:---|:---|
| `id` | `string` | ID unique (`api_123`, `dem_123`, ou UUID) |
| `matchId` | `number?` | ID externe Deadlock |
| `date` | `string` | Timestamp ISO 8601 |
| `side` | `'hidden_king' \| 'archmother'` | Faction du joueur |
| `myHeroId` | `number` | Héro joué (1–81) |
| `allies` | `number[]` | Exactement 5 IDs d'alliés |
| `enemies` | `number[]` | Exactement 6 IDs d'ennemis |
| `result` | `'win' \| 'loss' \| 'cancel'` | Résultat du match |
| `durationSeconds` | `number?` | Durée en secondes |
| `lane` | `'yellow' \| 'blue' \| 'green'` | Lane assignée |
| `laneAllyId` | `number?` | Partenaire de duo |
| `laneOpponents` | `number[]?` | 1–2 adversaires de lane |
| `laneOutcome` | `'won' \| 'lost' \| 'even'` | Résultat de la lane |
| `rankedBadge` | `number?` | Badge ranked (ex: 23 = tier 2 sub 3) |
| `rankedDelta` | `number?` | Points gagnés/perdus |
| `rankedProgress` | `number?` | Progression flat finale |
| `rankedDemotionProtection` | `number?` | Boucliers restants |
| `rankedConsumedDemotionProtection` | `boolean?` | Bouclier consommé ce match |

### Mapping des lanes Source 2

| `assigned_lane` (API/DEM) | Lane Color |
|:---:|:---|
| 1 | Yellow 🟡 |
| 4 | Blue 🔵 |
| 6 | Green 🟢 |

### Mapping des équipes

| `team` (API) | `m_iTeamNum` (DEM) | Faction |
|:---:|:---:|:---|
| 0 | 2 | The Hidden King 👑 |
| 1 | 3 | The Archmother 🕷️ |

---
