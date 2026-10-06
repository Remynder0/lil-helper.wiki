*Langue : [🇬🇧 English](Draft-Recommendations)*

# 9. Draft Recommendations — Scoring des picks

> **Fichier clé** : [`draftRecommendations.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/draftRecommendations.ts)

### Score composite

> [!NOTE]
> Dans le système actuel de Deadlock, tous les joueurs apparaissent simultanément avec un héros pré-sélectionné (fenêtre de 45s pour swap). Lors d'un scan OCR réussi, l'application connaît donc la draft 6v6 complète. Le calcul utilise alors toujours les 3 facteurs.
> Les situations partielles ci-dessous servent uniquement pour l'outil de simulation manuelle, ou en prévision d'un futur mode Ranked avec Draft séquentielle.

| Contexte (Manuel ou OCR) | Baseline WR | Enemy Matchup | Ally Synergy |
|:---|:---:|:---:|:---:|
| **Draft complète (Cas standard)** | **Poids: 35%** | **Poids: 40%** | **Poids: 25%** |
| Ennemis entrés manuellement | **Poids: 45%** | **Poids: 55%** | — |
| Alliés entrés manuellement | **Poids: 55%** | — | **Poids: 45%** |
| Aucun héros renseigné | **100%** | — | — |

---
