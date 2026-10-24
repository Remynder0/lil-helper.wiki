*Langue : [🇬🇧 English](OCR-System)*

# 3. Système OCR — Scan de l'écran de jeu

> **Fichiers clés** : [`screen_ocr.rs`](file:///c:/dev/lil-helper/src-tauri/src/screen_ocr.rs), [`screenOcr.ts`](file:///c:/dev/lil-helper/src/services/ocr/screenOcr.ts), [`ocrDictionaries.ts`](file:///c:/dev/lil-helper/src/services/ocr/ocrDictionaries.ts), [`ocrHistory.ts`](file:///c:/dev/lil-helper/src/services/ocr/ocrHistory.ts)

### Pipeline complet

```mermaid
flowchart TD
    A["👁️ Clic Occult Eye Button"] --> B["Rust: FindWindowW<br/>(SDL_app / Valve001)"]
    B --> C["Capture droits 30%<br/>du menu Escape"]
    C --> D["Preprocessing :<br/>Grayscale → Threshold → 2x Upscale"]
    D --> E["Base64 PNG → Frontend"]
    E --> F["Tesseract.js Worker<br/>(lang: eng)"]
    F --> G["Tokenisation par lignes"]
    G --> H["findSectionBoundaries<br/>(Allies vs Enemies)"]
    H --> I["findBestHero<br/>(Exact + Levenshtein)"]
    I --> J["Détection Patron<br/>(Roi de l'Ombre / Matriarche)"]
    J --> K["Résultat: 6 Allies + 6 Enemies + Side"]
```

### Étape 1 — Détection de la fenêtre (Rust)

```rust
// Candidats de titres et classes de fenêtres
let title_candidates = ["Deadlock\0", "Project8\0", "Citadel\0"];
let class_candidates = ["SDL_app\0", "Valve001\0"];
```

Le backend Win32 utilise `FindWindowW` + `IsWindowVisible` pour localiser la fenêtre Deadlock, puis `GetWindowRect` pour ses coordonnées.

### Étape 2 — Preprocessing d'image

| Opération | Paramètre | But |
|:---|:---|:---|
| Grayscale | `into_luma8()` | Convertir RGBA → niveaux de gris |
| Seuillage | `luma > 95 → noir (0)`, sinon `blanc (255)` | Le texte Deadlock est clair sur fond sombre |
| Upscale | `2x bilinéaire (Triangle)` | Sharpening des contours de lettres |

### Étape 3 — Matching héros par Levenshtein

#### Règles de matching

| Règle | Condition | Confiance |
|:---|:---|:---|
| **Exact match** complet | `cleanWord(token) === cleanWord(hero.name)` | 100% |
| **Mot partiel** exact | Token correspond à un mot du nom multi-mots | 95% |
| **Fuzzy partiel** | Token ≥ 4 chars, mot héros ≥ 5 chars, distance = 1 | 75% |
| **Noms courts (≤ 4 chars)** | **EXACT UNIQUEMENT** — pas de fuzzy | — |
| **Levenshtein distance 1** | Nom héros 5-6 chars, `|len diff| ≤ 1` | 80% |
| **Levenshtein distance 2** | Nom héros ≥ 7 chars, `|len diff| ≤ 1` | 60% |

> [!IMPORTANT]
> **Protection des noms courts** : Les héros avec un nom ≤ 4 caractères (Ivy, Lash, Haze, Shiv, Rem) **doivent correspondre exactement**. Cela évite les faux positifs comme `last → Lash`, `have → Haze`, `ship → Shiv`, `server → Seven`.

#### Mots UI exclus (Stop Words)

Le système exclut automatiquement les mots courants de l'interface de jeu :

```
niveau, contacts, occultistes, equipe, ennemie, enemy, team,
kills, death, assists, ping, fps, server, report, mute, chat,
patron, ombre, matriarche, archmother, hidden, king, menu,
echap, escape, joueur, player, profil, profile, steam...
```

#### Protection spéciale Krill ≠ Kill

```typescript
if (hw === 'krill' && clean === 'kill') continue;
```

### Étape 4 — Détection des sections (Alliés / Ennemis)

```typescript
const ALLIES_HEADER_REGEX = /(?:mon\s*equipe|allied\s*team|allies|your\s*team)/i;
const ENEMIES_HEADER_REGEX = /(?:equipe\s*ennemie|enemy\s*team|enemies|enemy)/i;
```

Support **bilingue** (français + anglais). Si aucun header n'est trouvé, le texte est coupé au point milieu.

### Étape 5 — Détection du Patron (Faction)

| Texte détecté dans la zone ennemie | Side du joueur |
|:---|:---|
| `roi de l'ombre` | `archmother` |
| `matriarche` | `hidden_king` |

| Texte détecté dans la zone alliée | Side du joueur |
|:---|:---|
| `matriarche` | `archmother` |
| `roi de l'ombre` | `hidden_king` |

### Ordre des lanes préservé

Les héros détectés sont triés par **ordre d'apparition verticale dans le texte** :
```
Yellow Slot 1 → Yellow Slot 2 → Blue Slot 1 → Blue Slot 2 → Green Slot 1 → Green Slot 2
```

Maximum strict : **6 héros par équipe** (Deadlock est un 6v6).

---
