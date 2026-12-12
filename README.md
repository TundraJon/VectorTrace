# VectorTrace
App to Trace images to Vectors

## Build Queue

### P15 — Flip image H / V, Load tab (Not yet authorized; build first, then 4A)

Target version: v0.3b *(Added by Claude: stage label, the app has no version string yet)*. Source: PROPOSALS.md P15, user request.

**Behavior** *(my pick; change before authorizing if wanted)*
- [ ] Flip H mirrors the image left/right **as you see it on screen**, Flip V top/bottom, whatever the current rotation. Because a screen mirror also reverses the tilt, each press toggles that axis' flip flag and negates the rotation (quarter turns `q → (4 − q) mod 4`, fine angle `f → −f`; fine slider and number follow)
- [ ] State: `flip { x, y }` next to `rot`; applied in the render matrix, `screenToImage` and `imageToScreen` (flip first, then rotate); the canvas frame is symmetric about the center, so it is unaffected
- [ ] One undo step per press (restores flags, quarter turns and fine angle); marks the session dirty
- [ ] New image resets flips to off; double-tap reset view keeps them (pan and zoom only)
- [ ] Saved in each snapshot as `flipX`, `flipY` (schema stays 1; older snapshots without them load as off); restored on resume
- [ ] Stage 4A's sampling raster must apply the flips (noted in its spec)

**Layout** *(Added by Claude)*
- [ ] New icons `i-flip-h`, `i-flip-v`; Flip buttons are icon-only 40px (44px hit zones) with aria-labels "Flip horizontally" / "Flip vertically"
- [ ] Load Image moves up into the panel's title row (right-aligned); Rotate 90° and the two Flip buttons share the next row. Keeps the panel from growing much; if it still scrolls at 360×640 the check fails and I report it

**Not included:** flipping individual shapes (Stage 5, Sec 8); any change to Rotate 90° or the fine slider.

### Stage 4A — Auto Trace: Colors sub-tab (Not yet authorized)

Target version: v0.4a *(Added by Claude: the app has no version string yet; this is the stage label)*. Source: Sec 7A, Sec 3, Sec 5 (colors saved with the project).

**Decision needed:** what pixels the flood fill samples. My pick (A) is written below; change before authorizing if wanted.
- A *(pick)*: the canvas frame: the image resampled into the W×H canvas at the current rotation, so a tap and the final vector share one coordinate space and what the frame shows is what is sampled
- B: whatever is visible in the viewport right now (changes with zoom)
- C: the raw image, ignoring rotation and canvas size

**Sub-tab bar**
- [ ] Auto Trace tab gets a Colors / Lines / Trace sub-tab bar, instant switching (Sec 7). Lines and Trace show placeholder text until 4B

**Sampling raster** *(Added by Claude)*
- [ ] Per option A: an offscreen raster of the frame (rotation and flips applied), rebuilt when the image, rotation, flips or canvas size changes; capped at 4 MP (scaled down above that; taps and output stay in frame units)
- [ ] Taps are stored in frame coordinates, so a changed raster re-runs the same taps on whatever is there now

**Flood fill and region**
- [ ] 4-connected scanline fill from the tap point; similarity = perceptual-weighted RGB distance (redmean) to the tapped pixel's color, tolerance 0–100 (default 20) *(Added by Claude)*
- [ ] Region = the entry's taps applied in order: Add tap unions, Subtract tap removes (relative to the tapped pixel's own color, so purple bleed can be removed from a blue selection); base swatch = first Add tap's color *(Added by Claude)*
- [ ] One tolerance slider + number pair per entry (`createSliderPair`); region re-runs on change
- [ ] Add / Subtract toggle, green / red (`createSegmented`)
- [ ] Undo button removes the entry's last tap (entry-level, not the global stack)

**Overlay** (Sec 7A)
- [ ] Selecting (entry active in focus mode): bright highlight, magenta at ~60% *(color Added by Claude)*; locked: the entry's own color at ~60%; 250 ms crossfade
- [ ] An entry locks when Done is pressed, or another entry/Add New Color is chosen *(Added by Claude)*
- [ ] Show All checkbox: off = only the active entry's overlay; on = all, each in its own color

**Color list** (sheet, Colors sub-tab)
- [ ] Row: base swatch, gradient bar (base darkened to lightened by the tolerance), delete. Tap a row = focus mode
- [ ] Max 32; Add New Color (creates an empty entry and enters focus mode; first tap sets the base); Clear All asks to confirm; single delete has no confirm but is undoable
- [ ] Default names "Color 1", "Color 2"... stored now (rename UI comes in Stage 5)
- [ ] Stats strip `[N colors]` follows the entry count

**Focus mode**
- [ ] Other rows slide away; expanded controls: larger gradient bar, tolerance pair, Add/Subtract, Undo, compact pinned swatch, Done; the panel shrinks so the viewport grows (workspace re-measured after the slide)
- [ ] In focus mode a tap on the viewport samples immediately; double-tap reset view is off while focus mode is on *(Added by Claude)*
- [ ] Taps outside the focus mode on the Auto Trace tab do nothing

**Persistence and undo**
- [ ] Entries saved in each snapshot's `colors` (`{id, name, tolerance, taps: [{x, y, mode}], base}`), restored on resume (re-validated)
- [ ] Global undo (`pushUndo`) covers Add New Color, delete, Clear All and tolerance commit (one step per drag/typed commit)

**Performance** *(Added by Claude)*
- [ ] Slider drags recompute the region at most once per animation frame

**Not included:** Lines and Trace sub-tabs (4B); color renaming UI (Stage 5); the trace itself.

## Build Planner

Source: `VectorTrace_ProjectDefinition.md` v1.6. Nothing below is authorized. Section numbers refer to that doc.
Stage order is as approved. Stage 0 added at user's request (visual design pass before Stage 1).

### Stage 0 — Visual Design (Sec 1)
- [x] Two selectable themes: Blueprint Cyanotype and Sage Botanical, each with light and dark mode
- [x] Theme tokens as CSS variables: colors, fonts, spacing, radius, touch target, canvas colors, icon stroke
- [x] Fonts: Latin-subset base64 woff2 for UI sans, system monospace stack for mono
- [x] Touch target 40px visual, 44px minimum padded hit area, both themes
- [x] Side-by-side mockup approved by user before Stage 1 starts

### Stage 1 — Foundation
- [x] Single HTML file shell, canvas rendering, mobile-first (Sec 1)
- [x] Visual design defined: typography, colors, spacing, icons (Sec 1)
- [x] Persistent viewport; image always behind panels (Sec 2)
- [x] Four tabs: Load, Auto Trace, Fine Edit, Output; instant switching (Sec 2)
- [x] Stats strip: `[-/1247 pts] [12 colors] [38 layers] [400×300]` (Sec 2)
- [x] Settings icon in stats strip opening the settings panel (Sec 2)
- [x] Settings: tool strip side, default stroke color, stroke width, fill on/off, stroke on/off (Sec 13)
- [x] Settings: auto-save interval (1-30 min, 5-min snaps) plus on/off (Sec 13)
- [x] Settings: canvas background Black/White/Checker plus up to 5 custom hex presets, project-persistent, carried to new projects (Sec 13) — stored in localStorage for now
- [x] Quick-cycle background button outside Settings (Sec 13)
- [x] Settings: symmetry axis mode (Vertical / Horizontal / Horizontal-Vertical, 44° snap) (Sec 13)
- [x] Settings: dark/light theme, independent of canvas background (Sec 13)
- [x] Settings: theme choice, Blueprint Cyanotype / Sage Botanical, independent of dark/light and canvas background (new, not in Sec 13)
- [x] Slider + number input pair component, used on every slider (Sec 4)
- [ ] Tap tolerance 12-15 px on all selectable elements (Sec 4) — `TAP_TOLERANCE_PX = 14` declared, unused until shapes are selectable (Stage 5)
- [x] Animation rules: instant tabs/sub-tabs, smooth slide/fade elsewhere (Sec 3)
- [ ] Reusable port from Ship Builder: file loading, pan/zoom/rotate, transforms, HSL picker, parts system, modal system (Sec 14) — file loading, view transform, pan/pinch, modal done; HSL picker and parts system come with Stages 5-6

### Stage 2 — Save System and Resume Screen
- [x] Loading screen on every app open (Sec 12)
- [x] Empty-state landing page with "Start New Project" (Sec 12)
- [x] Auto-save, rolling 10 slots (Sec 5) — 10 rolling snapshots per project
- [ ] Slot contents: project data, colors with names, timestamp, ~120×80 base64 thumbnail (Sec 5) — everything but colors; the `colors` field is saved empty until Stage 4A
- [x] Manual save into the same 10-slot system (Sec 5)
- [x] Resume screen: up to 10 cards, editable name, timestamp, delete with confirmation, Start New Project pinned below (Sec 12) — one card per project, snapshot list on tap
- [x] Smooth fade into resumed session (Sec 5, 12)
- [x] Undo stack, 20 levels, covers every action, resets on session load (Sec 8)
- [x] localStorage/IndexedDB wrapped in try/catch

### Stage 3 — Load Tab
- [x] Load Image button (file picker), one image at a time (Sec 6)
- [x] Pinch pan/zoom (Sec 6)
- [x] 90° rotate button (Sec 6)
- [x] Fine rotation slider + number input (Sec 6)
- [x] Canvas width/height inputs and "Match Image" button, still editable after (Sec 6)
- [x] Viewport acts as crop window; no built-in crop (Sec 6)

### Stage 4 — Auto Trace Tab (split: 4A Colors sub-tab, 4B Lines + Trace sub-tabs)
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
- [ ] Sec 12 shows the resume screen only on app open; nothing says how to get back to it or start a second project mid-session. Stage 2 Queue does not add a way
- [x] Sec 5 says "rolling 10 slots" without saying per what. Resolved by user: 10 rolling slots per project; resume screen is one card per project, tap opens its snapshot list, no project cap
- [x] Sec 13 leaves defaults open for canvas background, symmetry mode and stroke-width range, and says app theme default is "TBD when visual design is defined"; Queue 1B proposes values. Resolved: built in 1B with the proposed values (user authorized the build)

## Build Log

_Entries before #2 are in `BUILD_LOG_ARCHIVE.md`._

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

### 5. Stage 3 — Load tab (rotate, fine rotation, canvas size, canvas frame, double-tap reset)
- [x] `index.html` Load tab: `#load-controls` replaces the placeholder text on the Load tab; holds Load Image, Rotate 90°, fine rotation, canvas size inputs and Match Image. Other tabs keep their placeholder text
- [x] Rotation: `rot { quarters, fine }`, `applyRotation()`, `rotateClockwise()` (now bumps `rot.quarters`), `resetRotation()`. Total angle = quarters × 90° + fine; fine rotation is `createSliderPair` -45..45, step 0.1; both rotate about the image center
- [x] Canvas size: `canvas-w` / `canvas-h` number inputs (whole pixels, 1–10000), `clampSize()`, `setCanvasSize()`, `syncSizeInputs()`; typing updates stats and frame live once in range; commit corrects to a clean in-range integer or reverts if empty
- [x] Match Image: fills from the image's natural size; disabled until an image loads; inputs stay editable
- [x] Canvas frame: drawn in `render()` over the image in the same matrix (pans, zooms and rotates with it), 2 screen px, color from the theme token `--vt-canvas-path-stroke` (cached in `frameColor`, cleared by `applyAppearance()`); no dimming outside it
- [x] Reset view (P8): `fitView()` (extracted from the image-load code; the load now calls it) and a double-tap in `onTouchEnd()` (`DOUBLE_TAP_MS = 300`, `TAP_TOLERANCE_PX`); resets pan and zoom only, keeps rotation; drags and pinches never count as taps
- [x] New image resets rotation (quarters, fine, slider); canvas size is left as it was
- [x] Shared styles: `.size-field .num` reuses the slider-pair number field styling; `i-rotate` icon added to the sprite
- Behavior choices: Match Image uses the image's natural size, not its rotated footprint; rotation is not applied to the size; the frame is drawn only when an image is loaded; a frame larger than the visible area runs off-screen (e.g. the default 400×300 on a phone)
- Verification: Playwright against the real file, 72/72 new checks; 1B suite 83/83; 1A suite 73/74 (the one miss is a stale expectation: it read the Load Image button's own `hidden` flag, which now sits on its container; checked directly that the button is visible on Load only). Covered: controls on Load only; defaults; Match Image disabled/enabled and values; live typing, clamping (0, 20000, decimal, empty); frame pixels at the canvas edges, at 90° and at combined rotation; clockwise direction; four turns back to 0; fine range/step/grid/clamp; stacking (90° + 10.5° = 100.5°); reset on new image; double-tap (refit, rotation kept, single tap, 450 ms apart, 80 px apart, drag then tap, pinch then tap, works again after pan/pinch); 44px zones and 4px gaps; both themes, light and dark, at 390×844 and 360×640 with no scrolling in the panel and no sideways scroll; 0 JS errors. Screenshots checked for Sage 360 light and Blueprint 390 dark.
- Needs a real-device check: the Rotate button and slider with a thumb; the numeric keyboard for the size inputs (Android WebView); double-tap timing against the browser's own double-tap-zoom (the canvas has `touch-action: none`, so it should not fire); frame visibility on a photo with busy edges; large photos (4000 px) rendering speed while rotating with the slider.

### 6. Stage 2 — Save system, resume screen, loading screen, undo stack
- [x] `index.html` storage: IndexedDB `vt-projects`; `openDb()`, `projects` store (id, name, createdAt, original image Blob stored once) and `snaps` store (indexed by `projectId`): `{ projectId, savedAt, kind, thumb, canvasW, canvasH, rotQuarters, rotFine, viewScale, viewOffsetX, viewOffsetY, colors: [], schema: 1 }`. Every access in try/catch or promise rejection handling
- [x] 10 rolling snapshots per project (user decision): `doSave()` adds a snapshot and deletes that project's oldest past `SNAP_LIMIT`; saves are chained (`saveSnapshot()`) so auto and manual never overlap; no cap on projects
- [x] Session: `session { projectId, name, createdAt, imageBlob, stored, dirty }`, `beginProject()` (a new image starts a new project), `markDirty()` called from new image, rotation, canvas size
- [x] Auto-save: `restartAutoSave()` on start and when `autoSaveOn` / `autoSaveMinutes` change (hook in `setSetting()`); saves only when dirty; a failure re-marks dirty so the next tick retries; silent. Pan/zoom alone does not count
- [x] Manual save: "Save now" on the Output tab (`#output-controls`), disabled until an image loads, status line with the time or the reason it failed (storage full / unavailable)
- [x] Thumbnail: `makeThumb()` captures the visible workspace, letterboxed to 120×80 JPEG 0.8
- [x] Loading screen: `#splash` with the wordmark, 700 ms minimum (`SPLASH_MS`), fades 250 ms
- [x] Landing: `#landing`, `renderLanding()`: empty state ("No saved projects yet." + Start New Project) or project cards (thumbnail of newest snapshot, name, newest timestamp, snapshot count, delete); Start New Project pinned below; `refreshProjects()`, `loadProjects()`
- [x] Snapshot list: tap a card; Back + project name; up to 10 rows (thumbnail, timestamp, Auto/Manual tag); tap a row to resume
- [x] Rename (`renameFlow()`, `renameProject()`, reuses the name modal, 60 chars max, blank ignored) and delete (`deleteFlow()`, `deleteProject()`, new `showConfirmModal()` with a Delete button; removes the project and all its snapshots)
- [x] Resume: `resumeSnapshot()` + `imageFromBlob()`: restores image, canvas size, rotation, view; syncs inputs, slider and stats; clears undo; fades in. Stored values are re-validated (bad ones fall back to safe values; a non-image thumbnail is ignored)
- [x] Undo engine: `pushUndo()`, `undo()`, `clearUndo()`, 20 levels; wired to Rotate 90, fine rotation (one step per drag or typed commit), canvas size commit, Match Image; cleared on new image, resume, Start New Project. No button
- [x] Small changes to existing code: `rotateClockwise()`, the slider's `onChange`, `setCanvasSize()` and the size handlers, `selectTab()`, `setSetting()`, `showNameModal()` (resets the OK label), image-load handler (calls `beginProject()`, enables Save now); new icon `i-back`
- Finding during verification, fixed in this build: the saved view offset was measured from the workspace center, which moves with each tab's panel height, so a project saved from the Output tab would resume shifted. It is now measured from the screen center. (Queue said workspace center; corrected here.)
- Behavior choices: a new image always starts a new project; snapshot rows have no delete; Start New Project does nothing else (the app opens empty); a project with no snapshots is not listed; the landing page only appears on app open
- Verification: Playwright against the real file, 93/93 new checks; the Stage 3 suite 72/72, 1B 83/83, 1A 73/74 (the known stale check on the Load Image button's own `hidden` flag). The 1A/1B/3 scratch tests were patched to tap Start New Project first, since the landing overlay now covers the app on open. Covered: splash and timing; empty state; Start New fade; Save now on Output only; saved record (size, rotation, view, original file bytes, 120×80 JPEG); rolling (12 saves leave 10); auto-save (idle, pan only, change, off, back on, interval restart); new image = new project; reload shows both cards, newest first; snapshot list and Back; rename (modal over the landing, blank ignored, survives reload); resuming an older snapshot restores its own values and draws the image; resumed project keeps saving into itself; undo (grouping, order, empty, cap of 20, cleared on new image / resume / Start New); delete (confirm, cancel, last-project empty state, OK label restored); corrupt stored values; IndexedDB unavailable; storage full; four layouts × light/dark at 390×844 and 360×640 (no sideways scroll, Start New pinned, 44px zones); 0 JS errors. Screenshots checked for the list, snapshot list and 360 Sage.
- Needs a real-device check: IndexedDB and Blob storage in Android WebView (including after the OS clears space); save/resume speed with a 4000 px photo; the 120×80 thumbnail looking right on a high-density screen; whether the Output tab's Save now is easy to find until Stage 7; the splash length; time formatting in the phone's locale; app killed mid-save.
