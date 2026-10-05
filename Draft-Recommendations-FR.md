*Langue : [???? English](Draft-Recommendations)*

# 9. Draft Recommendations — Scoring des picks

> **Fichier clé** : [`draftRecommendations.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/draftRecommendations.ts)

### Score composite

Le score de recommandation n'est pas un simple winrate, mais une moyenne pondérée (des poids appliqués aux winrates) selon le contexte :

> [!NOTE]
> Dans le système actuel de Deadlock, tous les joueurs apparaissent simultanément avec un héros pré-sélectionné (fenêtre de 45s pour swap). Lors d'un scan OCR réussi, l'application connaît donc la draft 6v6 complète. Le calcul utilise alors toujours les 3 facteurs.
> Les situations partielles ci-dessous servent uniquement pour l'outil de simulation manuelle, ou en prévision d'un futur mode Ranked avec Draft séquentielle.

| Contexte (Manuel ou OCR) | Baseline WR | Enemy Matchup | Ally Synergy |
|:---|:---:|:---:|:---:|
| **Draft complète (Cas standard)** | **Poids: 35%** | **Poids: 40%** | **Poids: 25%** |
| Ennemis entrés manuellement | **Poids: 45%** | **Poids: 55%** | — |
| Alliés entrés manuellement | **Poids: 55%** | — | **Poids: 45%** |
| Aucun héros renseigné | **100%** | — | — |

### Bonus d'expérience

```typescript
if (totalGamesPiloted >= 30) {
  overallScore = Math.min(100, overallScore + 2);
}
```

Bonus de **+2 points** pour les héros avec 30+ matchs joués (confiance élevée).

### Filtrage

- Seuls les héros **représentatifs** (≥ seuil 5/10) sont proposés
- Les héros déjà pickés ou bannis sont exclus
- Raison principale générée en langage naturel (ex: "Counters Bebop & Haze (+15% WR)")

### Catégories de recommandation

| Advantage | Signification |
|:---|:---|
| `advantage ≥ +15%` et représentatif | **Strong Counter** |
| `advantage ≤ -15%` et représentatif | **Hard Countered** (avertissement) |
| `synergy ≥ +15%` et représentatif | **High Synergy** |

---
