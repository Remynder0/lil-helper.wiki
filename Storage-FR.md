*Langue : [🇬🇧 English](Storage-Persistence)*

# 13. Storage — Persistance crash-resilient

> **Fichier clé** : [`storage.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/storage.rs)

1. **Thread Safety** : `static STORAGE_MUTEX: Mutex<()>`
2. **Écriture Atomique** : Écrit dans `.tmp.{timestamp}` puis renome.
3. **Backup Auto** : Copie dans `.bak` avant écrasement.

---
