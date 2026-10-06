*Language: [🇫🇷 Français](Safe-to-Leave-FR)*

# 17. Safe to Leave / Abandon Rule

When a player has `player_match_outcome === 5` (Safe to Leave / Abandon detected):

| Scenario | Result |
|:---|:---|
| Safe to Leave + **victory** | `win` |
| Safe to Leave + defeat + **ally left** | `cancel` (immune) |
| Safe to Leave + defeat + **enemy left** | `loss` (counts normally) |
