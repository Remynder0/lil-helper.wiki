*Langue : [🇬🇧 English](Draft-Advisor)*

# 8. Draft Advisor — Optimiseur combinatoire

> **Fichiers clés** : [`draftAdvisor.ts`](file:///c:/dev/lil-helper/src/services/analytics/draftAdvisor.ts), [`config.ts`](file:///c:/dev/lil-helper/src/config.ts) (`DRAFT_ADVISOR_CONFIG`), [`DraftDecisionTree.tsx`](file:///c:/dev/lil-helper/src/components/draft/DraftDecisionTree.tsx)

### Vue d'ensemble

Le Draft Advisor évalue **toutes les combinaisons possibles** de :
- **Héros** : Héros actuel OU tout héros disponible avec assez de matchs
- **Lane** : Lane assignée OU swap avec un allié sur une autre lane

### Winrate projeté par seuils francs & poids fixes (zéro lissage)

Pour garantir une **parité de 100 % avec Analytics**, le Draft Advisor n'applique **aucun** lissage bayésien. Chaque statistique utilise le winrate exact visible dans Analytics (`wins / (wins + losses)`, hors `'cancel'`), activé avec un poids fixe dès que son seuil de représentativité est atteint (**0 % sous le seuil**). Le `laneOutcome` n'est **jamais** mélangé dans `projectedWinRate`.

$$\text{ProjectedWR}(H, \text{lane}) = \frac{\sum_{i \in \text{facteurs représentatifs}} w_i \cdot \text{WR}_i}{\sum_{i \in \text{facteurs représentatifs}} w_i}$$

| Facteur | Statistique utilisée (WR exact Analytics) | Seuil d'activation | Poids fixe (`DRAFT_ADVISOR_CONFIG`) |
| :--- | :--- | :--- | :---: |
| **1. Maîtrise du héros (`H`)** | WR global de match sur `H` | Toujours actif si `decided > 0` (héros filtré en `5/10`) | **`10.0`** |
| **2. Opposants directs en lane (`E1`, `E2`)** | WR de match en **ayant lané** contre `E` (`laneOpponents`) | `getLaneSampleThreshold` (`2/3/5`) ; repli matchup global (`5/10`) à `0.5×` | **`2.0`** *(ou `1.0` repli)* |
| **3. Partenaire direct de lane (`P`)** | WR de match en **ayant lané** avec `P` (`laneAllyId`) | `getLaneSampleThreshold` (`2/3/5`) ; repli synergie globale (`5/10`) à `0.5×` | **`1.5`** *(ou `0.75` repli)* |
| **4. Ennemis 6v6 hors lane (×4)** | WR de match face à chaque ennemi des 2 autres lanes | `getSampleThreshold` (`5/10`) | **`1.5`** chacun |
| **5. Alliés 6v6 hors lane (×4)** | WR de match avec chaque allié des 2 autres lanes | `getSampleThreshold` (`5/10`) | **`1.0`** chacun |
| **6. Affinité de couleur de lane (`L`)** | WR de `H` sur `yellow`/`blue`/`green` | `getLaneSampleThreshold` (`2/3/5`) ; sinon écart du compte (`5/10`) | **`2.0`** *(ou `1.5` repli compte)* |

### Indicateur séparé de difficulté de lane (`laneDifficulty`)

- Calculé séparément sur `DraftAction` (`'favorable' | 'neutral' | 'hard' | 'unknown'`) à partir de `laneOutcome` (`won` / `even` / `lost`) via `calculateLaneDominance`.
- Exige au moins `getLaneSampleThreshold` rencontres sur le duo/vis-à-vis ciblé (sinon `'unknown'`).
- Affiché sous forme de badge (*Favorable lane*, *Neutral lane*, *Hard lane*) dans [`DraftDecisionTree.tsx`](file:///c:/dev/lil-helper/src/components/draft/DraftDecisionTree.tsx) sans fausser `projectedWinRate`.

### Décision de swap de lane & deux options finales

Lors d'un échange avec un coéquipier `A`, **tout le contexte est recalculé** avec le nouveau duo, les nouveaux vis-à-vis, les 4 autres ennemis/alliés mis à jour et l'affinité de couleur de la lane cible.

| Option | Description | Contrôle |
| :--- | :--- | :--- |
| **Option 1** (`bestOverallAction`) | Propose un swap uniquement si le gain dépasse `bestSafeActionWithoutSwap` d'au moins **`MIN_SWAP_GAIN_POINTS` (`+3 pts`)** | Indique la raison (`swapReason` : meilleur matchup et/ou meilleures conditions) |
| **Option 2** (`bestSafeActionWithoutSwap`) | Meilleure action **sans swap** | 100 % sous ton contrôle |

### Tri des résultats

1. Priorité aux héros **représentatifs** (≥ `getSampleThreshold` matchs)
2. **Winrate projeté** décroissant
3. Meilleure **`laneDifficulty`** (`favorable` > `neutral` > `unknown` > `hard`)
4. En cas d'égalité : préférer les actions **sans swap**

---
