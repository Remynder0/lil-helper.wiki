*Langue : [???? English](Home)*

# 1. Home — Vue d'ensemble

**Deadlock Draft & Match Analyzer** est une application desktop ultra-légère (**< 35 MB RAM**, zéro perte de FPS) conçue comme compagnon pour le hero shooter/MOBA **Deadlock** de Valve.

### Fonctionnalités principales

| Fonctionnalité | Description |
|:---|:---|
| 🎯 **Draft Assistant** | Recommandations de picks et swaps de lane en temps réel |
| 👁️ **Screen OCR** | Scan automatique du menu Escape via OCR Tesseract |
| 📊 **Analytics** | Matchups ennemis, synergies alliées, performance par lane |
| 🏆 **Ranked Tracker** | Progression MMR, boucliers, percentiles globaux |
| 🎮 **Live Monitor** | Détection automatique du jeu via console.log Source 2 |
| 📼 **Replay Parser** | Import offline via fichiers `.dem` avec le crate `boon-deadlock` |
| 🔄 **API Sync** | Synchronisation automatique des matchs ranked via l'API Deadlock |

### Ingestion de matchs — 3 canaux

```mermaid
flowchart LR
    A["Manuel<br/>(MatchForm)"] --> DB["deadlock_matches.json"]
    B["API Deadlock<br/>(Profil)"] --> DB
    C["Détection Live<br/>(Console Log)"] -->|Récupère l'ID| D{"Synchronisation"}
    D -->|API Web| DB
    D -->|Fallback: Replay .dem| DB
```

---
