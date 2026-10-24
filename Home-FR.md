*Langue : [🇬🇧 English](Home)*

# 1. Home — Vue d'ensemble

**Lil Helper — Deadlock Companion** est une application compagnon desktop et web ultra-légère (**< 35 MB RAM** sur desktop, zéro perte de FPS) conçue pour le hero shooter/MOBA **Deadlock** de Valve.

### Fonctionnalités principales

| Fonctionnalité | Description |
|:---|:---|
| 🎯 **Draft Assistant** | Recommandations de picks et swaps de lane en temps réel avec arbre de décision SVG |
| 👁️ **Screen OCR** | Scan automatique du menu Escape via capture Win32 et OCR Tesseract.js |
| 📊 **Analytics** | Vue unifiée matchups ennemis & synergies alliées, performance par lane et séries |
| 🏆 **Ranked Tracker** | Graphique SVG interactif de progression MMR, boucliers, détection de trous et percentiles |
| 🎮 **Live Monitor & Logs** | Détection automatique du jeu via `console.log` Source 2 et Dashboard de Diagnostic |
| 📼 **Replay Parser** | Récupération offline de matchs via fichiers `.dem` avec le crate Rust `boon-deadlock` |
| 🔄 **API & Cloud Sync** | Synchronisation ranked via l'API Deadlock + synchronisation bidirectionnelle **Supabase Cloud** |

### Ingestion de matchs & Synchronisation Cloud

```mermaid
flowchart LR
    A["Manuel<br/>(MatchForm)"] --> DB["Stockage Local<br/>(deadlock_matches_{id}.json)"]
    B["API Deadlock<br/>(Profil)"] --> DB
    C["Détection Live<br/>(Console Log)"] -->|Récupère l'ID| D{"Synchronisation"}
    D -->|API Web| DB
    D -->|Fallback: Replay .dem| DB
    DB <-->|Upsert Bidirectionnel| CLOUD["☁️ Supabase Cloud<br/>(profiles & matches)"]
```

---
