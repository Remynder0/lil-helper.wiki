*Langue : [???? English](Draft-Advisor)*

# 8. Draft Advisor — Optimiseur combinatoire

> **Fichier clé** : [`draftAdvisor.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/draftAdvisor.ts)

### Vue d'ensemble

Le Draft Advisor évalue **toutes les combinaisons possibles** de :
- **Héros** : Héro actuel OU tout héro disponible avec assez de matchs
- **Lane** : Lane assignée OU swap avec un allié sur une autre lane

### Score de lane pondéré

$$\text{Score} = \frac{3.0 \times \text{LaneVsDirect} + 2.0 \times \text{LanePartnerSyn} + 1.5 \times \text{GenVsEnemy} + 1.0 \times \text{GenAllySyn} + 1.0 \times \text{PersonalBaseline}}{\text{TotalWeight}}$$

| Facteur | Poids | Source |
|:---|:---:|:---|
| Historique de lane directe vs adversaire | **3.0** | Lane-specific matchup history |
| Synergie avec partenaire de duo | **2.0** | Lane-specific ally history |
| Winrate global vs cet ennemi (fallback) | **1.5** | General match history vs enemy |
| Synergie globale avec allié (fallback) | **1.0** | General ally synergy history |
| Winrate personnel de base | **1.0** | Overall hero win rate |

### 4 types d'actions possibles

| Type | Description |
|:---|:---|
| `stay_current` | Garder le héro et la lane actuels |
| `switch_hero_only` | Changer de héro, rester sur la même lane |
| `swap_lane_only` | Demander un swap de lane à un coéquipier |
| `swap_lane_and_switch_hero` | Changer de héro ET swap de lane |

### Deux options finales

| Option | Description | Contrôle |
|:---|:---|:---|
| **Option 1** | Meilleure action absolue (toutes permutations) | Peut nécessiter l'accord d'un coéquipier |
| **Option 2** | Meilleure action **sans swap** | 100% sous votre contrôle |

### Tri des résultats

1. Priorité aux actions **représentatives** (≥ threshold matchs)
2. Puis par **win rate projeté** décroissant
3. En cas d'égalité : préférer les actions **sans swap**

---
