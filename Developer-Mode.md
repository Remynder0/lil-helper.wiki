*Language: [🇫🇷 Français](Mode-Developpeur-FR)*

# 18. Developer Mode & Security

> **Key Files**: [`devSecurity.ts`](file:///c:/dev/lil-helper/src/services/devSecurity.ts), [`commands.rs`](file:///c:/dev/lil-helper/src-tauri/src/commands.rs), [`vite.config.ts`](file:///c:/dev/lil-helper/vite.config.ts), [`useUIStore.ts`](file:///c:/dev/lil-helper/src/stores/useUIStore.ts)

### Dual-Layer Workstation Authorization

Developer-only tools are protected so that release builds or non-developer workstations never expose internal dashboards or direct cloud-sync triggers, **without storing any cleartext username or hostname in the repository**.

1. **Compile-time layer (`vite.config.ts`)**:
   - Computes `SHA-256("${username}:${computername}:lil-helper-dev-workstation-salt-v1")` in lowercase at build/dev time and injects boolean `__DEV_MACHINE_AUTHORIZED__`.
   - Checked synchronously via `isDeveloperAuthorizedSync()`.
2. **Native Rust layer (`src-tauri/src/commands.rs`)**:
   - Command `is_developer_authorized()` requires **both** `cfg!(debug_assertions)` (debug build only) **and** a matching salted SHA-256 digest (`sha2` crate) against `AUTHORIZED_MACHINE_FINGERPRINT`.
   - Called asynchronously on mount by `isDeveloperAuthorized()` / React hook `useDevAuthorization()`.

```mermaid
flowchart TD
    START["useDevAuthorization()"] --> SYNC{"__DEV_MACHINE_AUTHORIZED__<br/>(compile-time SHA-256)"}
    SYNC -->|false| OFF["Standard user mode"]
    SYNC -->|true| ENV{"Tauri native shell?"}
    ENV -->|No / Web dev| ON["Developer mode active"]
    ENV -->|Yes| RUST["invoke('is_developer_authorized')"]
    RUST -->|"debug_assertions && SHA-256 match"| ON
    RUST -->|false| OFF
```

### Gated Features

| Surface | Standard User | Developer Mode |
|:---|:---|:---|
| **`logs` tab** (`Diagnostic & Logs` dashboard) | Hidden from header; [`useUIStore.ts`](file:///c:/dev/lil-helper/src/stores/useUIStore.ts) redirects `#logs` → `history` | Visible & accessible |
| **`log_match` tab** (manual match entry form) | Hidden; redirects `#log_match` → `history` | Visible & accessible |
| **`syncMatchesWithCloud`** ([`storage.ts`](file:///c:/dev/lil-helper/src/services/storage/storage.ts)) | Returns early without remote sync | Bidirectional cloud merge & push |
| **Supabase Cloud status cards** (`ProfileConnectModal`, `ProfileDropdownMenu`) | Hidden | Visible (`isDev &&`) |

> [!TIP]
> Automated tests override authorization cleanly with `_setDevAuthorizedForTesting(boolean | null)` (see [`devSecurity.test.tsx`](file:///c:/dev/lil-helper/src/test/devSecurity.test.tsx)).

---
