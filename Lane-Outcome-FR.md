*Langue : [🇬🇧 English](Lane-Outcome-Rule)*

# 6. Règle de Lane Outcome — Heuristique de résultat de lane

> **Fichier clé** : [`laneOutcome.ts`](file:///c:/dev/lil-helper/src/services/api/laneOutcome.ts) — fonctions `computeLaneOutcome` & `calculateLaneOutcome`

### Algorithme de décision

L'heuristique est **source-agnostique** : elle fonctionne identiquement avec les données API et les données `.dem`.

```mermaid
flowchart TD
    START["Souls duo @ T=720s<br/>+ Timestamps Guardians"] --> R1{"Soul diff ≥ 5000 ?"}
    R1 -->|Oui| WON1["✅ Lane Won"]
    R1 -->|"Soul diff ≤ -5000"| LOST1["❌ Lane Lost"]
    R1 -->|Non| R2{"Guardian avantage<br/>≥ 240s (4 min) ?"}
    R2 -->|Oui| WON2["✅ Lane Won"]
    R2 -->|"≤ -240s"| LOST2["❌ Lane Lost"]
    R2 -->|Non| R3{"Soul diff ≥ 3000<br/>ET Guardian ≥ 120s ?"}
    R3 -->|Oui| WON3["✅ Lane Won"]
    R3 -->|"≤ -3000 ET ≤ -120s"| LOST3["❌ Lane Lost"]
    R3 -->|Non| EVEN["⚖️ Lane Even"]
```

### Règles en détail

| # | Condition | Résultat |
|:---:|:---|:---:|
| 1 | Soul difference ≥ **5 000** | **Won** |
| 1 | Soul difference ≤ **−5 000** | **Lost** |
| 2 | Guardian avantage ≥ **240s** (4 min) | **Won** |
| 2 | Guardian avantage ≤ **−240s** | **Lost** |
| 3 | Soul diff ≥ **3 000** ET Guardian avantage ≥ **120s** (2 min) | **Won** |
| 3 | Soul diff ≤ **−3 000** ET Guardian avantage ≤ **−120s** | **Lost** |
| 4 | Sinon | **Even** |

### Timestamp de référence

- **Préféré** : T = 720s (12 minutes)
- **Fallback** : T = 540s (9 minutes) si les données à 12 min ne sont pas disponibles

### Guardian avantage

```text
guardianTimeAdvantage = myGuardianDeathTime − enemyGuardianDeathTime
```

*(Il s'agit strictement des Gardiens de la lane assignée au joueur, pas de tous les Gardiens de la carte).*

- **Positif** = notre guardian a survécu plus longtemps (bon)
- **Négatif** = notre guardian est tombé en premier (mauvais)

---
