*Language: [???? Fran�ais](Architecture-et-Tech-Stack-FR)*

# 2. Architecture & Tech Stack

### Technology Stack

| Layer | Technologies | Responsibilities |
|:---|:---|:---|
| **Desktop Runtime** | Tauri v2 + WebView2 | Native Windows shell, secure IPC, < 35 MB RAM |
| **Backend** | Rust 2021 | Atomic I/O, Win32, screenshots, .dem parsing |
| **Frontend** | React 19 + TypeScript ~6.0 | Modular components, hooks, reactive UI |
| **Styling** | Tailwind CSS 4 | Art Deco / Occult / Victorian Metal aesthetics |
| **OCR** | Tesseract.js 7 | Client-side Optical Character Recognition |
| **Replay** | boon-deadlock 0.8 (Rust) | Native parsing of Source 2 protobufs |
| **Build** | Vite 8 | HMR, `chrome105` target for Tauri |

### Dual-Environment Architecture

```mermaid
flowchart TD
    subgraph Desktop["🖥️ Desktop (Tauri)"]
        TS["TypeScript Frontend"] -->|"invoke()"| IPC["Tauri IPC Bridge"]
        IPC --> RUST["Rust Backend"]
        RUST --> FS["Atomic JSON File"]
    end
    subgraph Browser["🌐 Browser (Dev Preview)"]
        TS2["TypeScript Frontend"] --> LS["localStorage fallback"]
    end
```

The application automatically detects its environment via `'__TAURI_INTERNALS__' in window` and seamlessly toggles between Tauri IPC persistence or `localStorage`.

---
