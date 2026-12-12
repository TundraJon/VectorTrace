# VectorTrace
App to Trace images to Vectors

## Build Queue

### Stage 4B — Auto Trace: Lines + Trace sub-tabs (Sec 7B, 7C) — Not yet authorized
**Target version:** Stage 4B build (the app has no version number yet).

**Algorithm (VTracer-style, own JS port, no WASM)** *(Added by Claude. Change before authorizing if wanted.)*
Single file, offline, no CDN, so a Rust/WASM blob is out. Runs in a Web Worker built from a Blob URL (page stays responsive, real progress).
Per color entry, bottom to top:
1. Mask = the entry's 4A region (same frame raster, 4 MP cap, tap units).
2. Gap fill ON: dilate the mask 1 px so it tucks under its neighbors. OFF: exact mask.
3. Connected components. Drop any smaller than Minimum region size (px area). Holes kept as inner rings.
4. Trace pixel-edge outlines, then staircase removal (collapse stair-step runs onto diagonals).
5. Smooth, then simplify with a penalty-based pass (VTracer-style corner and error penalties). Output is polygons of straight segments, no curves (Sec 7C says polygon layers).
6. Round points to 0.1 frame px, map back to frame units.

**Lines sub-tab** (replaces the placeholder)
- Point density: slider + number, 0–100, default 50. Higher = more points (maps to simplify tolerance, about 4 px down to 0.25 px).
- Smoothing: slider + number, 0–100, default 50. 0 = sharp corners kept. Higher = rounder, fewer corners.
- Minimum region size: slider + number, 0–500 px, default 20.
- Gap fill: toggle, default ON.
- Settings are global (not per color), saved in snapshots, undoable. Staircase removal and stacking always on, no controls.

**Trace sub-tab** (replaces the placeholder)
- Run Trace button (disabled with no colors). Progress bar with stage label, percent from the worker.
- Result: stacked polygon layers drawn over the image, filled with each region's mean color. Stack order: largest area at the back, small details on top.
- Clear Trace button. Both Run and Clear are undoable. Re-running replaces the old result.
- "Out of date" label when colors, tolerance, rotation, flip or canvas size change after a trace. It never auto-clears or auto-runs.
- Layer names match the color entry names. Result stored in snapshots (points rounded, so snapshot size stays small). No Accept step. Fine Edit and Output read it directly (Fine Edit itself is Stage 5).

**Checks I will run**
- Synthetic zones image: polygon area within 1% of the mask, hole kept, patch layered correctly.
- Min region size drops the 40×40 square at 2000, keeps it at 500.
- Gap fill: no uncovered pixels between adjacent regions when ON.
- Density/smoothing change the point counts in the right direction.
- Level frame, Rotate 90, flips trace correctly.
- Timing on a 4 MP frame with 32 colors, worker progress arrives, UI stays responsive.
- Persistence, Undo, Clear, Out of date label, corrupt data sanitized, 0 JS errors, 390×844 and 360×640 layouts.

**Risk:** biggest build so far. If a phone is too slow at 4 MP, the fallback is a 2 MP trace cap. Hunter benchmark image is in `samples/hunter_benchmark.png` (848×1264); I'll judge quality on it plus the synthetic checks.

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
- [x] Tap-to-flood-fill sampling, additive across taps
- [x] One combined tolerance slider + number input
- [x] Add / Subtract mode toggle (green / red)
- [x] Overlay: bright highlight while selecting, color's own hue once locked, smooth fade
- [x] Show All checkbox
- [x] Undo last tap/sample
- [x] Color entry: base swatch, tolerance gradient bar, tolerance slider + input, delete
- [x] Max 32 entries; Clear All; Add New Color
- [x] Focus mode: other entries slide away, controls expand, compact pinned swatch, larger viewport, Done button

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

_Entries before #5 are in `BUILD_LOG_ARCHIVE.md`._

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

### 7. P15 — Flip image H / V (Load tab)
`index.html`: `flip`, `flipScreenAxis()` (toggles the flag and negates rotation so it mirrors on screen), `view.fx/fy` in `screenToImage`, `imageToScreen`, `render`; snapshot `flipX/flipY`; Flip buttons and Load Image moved to the title row. Worked? Yes, 0 JS errors; 57/59 new checks. Misses: Sage at 360×640 overflows the panel by 14px (the Stage 3 suite shows the same).

### 8. Load panel height
`index.html`: `.sheet.tall` (44dvh) toggled in `selectTab()` for the Load tab only. Worked? Yes, 0 JS errors; Stage 3 suite 72/72 and P15 suite 59/59 (the Sage 360×640 scroll is gone).

### 9. Stage 4A — Auto Trace: Colors sub-tab
`index.html`: sub-tab bar; `colors`, `getRaster()`, `floodInto()`, `computeMask()`, `getOverlay()`, `fadeTo()`, focus mode (`enterFocus()`, `exitFocus()`, `sampleTap()`), list/delete/clear, `serializeColors()` / `restoreColors()` in snapshots. Corrections: the canvas frame now stays level on screen while the image rotates or flips (it rotated with the image, so straightening changed nothing); Subtract taps flood at half the tolerance (full tolerance would flood back into the selection); an empty dropped color returns its number. Worked? Yes, 0 JS errors; 93/93 new checks, older suites pass (Stage 3 test expectations updated for the level frame and the Auto Trace tab).
