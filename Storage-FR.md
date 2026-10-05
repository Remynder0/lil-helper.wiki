*Langue : [???? English](Storage-Persistence)*

# 13. Storage — Persistance crash-resilient

> **Fichier clé** : [`storage.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/storage.rs)

### Garanties

1. **Thread Safety** : `static STORAGE_MUTEX: Mutex<()>` synchronise tous les accès
2. **Écriture atomique** : Jamais d'écriture directe dans le fichier principal
3. **Backup automatique** : `.bak` créé à chaque écriture
4. **Récupération crash** : Restauration automatique depuis `.bak` si le fichier principal est corrompu
5. **Quarantaine** : Les fichiers irrécupérables sont renommés `.corrupt.<timestamp>`

### Algorithme d'écriture atomique

```mermaid
flowchart TD
    A["Données à sauvegarder"] --> B["1. Écrire dans .tmp.{timestamp}"]
    B --> C["2. flush() + sync_all()"]
    C --> D["3. Copier fichier actuel → .bak"]
    D --> E["4. rename(.tmp → fichier principal)"]
    E --> F["✅ Sauvegarde terminée"]
    E -->|"Échec rename (Windows)"| G["5. remove fichier principal"]
    G --> H["6. retry rename(.tmp → fichier principal)"]
```

### Récupération automatique

```mermaid
flowchart TD
    LOAD["Charger deadlock_matches.json"] --> PARSE{"Parse JSON ?"}
    PARSE -->|OK| SUCCESS["✅ Données chargées"]
    PARSE -->|Erreur| BAK{"Backup .bak existe ?"}
    BAK -->|Oui| PARSE_BAK{"Parse .bak ?"}
    PARSE_BAK -->|OK| RESTORE["✅ Restauré depuis backup"]
    PARSE_BAK -->|Erreur| QUARANTINE["⚠️ Quarantaine .corrupt.{ts}"]
    BAK -->|Non| EMPTY["Retourne liste vide"]
```

---
