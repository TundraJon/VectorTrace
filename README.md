# VectorTrace
App to Trace images to Vectors

## Build Queue

### P22. Slide the image under the canvas frame (Load tab)
**Status:** Not yet authorized. **Target version:** next build.

**Why:** The frame is locked to the image center, so a smaller canvas size can only crop the middle. Jon's idea: keep the same pan/zoom interface and move the image behind the frame.

**Behavior**
- New image offset (X, Y) in frame units: where the image center sits relative to the frame center. Default 0, 0.
- Load tab: one-finger drag slides the image under the frame (the frame stays put on screen). Pinch still zooms the whole view (frame and image together), as today.
- Other tabs: drag pans the view as today, so the positioning you set stays.
- A short hint under the Load controls: "Drag to slide the image under the frame." *(Added by Claude. Change before authorizing if wanted.)*
- "Center image" button resets the offset to 0, 0. "Match Image" also resets it. *(Added by Claude. Change before authorizing if wanted.)*
- Rotation stays about the image center, flip too; the offset is applied after, in level frame units. *(Added by Claude. Change before authorizing if wanted.)*
- Limit: the image can't slide so far that the frame no longer touches it. *(Added by Claude. Change before authorizing if wanted.)*
- Pixels of the frame outside the image stay empty, as they are today when the frame is bigger than the image.
- No image scaling: one frame pixel stays one image pixel, so trace precision doesn't change. Zoom is view zoom only. *(Added by Claude. Change before authorizing if wanted.)*

**What it touches**
- `render()`, `screenToImage()`, `imageToScreen()` and `getRaster()` get the offset; the raster rebuilds when it changes.
- Saved in snapshots (`imgOffX`, `imgOffY`); older projects load with 0, 0. Part of undo (one step per drag) and of `traceSig()`.
- Taps, colors and traces stay in frame units, like with rotation: after sliding the image, masks recompute from what is now under the frame and an existing trace shows "Out of date".

**Checks:** drag moves the image and not the frame; frame crop of a known corner (zones) matches expected pixels; pinch still zooms both; other tabs still pan the view; Center and Match reset; limit holds; undo/redo; save, resume and old snapshot load; rotate + offset + flip give the right crop; trace after sliding covers the new area; double-tap reset view still works; 360×640 and 390×844 layouts fit; 0 JS errors.

**Risk:** every coordinate path (taps, masks, trace, overlays) now depends on the offset, so a missed spot would shift one of them against the image.

### P23 (option A). Auto Pick in a perceptual color space
**Status:** Not yet authorized. **Target version:** next build after P22.

**Why:** On the hunter image Auto Pick merged the face with the coat, hat, gloves and boots. Cause: k-means counts pixels, so a small face loses to big areas, and the distance (redmean-weighted RGB) puts skin and leather browns close together.

**Change (`pickCenters()`, `ensureAutoMasks()`)**
- Distance in CIELAB (D65), straight Euclidean (ΔE76), replacing `rmDist2` for Auto Pick only. Manual colors and tolerance keep their current math. *(Added by Claude. Change before authorizing if wanted.)*
- Lab values are computed once per histogram bin (and per 6-bit table entry for the nearest-center regions), not per pixel, so speed stays about the same.
- Seeding and center updates weight each bin by the square root of its pixel count, so small distinct areas still earn a center. *(Added by Claude. Change before authorizing if wanted.)*
- Unchanged: fixed seed (same image, same colors), 10 rounds, the 0.1% drop rule uses true pixel counts, centers sorted by true size, 32 cap, default 16, only unclaimed pixels, full coverage, replace-on-repress.
- Region assignment (nearest center) uses the same Lab distance, so what gets picked and what gets painted agree.

**Checks:** hunter at 16 colors: face, coat, hat, glove and boot sample points fall in at least 4 different auto colors (today they merge). Zones: manual red + Auto Pick 3 still gives exactly 27500/2500/1600, 100% covered, no overlap. Determinism. Hunter pick time within 2x of today (0.1 s); 4 MP x 32 colors pick under 1 s. Trace with auto layers still works. Regression suites (P19, 4B, P21) pass; update any expectation that depends on the exact picked colors.

**Risk:** every Auto Pick result changes, so auto colors picked before this build will differ if pressed again (saved ones stay as they are).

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
- [ ] Skin tones option for Auto Pick (P23 option B): a "Skin tones" count (default 2) reserves centers from pixels in a skin-hue range before the rest are picked. Tan coats and brown leather fall in the same range, so decide after P23 option A is tested

**Lines sub-tab (Sec 7B)**
- [x] Point density slider + input
- [x] Smoothing slider + input (VTracer penalty-based)
- [x] Minimum region size slider + input
- [x] Gap fill toggle
- [x] Staircase removal (always on) and stacking strategy (always on)
- [x] Algorithm adapted from VTracer

**Trace sub-tab (Sec 7C)**
- [x] Run Trace button and progress indicator
- [x] Result shown as stacked polygon layers over the image
- [x] Clear Trace button
- [x] Traced parts available in Fine Edit with no Accept step; Output reachable directly (stored in the project; Fine Edit and Output read it in Stages 5 and 7)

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
- [ ] Stats strip still reads `[0 layers]` and `[-/0 pts]` after a trace (it counts Fine Edit layers, which arrive in Stage 5). Should the strip show the trace's layers and points sooner?
- [ ] Minimum region size tops out at 500 px (my 4B choice). On a large canvas that is a small area; raise the limit or scale it with the canvas?
- [ ] The 4B trace shows only on the Trace sub-tab. A way to see the image with and without the layers is in no spec line (see P16 in PROPOSALS).

## Build Log

_Entries before #9 are in `BUILD_LOG_ARCHIVE.md`._

### 9. Stage 4A — Auto Trace: Colors sub-tab
`index.html`: sub-tab bar; `colors`, `getRaster()`, `floodInto()`, `computeMask()`, `getOverlay()`, `fadeTo()`, focus mode (`enterFocus()`, `exitFocus()`, `sampleTap()`), list/delete/clear, `serializeColors()` / `restoreColors()` in snapshots. Corrections: the canvas frame now stays level on screen while the image rotates or flips (it rotated with the image, so straightening changed nothing); Subtract taps flood at half the tolerance (full tolerance would flood back into the selection); an empty dropped color returns its number. Worked? Yes, 0 JS errors; 93/93 new checks, older suites pass (Stage 3 test expectations updated for the level frame and the Auto Trace tab).

### 10. Stage 4B — Auto Trace: Lines + Trace sub-tabs
`index.html`: `traceCore()` (edge tracing, staircase removal, smoothing, simplify; also runs in a Web Worker via Blob URL, main-thread fallback), `runTrace()`, `clearTrace()`, `drawTrace()`, `traceSig()` ("Out of date"), `lines` settings, `serializeTrace()` / `restoreTrace()` in snapshots, `.sheet.xtall` (54dvh) for Lines. Worked? Yes, 0 JS errors; 52/52 new checks; hunter image 6 layers in 0.35 s, 4 MP × 32 colors in 2.3 s. Notes: density curve is squared (4 px to 0.25 px), Minimum region max 500; old 4A/Stage 3 placeholder-text checks are stale by design.

### 11. P21 — Whole-image color matching
`index.html`: `makeMatcher()` (shared similarity test), `wholeInto()`, `entry.scope` (`'whole'` default for new colors, saved in snapshots, in the trace signature), "Match" row in the focus panel, `.sheet.focusing` limit 42dvh. Colors saved before this build restore as Connected. Worked? Yes, 0 JS errors; 24/24 new checks.

### 12. P19 — Auto Pick colors, Coverage view (Colors sub-tab)
`index.html`: `pickCenters()` (seeded k-means over a 6-bit histogram of the unclaimed pixels), `ensureAutoMasks()` (nearest-center regions, follow the manual colors), `getCoverage()`, `getCoverageOverlay()`, `updateCoverageReadout()`, `autoPick()`, `isSampled()`, auto entries in `serializeColors()` / `restoreColors()`, trace signature and list rows (Auto tag). Changes from the Queue: k-means reads every remaining pixel through a histogram instead of a 256×256 sample; Auto Pick and Coverage sit on the Show All row as two collapsible panels. Worked? Yes, 0 JS errors; 48/48 new checks; hunter 16/32 colors in about 0.1 s, 100% covered; 4 MP × 32 colors picks in 0.5 s.

### 13. Trace quality: stacking, speckle absorption, crossing guard
`index.html`: `runTrace()` (largest-first order, each job mask = itself + all smaller layers above), `absorbSpecks()` (specks under Minimum region size go to the neighbour with the longest border, on private mask copies), `traceCore()` two phases with a grid segment index, `chordCrosses()`, and a retry with a finer tolerance when a ring would lose over 30% of its area. Layer `area` is now the stacked area. Worked? Yes, 0 JS errors; 15/15 new checks.
