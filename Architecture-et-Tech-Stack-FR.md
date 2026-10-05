*Langue : [???? English](Architecture-and-Tech-Stack)*

# 2. Architecture & Tech Stack

### Stack technologique

| Couche | Technologies | Responsabilités |
|:---|:---|:---|
| **Desktop Runtime** | Tauri v2 + WebView2 | Shell natif Windows, IPC sécurisé, < 35 MB RAM |
| **Backend** | Rust 2021 | I/O atomique, Win32, screenshots, parsing .dem |
| **Frontend** | React 19 + TypeScript ~6.0 | Composants modulaires, hooks, UI réactive |
| **Styling** | Tailwind CSS 4 | Esthétique Art Déco / Occultiste / Victorian Metal |
| **OCR** | Tesseract.js 7 | Reconnaissance optique de caractères côté client |
| **Replay** | boon-deadlock 0.8 (Rust) | Parsing natif des protobuf Source 2 |
| **Build** | Vite 8 | HMR, target `chrome105` pour Tauri |

### Architecture dual-environment

```mermaid
flowchart TD
    subgraph Desktop["🖥️ Desktop (Tauri)"]
        TS["TypeScript Frontend"] -->|"invoke()"| IPC["Tauri IPC Bridge"]
        IPC --> RUST["Rust Backend"]
        RUST --> FS["Fichier JSON atomique"]
    end
    subgraph Browser["🌐 Browser (Dev Preview)"]
        TS2["TypeScript Frontend"] --> LS["localStorage fallback"]
    end
```

L'application détecte automatiquement son environnement via `'__TAURI_INTERNALS__' in window` et bascule entre persistance Tauri IPC ou `localStorage`.

---
