*Language: [🇫🇷 Français](Modeles-de-donnees-FR)*

# 15. Data Model — Match & Types

> **Key File**: [`match.ts`](file:///c:/dev/lil-helper/src/types/match.ts)

### Match Interface

| Field | Type | Description |
|:---|:---|:---|
| `id` | `string` | Unique ID (`api_123`, `dem_123`, or UUID) |
| `matchId` | `number?` | External Deadlock match ID |
| `date` | `string` | ISO 8601 timestamp |
| `side` | `'hidden_king' \| 'archmother'` | Player's Patron faction |
| `myHeroId` | `number` | Played hero ID (`1–81`) |
| `allies` | `number[]` | Exactly 5 allied hero IDs |
| `enemies` | `number[]` | Exactly 6 enemy hero IDs |
| `result` | `'win' \| 'loss' \| 'cancel'` | Match outcome |
| `durationSeconds` | `number?` | Duration in seconds |
| `lane` | `'yellow' \| 'blue' \| 'green'` | Assigned lane |
| `laneAllyId` | `number?` | Duo lane partner hero ID |
| `laneOpponents` | `number[]?` | 1–2 direct lane opponent hero IDs |
| `laneOutcome` | `'won' \| 'lost' \| 'even'` | Lane phase outcome |
| `rankedBadge` | `number?` | Ranked badge (e.g. `23` = tier 2, subrank 3) |
| `rankedDelta` | `number?` | Points earned/lost |
| `rankedProgress` | `number?` | Final flat progression points |
| `rankedDemotionProtection` | `number?` | Remaining demotion shields |
| `rankedConsumedDemotionProtection` | `boolean?` | Whether a shield was consumed in this match |

### Source 2 Lane Mapping

| `assigned_lane` (API/DEM) | Lane Color |
|:---:|:---|
| 1 | Yellow 🟡 |
| 4 | Blue 🔵 |
| 6 | Green 🟢 |

### Team Mapping

| `team` (API) | `m_iTeamNum` (DEM) | Faction |
|:---:|:---:|:---|
| 0 | 2 | The Hidden King 👑 |
| 1 | 3 | The Archmother 🕷️ |

---
