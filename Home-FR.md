*Langue : [🇬🇧 English](Home)*

# 1. Home — Vue d'ensemble

**Lil Helper — Deadlock Companion** est une application compagnon desktop et web ultra-légère (**< 35 MB RAM** sur desktop, zéro perte de FPS) conçue pour le hero shooter/MOBA **Deadlock** de Valve.

### Fonctionnalités principales

| Fonctionnalité | Description |
|:---|:---|
| 🎯 **Draft Assistant** | Recommandations de picks et swaps de lane en temps réel avec arbre de décision SVG |
| 👁️ **Screen OCR** | Scan automatique du menu Escape via capture Win32 et OCR Tesseract.js |
| 📊 **Analytics** | Vue d'ensemble avec séparation des petits échantillons, matchups ennemis & synergies alliées unifiés, performance de lane avec **score de dominance normalisé** et **fioles alchimiques** (ECharts liquidfill ou SVG classique) |
| 🏆 **Ranked Tracker** | Graphique SVG de progression, boucliers de rétrogradation (désactivés au-dessus d'Eternus I), détection des trous & percentiles mondiaux |
| 🗓️ **Saisons Ranked** | Détection de la frontière Saison 1 / Saison 2 — les matchs de Saison 2 ne sont **pas enregistrés** tant que les règles S2 ne sont pas implémentées |
| 🎮 **Live Monitor & Logs** | Détection automatique de l'état du jeu via `console.log` Source 2 et Diagnostic Dashboard (**mode développeur uniquement**) |
| 📼 **Replay Parser** | Récupération hors-ligne via les fichiers `.dem` avec la crate Rust `boon-deadlock` |
| 🔄 **Refresh unifié** | Un seul bouton refresh fusionne tous les stockages avec la priorité **Local > SupaCloud > API Deadlock** |
| 🔐 **Mode développeur** | Empreinte SHA-256 salée du poste qui protège le dashboard de logs, la saisie manuelle et la sync cloud |

### Pipeline d'ingestion & priorité des stockages

```mermaid
flowchart LR
    A["Manuel<br/>(MatchForm, dev uniquement)"] --> GATE{"Filtre Saison 2<br/>(isSeason2Match)"}
    B["API Deadlock<br/>(refresh manuel uniquement)"] --> GATE
    C["Détection live<br/>(Console Log)"] -->|Match ID| Q["File d'attente"]
    Q -->|API Web| GATE
    Q -->|Fallback : replay .dem| GATE
    GATE -->|Saison 1| DB["Stockage local<br/>(priorité haute)"]
    GATE -->|Saison 2| X["Bloqué / ignoré"]
    DB <-->|"combineMatchesWithPriority"| CLOUD["☁️ Supabase Cloud<br/>(priorité moyenne)"]
```

> [!NOTE]
> L'API Deadlock n'est **jamais interrogée automatiquement** à la connexion du profil : elle est réservée au bouton refresh du header (cooldown de 120 s).

### Plan du wiki

- [Architecture & Tech Stack](Architecture-et-Tech-Stack-FR) — runtime, dossiers par domaine, shell de l'app
- [Storage](Storage-FR) — fusion par priorité & persistance crash-resilient
- [Règles du Ranked](Regles-Ranked-FR) · [Saisons Ranked](Saisons-Ranked-FR)
- [Analytics Engine](Analytics-Engine-FR) · [Règle de représentativité](Regle-des-5-10-FR)
- [Mode développeur & Sécurité](Mode-Developpeur-FR)

---
