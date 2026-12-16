# Word Vector — Developer & Future Update Notes

> Standalone single-file web studio for converting local, Google, and Adobe Fonts into scalable vector SVGs (`<path>` or `<text>`) and high-resolution transparent PNGs.

## 1. Architecture & Constraints
- **Single self-contained HTML file**: Everything lives in `index.html` (~7,260 lines, ~288 KB) with **zero external local file dependencies** (the header logo SVG is embedded inline).
- **External CDN / Public APIs**:
  - `opentype.js@1.3.4` via `https://cdn.jsdelivr.net/npm/opentype.js@1.3.4/dist/opentype.min.js` (glyph-to-`<path>` conversion).
  - **Google Fonts**: Fontsource public API (`https://api.fontsource.org/v1/fonts`, `/v1/fonts/{id}`, and `cdn.jsdelivr.net/fontsource/...` `.ttf`/`.woff` binaries; CORS `*`, no API key required).
  - **Adobe Fonts**: Typekit public REST API v1 via JSONP (`https://typekit.com/api/v1/json/libraries/{full|trial|personal}`, `families/:id`, `kits/:id/published`, optional account token `kits?token=...`) + Web Project stylesheets (`https://use.typekit.net/{id}.css`).
- **Browser Local Font Access**: Uses `window.queryLocalFonts()` (Chromium/Edge) + direct `.ttf`/`.otf`/`.woff`/`.ttc` file upload via `#fontFileInput`.

---

## 2. Code Map (`index.html`)

| Section / Symbol | Approx. Line | Responsibility |
| --- | ---: | --- |
| `:root` & Theme CSS Variables | `10–35` | Dark palette + dynamic theme tokens (`--accent`, `--accent-hover`, `--accent-rgb`, `--accent-soft`, `--accent-lighter`, `--accent-lightest`, `--accent-contrast`) |
| Preview Stage CSS (`.canvas-stage`, `.svg-preview-container`) | `534–585` | Checkered dark/light preview grid, sharp `border-radius: 0` preview frame |
| Secret Settings Modal CSS & HTML | `1125–1295`, `1805–1880` | Centered `Esc`-toggled modal with greyed blurred backdrop, RGB Theme Color picker, red **Full Randomize**, and **Reset All** |
| `STORAGE_KEYS` | `1936` | `localStorage` keys (`adobeKits_v1`, `adobeCatalog_v1_`, `googleFonts_v1`, `googleCatalog_v2`, `themeColor_v1`) |
| `state` | `1946` | Single source of truth for fonts, typography, warp, colors, background shape, grid, theme, and modal state |
| `APP_TIPS` | `2467` | 104 interactive tips (clickable tip bar with bold random-font `Tip:` prefix) |
| `loadAdobeWebProject` / `loadAdobeCatalog` | `2852` / `3126` | Adobe Fonts Web Project loader & 24h-cached catalog search |
| `loadGoogleCatalog` / `grabGoogleFont` | `3612` / `3876` | Google Fonts catalog, URL/name grabber, multi-subset `unicodeRange` metadata, lazy subset `.ttf`/`.woff` loader |
| `parseFontBufferWithDiagnostics` | `4363` | OpenType parser with `.ttc` TrueType Collection unpacking (`extractSfntFromTtc`) and human-readable failure diagnostics (CFF2, bitmap/color emoji, etc.) |
| `composeSvgWithBackground` | `4693` | Unified SVG layer composer, viewBox calculation, Knockout `<mask>`, Shape Fill X/Y, Rounded Corners (polygon fillets + De Casteljau Bézier cusp rounding), and Z-order layering |
| `resolveLineGlyphs` / `buildVectorPathSvg` | `5170` / `5221` | Vector `<path>` generator with `safeStringToGlyphs`, case fallback, legacy Symbol `cmap` (`0xF000 + code`), Google multi-subset glyph lookup, and `.notdef` tracking |
| `buildEditableTextSvg` | `5332` | Editable `<text>` generator (straight & warped) using `actualBoundingBox*` metrics + Google/Adobe `@import` CSS embedding |
| `syncBackgroundUi` | `5575` | Syncs all background controls, badges, and locked `textStrokeBelowBtn` state |
| `updateSvg` / `fitSvgPreviewToStage` | `5688` / `5789` | Renders preview & code drawer, updates mode/missing-glyph notices, auto-fits preview SVG inside `.canvas-stage` via `ResizeObserver` |
| `renderResultToPngCanvas` | `~6350` | 2× transparent PNG exporter (SVG-to-Canvas for `<path>`/local fonts; direct Canvas 2D with offscreen `destination-out` knockout for web fonts) |
| `applyThemeColor` | `6771` | Updates CSS variables, header logo outline, RGB sliders, `localStorage`, and default-tracked `strokeColor`/`bgColor` |
| `fullRandomizeAllSettings` | `6906` | Randomizes all artwork/font/shape/warp/color settings while preserving `state.message`, `state.themeColor`, and `state.lightGrid` |
| `resetAllSettings` | `7068` | Resets all settings, theme, grid, and filters to factory defaults while preserving all loaded fonts and `state.message` |

---

## 3. Feature Inventory

### Fonts & Glyph Handling
- **3 Font Tabs**: `Local & Loaded` (includes `Load All Installed Computer Fonts` themed button + `Open Font File (.ttf/.otf/.woff/.ttc)`), `Google Fonts` (~1,995 families, category filter, URL/name grabber, deactivated Grab state when already grabbed), `Adobe Fonts` (Full/Trial/Personal libraries, Web Project ID/URL/token loader).
- **Keyboard Navigation**: Focus any font list box and press `ArrowLeft` / `ArrowRight` (step) or `R` (random font).
- **Missing-Glyph (`.notdef`) Defenses**:
  1. Case fallback (`toUpperCase()` / `toLowerCase()`) for single-case display fonts.
  2. Legacy Symbol `cmap` (`0xF000 + charCode`) for Wingdings, Webdings, Symbol, Marlett (and suppresses visible `.notdef` boxes for spaces).
  3. Lazy multi-subset loading for Google Fonts (`latin-ext`, `cyrillic`, `greek`, `vietnamese`, etc.) matched via `unicodeRange`.
  4. Amber warning banner (`#svgModeNotice.warn-amber`) + badge (`.badge.amber`) when glyphs are genuinely missing, plus **Latin Only** toggle filters in both Local (`#localLatinOnlyBtn`) and Google (`#googleLatinOnlyBtn`) panels.
- **Red `<path>` Fallback UI**: When a font cannot be converted to `<path>` (system font without binary access, Adobe Web CSS-only font, CFF2/bitmap font), the `Vector Paths (<path>)` button turns red (`.mode-error`) and `#svgModeNotice` explains why.

### Typography, Warp & Strokes
- Multi-line message input, Font Size (`12–300 px`), Letter Spacing (`-20..80 px`), Line Height (`0.7–2.5x`), Text Align (`Left/Center/Right`), Canvas Padding (`0–120 px`).
- **Text Warp**: `Straight`, `Arch Curve` (`-360°..360°`, rotate toggle), `Sine Wave` (Amplitude `0–200 px`, Cycles `0.25–4x`, Phase `0–360°`, tilt toggle).
- **Fill & Stroke**:
  - `Transparent fill (stroke only)` checkbox (auto-bumps stroke to `10 px` if currently `0`).
  - Text Stroke (`0–80 px`) with `Render Text Stroke Below Fill` toggle.
  - Background Stroke (`0–80 px`) with `Render BG Stroke Below Fill` toggle.
  - `Render Both Strokes Behind Background`: when active with a background shape, automatically enables and locks `Render Text Stroke Below Fill` (`aria-disabled="true"`, `.is-locked`, updated explanatory hover tooltip).

### Background Shapes (11 Options)
- `None`, `Full Rect Background`, `Square`, `Oval`, `Circle`, `Hexagon`, `Diamond`, `Star`, `Triangle`, `Cat Eye`, `Heart`.
- **Universal Rounded Corners (`0–200 px`, default `0 px`)**: Available on all 8 cornered shapes (`rect`, `square`, `hexagon`, `diamond`, `star`, `triangle`, `cat-eye`, `heart`; hidden on `oval` and `circle`). Uses `rx/ry` for rectangles/squares, clamped quadratic Bézier vertex fillets for polygons, and De Casteljau cubic subdivision + tangent-intersection fillets for Cat Eye and Heart cusps.
- **Shape-Specific Controls**:
  - `Square`: Square Size (`60–1600 px`) + `Fit`.
  - `Circle`: Circle Diameter (`60–1600 px`) + `Fit`.
  - `Star`: Rotation (`-180°..180°`) + Points (`4–16`).
  - `Triangle`: Rotation (`0°..360°`, normalized to fit canvas edges).
  - `Cat Eye`: Orientation (`Horizontal` / `Vertical`).
- **Shape Fill X & Y (`0%–100%`)** with `🔗 Linked` toggle (default ON).
- **Knockout Text (Boolean Subtract)**: Uses SVG `<mask id="knockout-mask">` (and offscreen Canvas 2D `destination-out` for PNG export) so overlapping script glyphs never suffer even-odd winding holes.

### Header, Canvas, Secret Settings & Export
- **Header**: Slim `48 px` bar with export-only buttons (`Export .PNG`, `Export .SVG`, no emojis) and tripled (`355 × 138 px`) inline SVG logo spilling out of the top-left corner; randomizes font on startup, local font load, and click.
- **Canvas Stage**: On-canvas `☀️ Light Grid` / `🌙 Dark Grid` toggle; `fitSvgPreviewToStage()` scales giant SVGs proportionally inside the viewport (showing `(% view)` in `#dimensionsBadge`) while keeping exports at full 1:1 native resolution.
- **Code Drawer**: Houses `SVG Output Mode` (`<path>` vs `<text>`), `Copy SVG`, byte size readout, `#svgModeNotice`, and `<pre id="svgCodeOutput">`.
- **Secret Settings (`Esc`)**: Centered dialog over a blurred greyed backdrop containing:
  - **Theme Color** RGB picker (swatch, hex, R/G/B sliders, Reset, `localStorage` persistence; updates CSS variables, logo stroke, and `strokeColor`/`bgColor` if still at defaults).
  - Red **Full Randomize** button (randomizes all artwork settings; preserves entered text, Theme Color, and Light/Dark Grid).
  - **Reset All** button (resets all settings, theme, grid, and filters; preserves loaded fonts and entered text).
- **Export Filenames**: Descriptive slug including text snippet, font/variant, warp, shape + radius/orientation/rotation, knockout/stroke tags, output mode, and `HHMMSS` timestamp.

---

## 4. Known Gotchas & Implementation Details for Future Updates
1. **Use `aria-disabled="true"` instead of native `disabled`** on buttons that need hover `title` tooltips or click feedback (currently used on `#grabGoogleFontBtn.is-deactivated` and `#textStrokeBelowBtn.is-locked`), because Chromium suppresses `title` tooltips and click events on native `disabled` buttons.
2. **Preserve `bgShape` contract for Canvas 2D PNG export**: Any new background shape added to `composeSvgWithBackground()` must populate `bgShape` using one of the types handled by `traceBgShapePath()` in `renderResultToPngCanvas()` (`rect`, `rounded-rect`, `oval`, `circle`, `polygon`, or `path` with `commands` array containing `M`, `L`, `Q`, `C`, `Z`).
3. **Keep `fullRandomizeAllSettings()` and `resetAllSettings()` in sync**: Whenever a new control or shape option is added to `state`, remember to wire it into both functions, `syncBackgroundUi()`, and `buildExportFilename()`.
4. **Google Catalog Cache Versioning**: `STORAGE_KEYS.GOOGLE_CATALOG` is currently `wordVector_googleCatalog_v2`. Bump the suffix (`v3`, etc.) if changing the cached tuple format.
5. **opentype.js GSUB `lookupType: 7` quirk**: Always use `safeStringToGlyphs()` / `resolveLineGlyphs()` instead of calling `otFont.stringToGlyphs()` directly, because certain Windows `.ttc` fonts (like `cambria.ttc`) throw on `lookupType: 7` inside `opentype.js@1.3.4`.
6. **Multi-font glyph kerning**: In `buildVectorPathSvg()`, only call `font.getKerningValue(g1, g2)` when both glyphs originate from the same `opentype.Font` instance (important when mixing primary and lazily loaded Google subset fonts).

---

## 5. Verification Workflow
- **Quick syntax check**:
  ```powershell
  node -e 'const fs=require("fs");const h=fs.readFileSync("index.html","utf8");new Function(h.match(/<script>([\s\S]*?)<\/script>\s*<\/body>/)[1]);console.log("OK");'
  ```
- **End-to-end headless Edge testing (Windows)**:
  - Node.js `v24+` (native `fetch` & `WebSocket`) + local HTTP server serving `index.html` + `msedge.exe --headless=new --disable-gpu --window-size=1280,800 --remote-debugging-port=<port>` via Chrome DevTools Protocol (`Runtime.evaluate`).
  - Always wait for `document.readyState === "complete" && typeof state !== "undefined" && Boolean(window.opentype)` before running assertions.
