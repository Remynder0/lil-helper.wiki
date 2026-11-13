*Langue : [🇬🇧 English](Boon-System)*

# 4. Système Boon — Parsing des replays .dem

> **Fichiers clés** : [`dem_parser.rs`](file:///c:/dev/lil-helper/src-tauri/src/dem_parser.rs), [`demTypes.ts`](file:///c:/dev/lil-helper/src/types/demTypes.ts), [`useDemParser.ts`](file:///c:/dev/lil-helper/src/hooks/useDemParser.ts)

### Quand est-il utilisé ?

Le parser `.dem` est activé quand :
- L'API Deadlock retourne **HTTP 429** (quota épuisé : 3 requêtes/heure/IP)
- L'API retourne **HTTP 503** (Steam coordinator down)
- Le match n'est pas trouvé dans l'historique API (**404**)
- Le match est **bloqué depuis > 5h** dans la queue

### Pipeline de parsing

```mermaid
flowchart TD
    A["Fichier .dem<br/>citadel/replays/{matchId}.dem"] --> B["boon::Parser::from_file"]
    B --> C["parser.verify()"]
    C --> D["Tick ~1000 : Entities CCitadelPlayerController"]
    D --> E["Extraction :<br/>m_iTeamNum, m_steamID,<br/>m_nHeroID, m_nAssignedLane"]
    E --> F["Tick T=720s : Net Worth<br/>m_iGoldNetWorth"]
    F --> G["Events :<br/>k_EUserMsg_GameOver<br/>k_EUserMsg_BossKilled"]
    G --> H["DemParseResult → Match"]
```

### Données extraites

### Améliorations d'extraction (`boon-deadlock` 0.15)

- **Slot joueur (`player_slot`)** : Extrait depuis `m_nPlayerSlot` (avec fallback sur `m_iPlayerID`) et persisté dans `MatchRecord` / `Match`.
- **Tri déterministe** : Les listes `allies` et `enemies` sont triées par `start_lane` pour garantir un ordre reproductible.

| Donnée | Source dans le replay | Description |
|:---|:---|:---|
| **Joueurs** | `CCitadelPlayerController` @ tick 1000 | 12 joueurs avec heroes, équipes, lanes, `player_slot` |
| **Équipes** | `m_iTeamNum` | 2 = The Hidden King, 3 = The Archmother |
| **Steam ID** | `m_steamID` | Converti en Account ID : `steamId - 76561197960265728` |
| **Lane** | `m_nAssignedLane` | 1 = Yellow, 4 = Blue, 6 = Green |
| **Souls @ 12min** | `m_iGoldNetWorth` @ tick 720s | Net worth cumulée du duo de lane |
| **Guardians** | `k_EUserMsg_BossKilled` | `entity_killed_class == 5` = Tier 1 Guardian |
| **Vainqueur** | `k_EUserMsg_GameOver` | `winning_team: 2` ou `3` |

### Mapping des lanes (objective_mask)

| `objective_mask_change` | Lane |
|:---|:---|
| 1 | Yellow |
| 4 | Blue |
| 3 | Green |

---
