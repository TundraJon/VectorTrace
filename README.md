# VectorTrace
App to Trace images to Vectors

## Build Queue

**Not yet authorized.** Stage 1B — Settings Panel and Persistence

Goal: fill the Stage 1A settings shell with every setting in spec Sec 13, apply the ones that have something to act on today (theme, mode, canvas background), and keep all of them across reloads. Edits `index.html`. Covers the Planner's Stage 1 Settings items.

From the spec (Sec 13, in the spec's order):
- Tool strip side: Left / Right toggle. Default Right.
- Default stroke color: customizable, applies to new shapes. Default Black.
- Default stroke width: slider + number input. Default 2.
- Default fill on/off: toggle. Default ON.
- Default stroke on/off: toggle. Default ON.
- Auto-save interval: slider + number input, 1-30 minutes. Snaps to 5-minute steps from 5 to 30 (5, 10, 15, 20, 25, 30); 1 minute available as the low end. Default 5. Plus an on/off toggle that disables auto-save entirely.
- Canvas background: Black, White, Checker, plus up to 5 custom hex presets. Each custom preset shows its hex code under its swatch and has a delete button. Quick-cycle button outside Settings: Black, White, Checker, Custom 1, Custom 2, and so on.
- Symmetry axis mode: three radio options. Vertical, Horizontal, Horizontal/Vertical (drag freely, snaps to 0° or 90° within a fixed 44° tolerance, no slider). No free-angle mode.
- App theme: Dark / Light toggle for the UI chrome only, independent of the canvas background.
- App theme choice: Blueprint Cyanotype / Sage Botanical (new; not in Sec 13; Planner Stage 1).
- Tap tolerance stays fixed and is not a setting (Sec 13 "Explicitly NOT Settings"); `TAP_TOLERANCE_PX` already exists from 1A.

Persistence:
- One `settings` object saved to localStorage as JSON. Every read and write wrapped in try/catch (CLAUDE.md). Each field is validated on load (type, range, allowed values); anything invalid falls back to its default. Corrupt or blocked storage means defaults and the app still runs.
- Changes apply immediately: theme, mode and canvas background redraw live. Settings with no feature to act on yet (tool strip side, stroke defaults, auto-save, symmetry mode) are stored only; their features arrive in Stages 2, 5 and 6.

Reusable components (built once, used by every group):
- `createSwitch()` on/off toggle, `createSegmented()` for Left/Right, Dark/Light, theme choice and the three symmetry radios, `createHexField()` (hex text field with live swatch and validation, accepts `#RGB` or `#RRGGBB`, normalizes to uppercase `#RRGGBB`) used for both the default stroke color and adding custom backgrounds.
- `createSliderPair()` gains an optional `snap(value)` function so the auto-save slider and number box can snap to 1, 5, 10 ... 30.
- All controls are 40px visual with 44px hit zones.

*(Added by Claude. Change before authorizing if wanted.)*
- Defaults the spec leaves open: canvas background White; symmetry mode Vertical; app theme Light with Blueprint Cyanotype (spec says "TBD when visual design is defined"); stroke width range 0.5 to 50 in steps of 0.5.
- Canvas background, custom presets and the selected background are stored in the same localStorage object for now. Sec 13 says they belong inside the project file, but there are no projects until Stage 2 (and the JONP format in Stage 7), so they move there when those stages are built. They behave as the carry-forward set for new projects.
- Quick-cycle button: a floating 40px button at the right edge just below the tab bar, showing a swatch of the current background. Alternative: in the stats strip (tight at 360px wide).
- Checker is drawn on the canvas as 12px squares of white and light gray.
- Deleting the selected custom preset switches the background to White. The Add button disables at 5 presets.
- The 1A tie between viewport background and mode is replaced by this setting; the `?theme=` and `?mode=` URL parameters stay as a non-saving override for testing and screenshots.
- The settings panel gets a max height of about 72% of the screen and scrolls inside, so all groups fit at 360px wide.
- No "Reset to defaults" button (not in the spec); listed as a proposal.

Verification plan: drive the real page. 0 JS errors; every setting changes, saves and restores after a reload; theme, mode and background apply live in all four looks; auto-save snapping table (1, 2, 3, 7, 12, 29, 31, typed values); hex validation cases; add up to 5 presets, delete one, delete the selected one; quick-cycle order including customs; corrupt JSON and blocked storage fall back to defaults without errors; settings panel scrolls at 360x640; hit areas for every control; screenshots of the open panel in the four looks.

## Build Planner

Source: `VectorTrace_ProjectDefinition.md` v1.6. Nothing below is authorized. Section numbers refer to that doc.
Stage order is as approved. Stage 0 added at user's request (visual design pass before Stage 1).

### Stage 0 — Visual Design (Sec 1)
- [ ] Two selectable themes: Blueprint Cyanotype and Sage Botanical, each with light and dark mode
- [ ] Theme tokens as CSS variables: colors, fonts, spacing, radius, touch target, canvas colors, icon stroke
- [ ] Fonts: Latin-subset base64 woff2 for UI sans, system monospace stack for mono
- [ ] Touch target 40px visual, 44px minimum padded hit area, both themes
- [ ] Side-by-side mockup approved by user before Stage 1 starts

### Stage 1 — Foundation
- [ ] Single HTML file shell, canvas rendering, mobile-first (Sec 1)
- [ ] Visual design defined: typography, colors, spacing, icons (Sec 1)
- [ ] Persistent viewport; image always behind panels (Sec 2)
- [ ] Four tabs: Load, Auto Trace, Fine Edit, Output; instant switching (Sec 2)
- [ ] Stats strip: `[-/1247 pts] [12 colors] [38 layers] [400×300]` (Sec 2)
- [ ] Settings icon in stats strip opening the settings panel (Sec 2)
- [ ] Settings: tool strip side, default stroke color, stroke width, fill on/off, stroke on/off (Sec 13)
- [ ] Settings: auto-save interval (1-30 min, 5-min snaps) plus on/off (Sec 13)
- [ ] Settings: canvas background Black/White/Checker plus up to 5 custom hex presets, project-persistent, carried to new projects (Sec 13)
- [ ] Quick-cycle background button outside Settings (Sec 13)
- [ ] Settings: symmetry axis mode (Vertical / Horizontal / Horizontal-Vertical, 44° snap) (Sec 13)
- [ ] Settings: dark/light theme, independent of canvas background (Sec 13)
- [ ] Settings: theme choice, Blueprint Cyanotype / Sage Botanical, independent of dark/light and canvas background (new, not in Sec 13)
- [ ] Slider + number input pair component, used on every slider (Sec 4)
- [ ] Tap tolerance 12-15 px on all selectable elements (Sec 4)
- [ ] Animation rules: instant tabs/sub-tabs, smooth slide/fade elsewhere (Sec 3)
- [ ] Reusable port from Ship Builder: file loading, pan/zoom/rotate, transforms, HSL picker, parts system, modal system (Sec 14)

### Stage 2 — Save System and Resume Screen
- [ ] Loading screen on every app open (Sec 12)
- [ ] Empty-state landing page with "Start New Project" (Sec 12)
- [ ] Auto-save, rolling 10 slots (Sec 5)
- [ ] Slot contents: project data, colors with names, timestamp, ~120×80 base64 thumbnail (Sec 5)
- [ ] Manual save into the same 10-slot system (Sec 5)
- [ ] Resume screen: up to 10 cards, editable name, timestamp, delete with confirmation, Start New Project pinned below (Sec 12)
- [ ] Smooth fade into resumed session (Sec 5, 12)
- [ ] Undo stack, 20 levels, covers every action, resets on session load (Sec 8)
- [ ] localStorage/IndexedDB wrapped in try/catch

### Stage 3 — Load Tab
- [ ] Load Image button (file picker), one image at a time (Sec 6)
- [ ] Pinch pan/zoom (Sec 6)
- [ ] 90° rotate button (Sec 6)
- [ ] Fine rotation slider + number input (Sec 6)
- [ ] Canvas width/height inputs and "Match Image" button, still editable after (Sec 6)
- [ ] Viewport acts as crop window; no built-in crop (Sec 6)

### Stage 4 — Auto Trace Tab
**Colors sub-tab (Sec 7A)**
- [ ] Tap-to-flood-fill sampling, additive across taps
- [ ] One combined tolerance slider + number input
- [ ] Add / Subtract mode toggle (green / red)
- [ ] Overlay: bright highlight while selecting, color's own hue once locked, smooth fade
- [ ] Show All checkbox
- [ ] Undo last tap/sample
- [ ] Color entry: base swatch, tolerance gradient bar, tolerance slider + input, delete
- [ ] Max 32 entries; Clear All; Add New Color
- [ ] Focus mode: other entries slide away, controls expand, compact pinned swatch, larger viewport, Done button

**Lines sub-tab (Sec 7B)**
- [ ] Point density slider + input
- [ ] Smoothing slider + input (VTracer penalty-based)
- [ ] Minimum region size slider + input
- [ ] Gap fill toggle
- [ ] Staircase removal (always on) and stacking strategy (always on)
- [ ] Algorithm adapted from VTracer

**Trace sub-tab (Sec 7C)**
- [ ] Run Trace button and progress indicator
- [ ] Result shown as stacked polygon layers over the image
- [ ] Clear Trace button
- [ ] Traced parts available in Fine Edit with no Accept step; Output reachable directly

### Stage 5 — Fine Edit Core
- [ ] Permanent side tool strip, flippable left/right (Sec 8)
- [ ] Floating context bar, slides up on selection (Sec 8)
- [ ] Layers panel: slides from left, tap canvas to dismiss, two-way selection, drag-to-reorder within and across groups (Sec 8)
- [ ] Layer groups named from Tab 2 colors; "Manual" group for drawn shapes; expand/collapse (Sec 8)
- [ ] Part row: drag handle, visibility, lock, fill swatch, stroke swatch, name, type icon (Sec 8)
- [ ] Long-press quick actions: rename, duplicate, delete (Sec 8)
- [ ] Fill and stroke: independent swatches with toggles, match-stroke-to-fill, defaults, Fill OFF + Stroke OFF warning (Sec 8)
- [ ] Color palette: Tab 2 colors on top, HSL picker, eyedropper, recently used, persists in project (Sec 8)
- [ ] Context bar, shape selected: appearance, transform (flip H/V, scale % plus pinch), actions (name, duplicate, simplify, move to group, delete) (Sec 8)
- [ ] Point edit mode: Select / Deselect / Remove, by drag rectangle and tap (Sec 8)
- [ ] Selection actions: Select All, Deselect All, Invert, Delete, Delete Unselected (Sec 8)
- [ ] Simplify Path: 0.1°-45.0° slider, live preview, confirm/cancel (Sec 8)

### Stage 6 — Fine Edit Drawing
- [ ] Polygon tool: tap points, tap near first to close (Sec 8)
- [ ] Rectangle tool: two corners, live preview (Sec 8)
- [ ] Ellipse tool: center, width radius, height radius (Sec 8)
- [ ] Line tool: two points, open path (Sec 8)
- [ ] Auto-commit shapes; each point and each completion is one undo step (Sec 8)
- [ ] Symmetry toggle: visible, draggable centerline, snap indicator, number input for position, live mirrored half (Sec 8)
- [ ] Two named reference points: default Point A / Point B, renamable, visibility toggle, draggable, saved in project and all exports (Sec 8)

### Stage 7 — Output and File Formats
- [ ] Preview: vector only, background toggle black/white/checker (Sec 9)
- [ ] Zone 1: Save Project / Load Project (JONP), visually distinct (Sec 9)
- [ ] Zone 2: SVG export (Sec 9)
- [ ] Zone 2: PNG export with resolution chooser (1x-4x, custom width, live output size, Confirm) (Sec 9)
- [ ] Zone 2: JONV export (Sec 9)
- [ ] JONP encoder/decoder with optional image flag (Sec 10)
- [ ] JONV encoder/decoder (Sec 10)
- [ ] Int16 ×10 coordinate encoding, 3-byte RGB colors (Sec 10)
- [ ] Full opcode table 0x01-0x17 and 0xFF (Sec 10)
- [ ] State-based opcode behavior; mirror stored once with setMirrorAxis, decoder reflects at runtime (Sec 10)

### Needs Decision (logged inconsistencies, not fixed)
- [ ] Doc has no Section 11 (numbering jumps 10 to 12)
- [ ] Header says v1.6; Sec 16 says locked as of v1.5
- [ ] Symmetry: Sec 8 allows a specific non-orthogonal angle; Sec 13 says no free-angle mode and a fixed 44° snap
- [ ] Sec 2 points to Sec 14 for settings; settings are Sec 13
- [ ] Reference-points "included in all export formats" line appears twice in Sec 8
- [x] Int16 ×10 caps coordinates at ±3276.7; "Match Image" on a large photo (e.g. 4000 px) would overflow. Resolved by user: store a per-file scale in the header; the encoder picks the largest scale (up to x10) that fits the biggest coordinate and the decoder divides by it. Sec 10 and the Stage 7 spec need updating when that stage is queued
- [ ] Stage 1 item "Visual design defined" now overlaps Stage 0
- [ ] Theme setting is not in the source doc's Sec 13; Sec 13 needs updating if approved
- [ ] Touch target 40/44px vs Sec 4 tap tolerance 12-15 px: confirm Sec 4 applies to canvas elements only
- [ ] Sage layer names can truncate at 360px wide ("Horizo…" for "Horizon line"); row has little room at that width (seen in Stage 0 mockup)
- [x] Tab bar position: spec Sec 2 says tabs "across the top"; the approved Stage 0 mockup showed them at the bottom. Resolved by user: tabs on top (built in 1A)
- [ ] Sec 13 puts custom canvas-background presets inside the project file, but there are no projects until Stage 2 (JONP in Stage 7). Queue 1B keeps them in localStorage for now
- [ ] Sec 13 leaves defaults open for canvas background, symmetry mode and stroke-width range, and says app theme default is "TBD when visual design is defined"; Queue 1B proposes values

## Build Log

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
