*Langue : [🇬🇧 English](Draft-Advisor)*

# 8. Draft Advisor — Optimiseur combinatoire

> **Fichier clé** : [`draftAdvisor.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/draftAdvisor.ts)

L'Advisor teste toutes les permutations possibles de Picks + Swaps de lane.

### Score pondéré de Lane

$$\text{Score} = \frac{3.0 \times \text{Direct} + 2.0 \times \text{Duo} + 1.5 \times \text{GenEnemy} + 1.0 \times \text{GenAlly} + 1.0 \times \text{Base}}{\text{TotalWeight}}$$

### Deux options générées

| Option | Description | Contrôle |
|:---|:---|:---|
| **Option 1** | Meilleure action absolue (toutes permutations) | Peut nécessiter l'accord d'un allié (swap) |
| **Option 2** | Meilleure action **sans swap** | 100% sous votre contrôle |

---
