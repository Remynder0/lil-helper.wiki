*Language: [🇫🇷 Français](Systeme-OCR-FR)*

# 3. OCR System — Game Screen Scan

> **Key Files**: [`screen_ocr.rs`](file:///c:/dev/lil-helper/src-tauri/src/screen_ocr.rs), [`screenOcr.ts`](file:///c:/dev/lil-helper/src/services/ocr/screenOcr.ts), [`ocrDictionaries.ts`](file:///c:/dev/lil-helper/src/services/ocr/ocrDictionaries.ts), [`ocrHistory.ts`](file:///c:/dev/lil-helper/src/services/ocr/ocrHistory.ts)

### Full Pipeline

```mermaid
flowchart TD
    A["👁️ Click Occult Eye Button"] --> B["Rust: FindWindowW<br/>(SDL_app / Valve001)"]
    B --> C["Capture right 30%<br/>of Escape menu"]
    C --> D["Preprocessing:<br/>Grayscale -> Threshold -> 2x Upscale"]
    D --> E["Base64 PNG -> Frontend"]
    E --> F["Tesseract.js Worker<br/>(lang: eng)"]
    F --> G["Line-by-line Tokenization"]
    G --> H["findSectionBoundaries<br/>(Allies vs Enemies)"]
    H --> I["findBestHero<br/>(Exact + Levenshtein)"]
    I --> J["Patron Detection<br/>(Hidden King / Archmother)"]
    J --> K["Result: 6 Allies + 6 Enemies + Side"]
```

### Step 1 — Window Detection (Rust)

```rust
// Window title and class candidates
let title_candidates = ["Deadlock\0", "Project8\0", "Citadel\0"];
let class_candidates = ["SDL_app\0", "Valve001\0"];
```

The Win32 backend uses `FindWindowW` + `IsWindowVisible` to locate the Deadlock window, then `GetWindowRect` for coordinates.

### Step 2 — Image Preprocessing

| Operation | Parameter | Purpose |
|:---|:---|:---|
| Grayscale | `into_luma8()` | Convert RGBA to grayscale |
| Thresholding | `luma > 95 -> black (0)`, else `white (255)` | Deadlock text is light on a dark background |
| Upscale | `2x bilinear (Triangle)` | Sharpens letter contours for OCR |

### Step 3 — Levenshtein Hero Matching

#### Matching Rules

| Rule | Condition | Confidence |
|:---|:---|:---|
| **Full Exact match** | `cleanWord(token) === cleanWord(hero.name)` | 100% |
| **Partial Exact word** | Token matches a word in a multi-word name | 95% |
| **Partial Fuzzy** | Token >= 4 chars, hero word >= 5 chars, distance = 1 | 75% |
| **Short Names (<= 4 chars)** | **EXACT ONLY** — no fuzzy allowed | — |
| **Levenshtein distance 1** | Hero name 5-6 chars, `\|len diff\| <= 1` | 80% |
| **Levenshtein distance 2** | Hero name >= 7 chars, `\|len diff\| <= 1` | 60% |

> [!IMPORTANT]
> **Short Name Protection**: Heroes with names <= 4 characters (Ivy, Lash, Haze, Shiv, Rem) **must match exactly**. This prevents false positives with generic UI words (`last -> Lash`, `have -> Haze`, `ship -> Shiv`, `server -> Seven`).

#### Excluded UI Words (Stop Words)

The system automatically excludes common UI words:
```
niveau, contacts, occultistes, equipe, ennemie, enemy, team,
kills, death, assists, ping, fps, server, report, mute, chat,
patron, ombre, matriarche, archmother, hidden, king, menu,
echap, escape, joueur, player, profil, profile, steam...
```

#### Krill != Kill Special Protection

```typescript
if (hw === 'krill' && clean === 'kill') continue;
```

### Step 4 — Section Detection (Allies / Enemies)

```typescript
const ALLIES_HEADER_REGEX = /(?:mon\s*equipe|allied\s*team|allies|your\s*team)/i;
const ENEMIES_HEADER_REGEX = /(?:equipe\s*ennemie|enemy\s*team|enemies|enemy)/i;
```

**Bilingual** support (French + English). If no header is found, the text is split at the midpoint.

### Step 5 — Patron (Faction) Detection

| Text detected in Enemy zone | Player Side |
|:---|:---|
| `roi de l'ombre` | `archmother` |
| `matriarche` | `hidden_king` |

| Text detected in Ally zone | Player Side |
|:---|:---|
| `matriarche` | `archmother` |
| `roi de l'ombre` | `hidden_king` |

### Preserved Lane Order

Detected heroes are sorted by **vertical appearance order in the text**:
```
Yellow Slot 1 -> Yellow Slot 2 -> Blue Slot 1 -> Blue Slot 2 -> Green Slot 1 -> Green Slot 2
```

Strict maximum: **6 heroes per team**.

---
