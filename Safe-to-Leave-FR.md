*Langue : [🇬🇧 English](Safe-to-Leave-Rule)*

# 17. Règle Safe to Leave / Abandon

Quand un joueur a `player_match_outcome === 5` (Safe to Leave / Abandon détecté) :

| Scénario | Résultat de la stat |
|:---|:---|
| Safe to Leave + **victoire** | `win` |
| Safe to Leave + défaite + **allié a quitté** | `cancel` (immunisé) |
| Safe to Leave + défaite + **ennemi a quitté** | `loss` (compte normalement) |
