*Langue : [🇬🇧 English](Representativeness-Rule)*

# 7. Règle de Représentativité — La règle des 5/10

> **Fichier clé** : [`global.ts`](file:///c:/dev/deadlock-analyse/src/services/analytics/global.ts)

### Seuils globaux

| Total de matchs joués | Seuil minimum | Signification |
|:---:|:---:|:---|
| < 100 matchs | **5 matchs** | Stats fiables après 5 occurrences |
| >= 100 matchs | **10 matchs** | Seuil augmenté pour éviter les anomalies |

### Seuils de Lane

Les rencontres de lane directe sont plus rares, donc les seuils sont **abaissés** :

| Total de matchs | Seuil de Lane |
|:---:|:---:|
| < 50 matchs | **2 matchs** |
| < 100 matchs | **3 matchs** |
| >= 100 matchs | **5 matchs** |

---
