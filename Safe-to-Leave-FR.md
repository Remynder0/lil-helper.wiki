*Langue : [🇬🇧 English](Safe-to-Leave-Rule)*

# 17. Règle Safe to Leave / Abandon

> **Fichier clé** : [`deadlockApi.ts`](file:///c:/dev/lil-helper/src/services/api/deadlockApi.ts) — `PLAYER_MATCH_OUTCOME` & `convertToAppMatch`

### Enum officielle `EPlayerMatchOutcome` (`0–5`)

Issue du schéma protobuf Source 2 de Deadlock (`boon-proto`) :

| Valeur | Constante officielle Valve | Signification | Résultat App |
| :---: | :--- | :--- | :---: |
| `0` | `k_EPlayerMatchOutcome_Invalid` | Indéfini / repli sur `winning_team` ou `match_result` | `win` / `loss` / `cancel` |
| `1` | `k_EPlayerMatchOutcome_Win` | Victoire standard *(sauf abandon du joueur)* | `win` |
| `2` | `k_EPlayerMatchOutcome_Loss` | Défaite standard | `loss` |
| `3` | `k_EPlayerMatchOutcome_Penalized` | Le joueur a abandonné / AFK / déconnecté trop longtemps | **`loss`** *(toujours)* |
| `4` | `k_EPlayerMatchOutcome_PenalizedParty` | Un membre de sa party a abandonné (pénalité anti-boosting) | **`loss`** *(toujours)* |
| `5` | `k_EPlayerMatchOutcome_NotScored` | Safe to Leave / Partie non comptée | Voir arbre ci-dessous |

### Arbre de décision dans `convertToAppMatch`

```mermaid
flowchart TD
    OUT["player_match_outcome / myPlayerMeta"] --> AB{"Abandon du joueur<br/>(abandon_match_time_s > 0)<br/>OU outcome ∈ {3, 4} ?"}
    AB -->|Oui| LOSS_AB["result = 'loss' ❌<br/>(toujours une défaite)"]
    AB -->|Non| CODE{"outcome ?"}
    CODE -->|"1 (Win)"| WIN1["result = 'win' ✅"]
    CODE -->|"2 (Loss)"| LOSS1["result = 'loss' ❌"]
    CODE -->|"5 (NotScored)"| WINNER{"L'équipe du joueur<br/>a gagné ?"}
    WINNER -->|Oui| WIN2["result = 'win' ✅"]
    WINNER -->|Non| LEAVER{"Un AUTRE allié a abandonné ?<br/>(p != moi, abandon_match_time_s > 0)"}
    LEAVER -->|Oui| CANCEL["result = 'cancel' ⚪<br/>(pas de pénalité ranked)"]
    LEAVER -->|Non| LOSS2["result = 'loss' ❌<br/>(ennemi a quitté, match compte)"]
```

| Scénario | Résultat |
| :--- | :--- |
| Joueur pénalisé (`3`, ou `abandon_match_time_s > 0` sur soi), même si son équipe gagne à 5v6 | `loss` |
| Membre de sa party pénalisé (`4`), même si l'équipe gagne à 5v6 | `loss` |
| Safe to Leave (`5`) + **victoire** | `win` |
| Safe to Leave (`5`) + défaite + **autre allié a quitté** | `cancel` (immunisé) |
| Safe to Leave (`5`) + défaite + **ennemi a quitté** | `loss` (compte normalement) |

---

> [!TIP]
> Côté serveur, Deadlock suit aussi le motif d'abandon (`EPenaltyReason` : `Abandon`, `DisconnectedTooLong`, `Afk`, `DisconnectedTooLongPregame`), un delta ranked dédié (`ranked_delta_abandon`), des bannissements temporaires (`k_eFeatureBanReason_MatchAbandons`) et la file Low Priority (`low_pri_pool`).
