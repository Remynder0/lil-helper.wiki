*Langue : [🇬🇧 English](Data-Model)*

# 15. Modèle de données — Match & Types

> **Fichier clé** : [`match.ts`](file:///c:/dev/lil-helper/src/types/match.ts)

### Interface Match

| Champ | Type | Description |
|:---|:---|:---|
| `id` | `string` | ID unique (`api_123`, `dem_123`, ou UUID) |
| `matchId` | `number?` | ID externe Deadlock |
| `date` | `string` | Timestamp ISO 8601 |
| `side` | `'hidden_king' \| 'archmother'` | Faction du joueur |
| `myHeroId` | `number` | ID du héros joué (**44 héros** dans [`heroes.ts`](file:///c:/dev/lil-helper/src/data/heroes.ts), IDs `1–88`, incl. *City Never Sleep*) |
| `allies` | `number[]` | Exactement 5 IDs d'alliés |
| `enemies` | `number[]` | Exactement 6 IDs d'ennemis |
| `result` | `'win' \| 'loss' \| 'cancel'` | Résultat du match |
| `notes` | `string?` | Notes utilisateur (préservées lors des fusions) |
| `durationSeconds` | `number?` | Durée en secondes |
| `playerSlot` | `number?` | Slot de draft (`1–6`) dans l'équipe |
| `lane` | `'yellow' \| 'blue' \| 'green'` | Lane assignée |
| `laneAllyId` | `number?` | Partenaire de duo |
| `laneOpponents` | `number[]?` | 1–2 adversaires de lane |
| `laneOutcome` | `'won' \| 'lost' \| 'even'` | Résultat de la lane |
| `rankedBadge` | `number?` | Badge ranked (ex : `23` = tier 2 sub 3) |
| `rankedRank` | `number?` | Numéro de tier (`1–11`) |
| `rankedSubrank` | `number?` | Subrank (`1–6`) |
| `rankedDelta` | `number?` | Points gagnés/perdus (`±300` base en S1) |
| `rankedProgress` | `number?` | Progression flat finale |
| `rankedInitialProgress` | `number?` | Progression flat initiale avant le match |
| `rankedDemotionProtection` | `number?` | Boucliers restants |
| `rankedConsumedDemotionProtection` | `boolean?` | Bouclier consommé ce match |

### Métadonnées des héros (`heroes.ts`)

Chaque héros inclut aussi en option `backgroundUrl` (`/heroes/backgrounds/{key}_bg.webp`) et `hideoutRichPresence` (affichée par [`HideoutSplashQuote.tsx`](file:///c:/dev/lil-helper/src/components/HideoutSplashQuote.tsx)).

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
