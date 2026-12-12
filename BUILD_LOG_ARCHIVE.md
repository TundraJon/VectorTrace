# Build Log Archive

Older Build Log entries, moved out of README.md to keep it short. Append-only; search only when needed.

### 1. Stage 0 — Visual design mockup (Blueprint Cyanotype + Sage Botanical)
- [x] `mockups/stage0_theme_mockup.html`: new single-file, offline review mockup (177 KB). Not the app shell.
- [x] Theme tokens per `[data-theme]` (fonts, radius, spacing, touch target 40px, icon stroke/cap/join); color + canvas tokens per `[data-theme][data-mode]`
- [x] Fonts embedded as Latin-subset base64 woff2: IBM Plex Sans 400/500/600, Plus Jakarta Sans 400/500/600 (from npm `@fontsource` 5.3.0); mono is the system stack
- [x] Hit areas: `.hit::after` pads each 40px control to a 44px zone; `.hit-pad` does the same for the slider and number input
- [x] `draw()` paints the canvas from the CSS variables via `getComputedStyle`; helpers `rr()`, `smooth()`
- [x] `bindPair()` slider + number sync; `wireApp()` clones one template into both panels; `apply()` / `loadState()` / `saveState()` (try/catch) for the View, Theme, Mode toggles
- [x] Shows: stats strip, tool strip, floating context bar, layers rows, slider+number pair, palette, buttons, four-tab bar, sample canvas (path, nodes, handles, marquee, grid)
- [x] *(Added by Claude)* Fonts/spacing/radius/touch target hoisted to theme level; icon stroke/cap/join as CSS variables; number-input spinners hidden (they clipped "12.5")
- Verification: Playwright against the real file, 60/60 checks. Token values match the spec in both themes and modes; all 6 font faces loaded; 38 `.hit` controls per theme have a 44px zone with a real hit-test and no overlapping zones; canvas pixel matches `--vt-canvas-node-selected-fill` in all four looks; slider/number sync and clamp; Single view and theme toggle; 0 JS errors; 0 failed requests; no horizontal scroll at 360px. Screenshots checked for all four looks plus 360px. First run showed 2 hit-test failures; both were test errors (points outside the viewport, and pixel snapping at 4px gaps), not app bugs.
- Needs a real-device check: feel of 40px buttons with 44px zones on a phone thumb; font rendering and sizes in Android WebView; canvas sharpness on a high-density screen; custom slider thumb in WebView; Sage layer-name truncation at narrow widths; dark-mode contrast outdoors.

### 2. Stage 0 — Sage Botanical font changed to IBM Plex Sans
- [x] Replaced Plus Jakarta Sans with IBM Plex Sans for Sage Botanical, at the user's request; both themes now share one UI font family (Entry 1 still names Plus Jakarta Sans; this entry supersedes it)
- [x] `mockups/stage0_theme_mockup.html`: removed the three Jakarta `@font-face` blocks; Sage `--vt-font-ui` now the Plex stack; Sage caption updated
- [x] Embedded font data now 3 files (Plex 400/500/600); mockup file 177 KB to 128 KB
- [x] Themes still differ in colors, radius (3px / 10px), spacing density, icon cap/join and stroke width
- Verification: Playwright against the real file, 59/59 checks (was 60; the two per-family font checks collapsed into one). All 3 font faces loaded, both panels render Plex, tokens unchanged, hit areas and canvas checks still pass, 0 JS errors, 0 failed requests. Screenshots checked: side by side light/dark and 360px. At 360px "Sun disc" now fits in Sage; "Horizon line" still truncates (logged in Needs Decision).
- Needs a real-device check: Plex rendering and weights in Android WebView; whether Sage still feels distinct enough from Blueprint with the same font.

### 3. Stage 1A — App shell, themes, tabs, stats strip, viewport
- [x] `index.html`: new single-file, offline app shell (126 KB); IBM Plex Sans 400/500/600 embedded
- [x] Themes: Stage 0 token blocks copied as-is onto `<html data-theme data-mode>`; `applyThemeFromUrl()` reads `?theme=` and `?mode=` (invalid values fall back to Blueprint / light)
- [x] Viewport: `<canvas id="vp">` fixed behind all panels (`dvh` height); `resizeCanvas()`, `measureWorkspace()`, `render()` (device-pixel-ratio aware; background white in light mode, near-black in dark)
- [x] Stats strip: `appState`, `updateStats()` renders `[-/0 pts] [0 colors] [0 layers] [400×300]`
- [x] Tabs on top, instant: `selectTab()` with placeholder panel content per tab; Load Image button on the Load tab
- [x] Settings shell: `setSettingsOpen()`, slide-down panel behind the bars, fading scrim; opens from any tab; close button or scrim tap closes
- [x] `createSliderPair()`: reusable slider + number component (sync, clamp on commit, 44px wrappers, spinners hidden)
- [x] `showNameModal()`, `confirmModal()`, `cancelModal()`: ShipBuilder's modal generalized (single-line and multiline)
- [x] Ported from ShipBuilder: FileReader image load, `setViewRotation()`, `screenToImage()`, `imageToScreen()`, `rotateClockwise()`, one-finger pan and two-finger pinch-zoom about the midpoint
- [x] `TAP_TOLERANCE_PX = 14` declared; not used until stages with selectable shapes
- [x] Controls are 40px visual with 44px hit zones (`.hit`, `.hit-pad`)
- Correction to the Queue: it said pan, pinch and twist-rotate. In ShipBuilder the two-finger twist rotates a selected part, not the view, so the view gets pan and pinch-zoom only. View rotation is `rotateClockwise()`; its button arrives in Stage 3.
- Deviations from the Stage 0 mockup: stats chips are text-only so the strip stays one row at 360px (Sage's roomier spacing wrapped in the mockup); the active-tab bar is on the bottom edge now that tabs are on top.
- Not built: mouse drag and wheel zoom. Touch only, like ShipBuilder; desktop pan/zoom is a proposal. `touchcancel` is handled like `touchend` (ShipBuilder did not).
- Verification: Playwright against the real file on a touch-emulated phone, synthetic finger gestures through CDP, 74/74 checks. Stats text and state updates; tabs on top, viewport fills the screen behind the panels; tab switches have no transition; settings opens and closes from all 4 tabs; image fitted and centered, red/blue pixels land where expected; one-finger pan moves by exactly the finger delta; pinch doubles and halves zoom and keeps the midpoint fixed; lifting one finger mid-pinch causes no jump; 90° rotation and transform round-trip; slider pair sync, clamp and 44px wrappers; modal Enter, Escape, Cancel, OK and multiline; hit areas for every control with the panel closed and open; all four looks match their tokens and use Plex; 360px has no horizontal scroll and a one-row stats strip; 0 JS errors; 0 failed requests. Screenshots checked for the four looks, settings open, and 360px. Several early failures were test mistakes (CDP touch semantics, a hidden control counted, thresholds), not app bugs.
- Needs a real-device check: pan and pinch feel and smoothness with a large (12 MP) photo; memory use on big images; `dvh` and safe-area padding on Android WebView and notched phones; Plex rendering in WebView; settings slide smoothness; the file picker on Android (gallery and camera); modal keyboard behavior on mobile; thumb reach for tabs at the top.

### 4. Stage 1B — Settings panel and persistence
- [x] `index.html`: settings model `DEFAULT_SETTINGS`, `sanitizeSettings()`, `loadSettings()`, `saveSettings()`, `setSetting()`; one JSON object in localStorage key `vt-settings-v1`, every field validated on its own, every storage access in try/catch
- [x] Panel contents from `buildSettings()` in Sec 13 order: Drawing defaults (tool strip side, stroke color, stroke width, fill, stroke), Auto-save (on/off + interval), Canvas background, Symmetry axis mode, App theme (mode + theme choice). The body scrolls inside a panel capped at 72% of the screen
- [x] Reusable controls: `createSwitch()`, `createSegmented()`, `createHexField()` with `normalizeHex()` (accepts `#RGB` / `#RRGGBB`, any case); `createSliderPair()` gained `snap`, `setDisabled()` and step-grid rounding
- [x] Auto-save: `snapAutoSave()` gives 1 minute, then 5-minute steps to 30; typing applies only on commit, dragging snaps live; the toggle disables and dims the interval
- [x] Canvas background: `fillViewportBackground()`, `checkerPattern()`, `setBackground()`, `cycleBackground()`, `addCustomBg()`, `deleteCustomBg()`, `renderBgLists()`, `updateBgCycleButton()`; up to 5 custom hex presets with hex shown and a delete button; quick-cycle button under the tab bar at the right edge (hidden while Settings is open)
- [x] Appearance: `applyAppearance()` applies theme and mode live; `applyUrlOverride()` replaces `applyThemeFromUrl()` and no longer saves anything by itself
- [x] Applied live today: theme, mode, canvas background. Stored only until their features exist: tool strip side, stroke defaults, auto-save (Stage 2), symmetry mode (Stage 6)
- Behavior choices: a duplicate custom hex selects the existing preset instead of adding a copy; deleting the active preset falls back to white; the 1A tie between viewport background and mode is gone (white by default in both modes)
- Added by Claude beyond the Queue: captions under the built-in swatches, a one-line note under the symmetry options about the 44° snap, a trash icon in the sprite
- Findings during verification, fixed in this build: (1) typed values on a slider pair could differ from the saved value because the range input rounds silently; values now land on the step grid, and the snap runs first so 2.9 minutes snaps to 1; (2) the scroll container clipped the 2px hit zone of controls flush with its edges and the overflow added a sideways scroll; fixed with 4px side padding and hidden horizontal overflow
- Verification: Playwright against the real file, 83/83 new checks plus the full 1A suite again at 74/74 (one 1A expectation updated because the viewport background is now its own setting). Covered: defaults and panel order; every setting changes, saves and restores after a reload; theme and mode apply live and stay independent of the canvas background; hex validation; auto-save snapping table (18 cases), typing without transient values, slider snapping; stroke width grid; background pixels for black, white, checker and a custom color; quick-cycle order including customs and wrap; add, duplicate, 5-preset cap, delete selected and unselected; corrupt JSON, partly invalid JSON and blocked storage all fall back without errors; URL override not saved; panel scroll and reach at 390x844 and 360x640 in both themes; hit areas, no overlapping zones and no sideways scroll; 0 JS errors. Screenshots checked for the panel top and bottom, 360px, and the dark checker look.
- Needs a real-device check: number and range inputs in Android WebView (decimal keyboard, no spinners); the on-screen keyboard covering the hex fields near the bottom of the panel; scroll feel and overscroll inside the panel; settings surviving the app being killed and reopened; checker scale on a high-density screen; reaching the quick-cycle button with a thumb.
