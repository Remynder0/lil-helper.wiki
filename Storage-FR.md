*Langue : [🇬🇧 English](Storage-Persistence)*

# 13. Storage — Persistance locale crash-resilient & Cloud Sync

> **Fichiers clés** : [`storage.rs`](file:///c:/dev/lil-helper/src-tauri/src/storage.rs), [`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts), [`cloudSync.ts`](file:///c:/dev/lil-helper/src/services/storage/cloudSync.ts)

### Garanties de persistance locale (`storage.rs`)

1. **Isolation multi-comptes** : Les matchs sont stockés par compte Steam dans `deadlock_matches_{accountId}.json` (avec migration automatique depuis l'ancien `deadlock_matches.json`).
2. **Thread Safety** : `static STORAGE_MUTEX: Mutex<()>` synchronise tous les accès disque.
3. **Écriture atomique** : Écriture préalable dans `.tmp.{timestamp}` avant renommage atomique.
4. **Backup & Récupération automatique** : `.bak` créé à chaque écriture et restauré automatiquement en cas de corruption.
5. **Quarantaine** : Les fichiers irrécupérables sont isolés sous `.corrupt.<timestamp>`.

### Algorithme d'écriture atomique

```mermaid
flowchart TD
    A["Données à sauvegarder (account_id)"] --> B["1. Écrire dans .tmp.{timestamp}"]
    B --> C["2. flush() + sync_all()"]
    C --> D["3. Copier fichier actuel → .bak"]
    D --> E["4. rename(.tmp → deadlock_matches_{id}.json)"]
    E --> F["✅ Sauvegarde terminée"]
    E -->|"Échec rename (Windows)"| G["5. remove fichier principal"]
    G --> H["6. retry rename(.tmp → fichier principal)"]
```

### Synchronisation bidirectionnelle Supabase Cloud (`cloudSync.ts`)

- **Upsert & Fusion** : Envoie les matchs locaux vers Supabase (table `matches`) et fusionne les matchs distants dans le stockage local (`syncMatchesWithCloud`).
- **File d'attente Offline** : Si une sauvegarde ou suppression échoue hors-ligne, l'opération est mise en attente dans `deadlock_cloud_pending_sync_v1` et rejouée automatiquement à la reconnexion.

---
