*Language: [🇫🇷 Français](Systeme-Boon-FR)*

# 4. Boon System — .dem Replay Parsing

> **Key Files**: [`dem_parser.rs`](file:///c:/dev/lil-helper/src-tauri/src/dem_parser.rs), [`demTypes.ts`](file:///c:/dev/lil-helper/src/types/demTypes.ts), [`useDemParser.ts`](file:///c:/dev/lil-helper/src/hooks/useDemParser.ts)

### When is it used?

The `.dem` parser activates when:
- The Deadlock API returns **HTTP 429** (Quota exhausted)
- The API returns **HTTP 503** (Steam coordinator down)
- The match is not found in history (**404**)
- The match has been **blocked for > 5h** in the queue

### Parsing Pipeline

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

### Extracted Data

### Extraction Improvements (`boon-deadlock` 0.15)

- **Player Slot (`player_slot`)**: Extracted from `m_nPlayerSlot` (or `m_iPlayerID` fallback) and persisted onto `MatchRecord` / `Match`.
- **Deterministic Ordering**: Both `allies` and `enemies` arrays are sorted by `start_lane` so roster positions remain stable across imports.

| Data | Source in replay | Description |
|:---|:---|:---|
| **Players** | `CCitadelPlayerController` @ tick 1000 | 12 players with heroes, teams, lanes, `player_slot` |
| **Teams** | `m_iTeamNum` | 2 = The Hidden King, 3 = The Archmother |
| **Steam ID** | `m_steamID` | Converted to Account ID: `steamId - 76561197960265728` |
| **Lane** | `m_nAssignedLane` | 1 = Yellow, 4 = Blue, 6 = Green |
| **Souls @ 12min** | `m_iGoldNetWorth` @ tick 720s | Cumulative net worth of the lane duo |
| **Guardians** | `k_EUserMsg_BossKilled` | `entity_killed_class == 5` = Tier 1 Guardian |
| **Winner** | `k_EUserMsg_GameOver` | `winning_team: 2` or `3` |

### Lane Mapping (objective_mask)

| `objective_mask_change` | Lane |
|:---|:---|
| 1 | Yellow |
| 4 | Blue |
| 3 | Green |

---
