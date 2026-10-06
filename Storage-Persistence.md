*Language: [🇫🇷 Français](Storage-FR)*

# 13. Storage — Crash-resilient Persistence

> **Key File**: [`storage.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/storage.rs)

### Guarantees

1. **Thread Safety**: `static STORAGE_MUTEX: Mutex<()>` synchronizes all accesses.
2. **Atomic Writes**: Never writes directly to the main file.
3. **Automatic Backup**: Creates `.bak` before overwriting.
4. **Crash Recovery**: Auto-restores from `.bak` if the main file is corrupted.
5. **Quarantine**: Unrecoverable files are renamed to `.corrupt.<timestamp>`.

### Atomic Write Algorithm

```mermaid
flowchart TD
    A["Data to save"] --> B["1. Write to .tmp.{timestamp}"]
    B --> C["2. flush() + sync_all()"]
    C --> D["3. Copy current file -> .bak"]
    D --> E["4. rename(.tmp -> main file)"]
    E --> F["✅ Save complete"]
    E -->|"Failed rename (Windows)"| G["5. remove main file"]
    G --> H["6. retry rename(.tmp -> main file)"]
```

### Automatic Recovery

```mermaid
flowchart TD
    LOAD["Load deadlock_matches.json"] --> PARSE{"Parse JSON ?"}
    PARSE -->|OK| SUCCESS["✅ Data loaded"]
    PARSE -->|Error| BAK{"Backup .bak exists ?"}
    BAK -->|Yes| PARSE_BAK{"Parse .bak ?"}
    PARSE_BAK -->|OK| RESTORE["✅ Restored from backup"]
    PARSE_BAK -->|Error| QUARANTINE["🚨 Quarantine .corrupt.{ts}"]
    BAK -->|No| EMPTY["Return empty list"]
```


---
