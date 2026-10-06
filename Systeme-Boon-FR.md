*Langue : [🇬🇧 English](Boon-System)*

# 4. Système Boon — Parsing des replays .dem

> **Fichiers clés** : [`dem_parser.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/dem_parser.rs), [`demTypes.ts`](file:///c:/dev/deadlock-analyse/src/types/demTypes.ts), [`useDemParser.ts`](file:///c:/dev/deadlock-analyse/src/hooks/useDemParser.ts)

### Quand est-il utilisé ?

Le parser `.dem` s'active quand :
- L'API Deadlock renvoie **HTTP 429** (Quota épuisé)
- L'API renvoie **HTTP 503** (Steam coordinator down)
- Le match n'est pas trouvé dans l'historique (**404**)
- Le match est **bloqué depuis > 5h** dans la file

### Pipeline de parsing

```mermaid
flowchart TD
    A[".dem File<br/>citadel/replays/{matchId}.dem"] --> B["boon::Parser::from_file"]
    B --> C["parser.verify()"]
    C --> D["Tick ~1000: Entities CCitadelPlayerController"]
    D --> E["Extract:<br/>m_iTeamNum, m_steamID,<br/>m_nHeroID, m_nAssignedLane"]
    E --> F["Tick T=720s: Net Worth<br/>m_iGoldNetWorth"]
    F --> G["Events:<br/>k_EUserMsg_GameOver<br/>k_EUserMsg_BossKilled"]
    G --> H["DemParseResult -> Match"]
```

### Données extraites

| Donnée | Source dans le replay | Description |
|:---|:---|:---|
| **Joueurs** | `CCitadelPlayerController` @ tick 1000 | 12 joueurs avec héros, équipes, lanes |
| **Équipes** | `m_iTeamNum` | 2 = The Hidden King, 3 = The Archmother |
| **Steam ID** | `m_steamID` | Converti en Account ID: `steamId - 76561197960265728` |
| **Lane** | `m_nAssignedLane` | 1 = Yellow, 4 = Blue, 6 = Green |
| **Souls @ 12min** | `m_iGoldNetWorth` @ tick 720s | Cumul des souls du duo de la lane |
| **Guardians** | `k_EUserMsg_BossKilled` | `entity_killed_class == 5` = Tier 1 Guardian |
| **Gagnant** | `k_EUserMsg_GameOver` | `winning_team: 2` ou `3` |

---
