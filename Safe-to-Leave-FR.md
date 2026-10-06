*Langue : [🇬🇧 English](Safe-to-Leave-Rule)*

# 17. Règle Safe to Leave / Abandon

> **Fichier clé** : [`deadlockApi.ts`](file:///c:/dev/deadlock-analyse/src/services/deadlockApi.ts) — fonction `convertToAppMatch`

### Logique `player_match_outcome === 5`

Quand un joueur a `player_match_outcome === 5` (Safe to Leave / Abandon détecté) :

```mermaid
flowchart TD
    STL["player_match_outcome = 5<br/>(Safe to Leave)"] --> WINNER{"L'équipe du joueur<br/>a gagné ?"}
    WINNER -->|Oui| WIN["result = 'win' ✅"]
    WINNER -->|Non| LEAVER{"Un allié a abandonné ?<br/>(abandon_match_time_s > 0)"}
    LEAVER -->|Oui| CANCEL["result = 'cancel' ⚪<br/>(pas de pénalité ranked)"]
    LEAVER -->|Non| LOSS["result = 'loss' ❌<br/>(ennemi a quitté, match compte)"]
```

```mermaid
flowchart TD
    STL["player_match_outcome = 5<br/>(Safe to Leave)"] --> WINNER{"L'équipe du joueur<br/>a gagné ?"}
    WINNER -->|Oui| WIN["result = 'win' ✅"]
    WINNER -->|Non| LEAVER{"Un allié a abandonné ?<br/>(abandon_match_time_s > 0)"}
    LEAVER -->|Oui| CANCEL["result = 'cancel' ⚪<br/>(pas de pénalité ranked)"]
    LEAVER -->|Non| LOSS["result = 'loss' ❌<br/>(ennemi a quitté, match compte)"]
```

| Scénario | Résultat |
|:---|:---|
| Safe to Leave + **victoire** | `win` |
| Safe to Leave + défaite + **allié a quitté** | `cancel` (immunisé) |
| Safe to Leave + défaite + **ennemi a quitté** | `loss` (compte normalement) |

---

> [!TIP]
> Ce wiki est généré à partir de l'analyse exhaustive du code source. Pour toute modification des règles, les fichiers de référence sont indiqués en tête de chaque section.
