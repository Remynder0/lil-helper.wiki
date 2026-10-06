*Langue : [🇬🇧 English](Lane-Outcome-Rule)*

# 6. Règle de Lane Outcome — Heuristique

> **Fichier clé** : [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts) — `computeLaneOutcome`

### Algorithme de décision

L'heuristique est **source-agnostic** : elle fonctionne de manière identique avec l'API ou le fichier `.dem`.

```mermaid
flowchart TD
    START["Duo souls @ T=720s<br/>+ Guardian Timestamps"] --> R1{"Différence souls >= 5000?"}
    R1 -->|Oui| WON1["✅ Lane Won"]
    R1 -->|"Différence <= -5000"| LOST1["❌ Lane Lost"]
    R1 -->|Non| R2{"Guardian avantage<br/>>= 240s (4 min)?"}
    R2 -->|Oui| WON2["✅ Lane Won"]
    R2 -->|"<= -240s"| LOST2["❌ Lane Lost"]
    R2 -->|Non| R3{"Diff souls >= 3000<br/>ET Guardian >= 120s?"}
    R3 -->|Oui| WON3["✅ Lane Won"]
    R3 -->|"<= -3000 ET <= -120s"| LOST3["❌ Lane Lost"]
    R3 -->|Non| EVEN["⚖️ Lane Even"]
```

### Guardian avantage

```
guardianTimeAdvantage = myGuardianDeathTime − enemyGuardianDeathTime
```
*(Il s'agit strictement des Gardiens de la lane assignée au joueur, pas de tous les Gardiens de la carte)*

- **Positif** = notre guardian a survécu plus longtemps (bon)
- **Négatif** = notre guardian est tombé en premier (mauvais)

---
