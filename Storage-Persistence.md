*Language: [🇫🇷 Français](Storage-FR)*

# 13. Storage — Crash-resilient Persistence

> **Key File**: [`storage.rs`](file:///c:/dev/deadlock-analyse/src-tauri/src/storage.rs)

1. **Thread Safety**: `static STORAGE_MUTEX: Mutex<()>`
2. **Atomic Writes**: Never writes directly to the main file, uses `.tmp.{timestamp}`.
3. **Automatic Backup**: Creates `.bak` before overwriting.

---
