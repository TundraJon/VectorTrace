# VectorTrace
App to Trace images to Vectors

## Build Queue

### Stage 6 — Fine Edit Drawing (split into two builds)
**Status:** 6A built (v0.17). 6B not yet authorized. **Target version:** 6B next (v0.18).
**Why split:** drawing needs open paths and a new part type (touches the 5A/5B/5C code); symmetry and reference points sit on top of that, so 6A ships a working app alone.

#### 6B. Symmetry and reference points
- **Symmetry toggle** in the strip. Centerline visible when on, hidden when off, draggable, snaps to perfect vertical or horizontal with a visible indicator; position number input (frame px, X for a vertical axis, Y for a horizontal one). Axis mode comes from Settings (Vertical, Horizontal, Horizontal/Vertical with a fixed 44 degree snap, Sec 13). No free-angle mode (see Needs Decision, Sec 8 vs 13).
- **Live mirror:** while drawing, the mirrored half appears at the same time. Polygon with symmetry on: the drawn points plus their mirror (in reverse order) form ONE outline, so a silhouette half becomes a whole shape with no overlap. Rectangle, Ellipse and Line with symmetry on: the mirror is committed as a second part named "... mirror". *(Added by Claude. Change before authorizing if wanted.)*
- Moving the centerline between shapes works for several symmetric objects; the axis is saved in the project.
- **Two reference points:** default names Point A and Point B, renamable, small labeled markers on the canvas, visibility toggle, draggable at any time, saved in the project (export comes with Stage 7). Opened from a Reference Points strip button.
- **Checks:** centerline drag and both snaps (0 and 90) with the indicator, number input moves the line, all three axis modes, mirrored preview matches the final shape, polygon half-outline closes into one ring, mirror parts for Rectangle/Ellipse/Line, reference points rename/hide/drag, both saved and restored, undo for each, layouts, 0 JS errors.
- **Risk:** a mirrored point on the wrong side of a snapped or dragged axis; test with the axis moved mid-shape and with the axis off the frame.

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
- [x] Image scale independent of the canvas size: slider + number, Fit to canvas button (not in the spec; Jon's request, like ShipBuilder). Queued as "Load tab: image scale".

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
- [x] Permanent side tool strip, flippable left/right (Sec 8)
- [x] Floating context bar, slides up on selection (Sec 8)
- [x] Layers panel: slides from left, tap canvas to dismiss, two-way selection, drag-to-reorder within and across groups (Sec 8)
- [x] Layer groups named from Tab 2 colors; "Manual" group for drawn shapes; expand/collapse (Sec 8)
- [x] Part row: drag handle, visibility, lock, fill swatch, stroke swatch, name, type icon (Sec 8)
- [x] Long-press quick actions: rename, duplicate, delete (Sec 8)
- [x] Fill and stroke: independent swatches with toggles, match-stroke-to-fill, defaults, Fill OFF + Stroke OFF warning (Sec 8)
- [x] Color palette: Tab 2 colors on top, HSL picker, eyedropper, recently used, persists in project (Sec 8)
- [x] Context bar, shape selected: appearance, transform (flip H/V, scale % plus pinch), actions (name, duplicate, simplify, move to group, delete) (Sec 8)
- [x] Point edit mode: Select / Deselect / Remove, by drag rectangle and tap (Sec 8)
- [x] Selection actions: Select All, Deselect All, Invert, Delete, Delete Unselected (Sec 8)
- [x] Simplify Path: 0.1°-45.0° slider, live preview, confirm/cancel (Sec 8)
- [ ] Curve fitting (not in the spec; see P24 and the Needs Decision note on Simplify Path). Idea, modeled on how VTracer works: remove pixel staircases, detect corners by a turn threshold, fit cubic Beziers over the smooth runs between corners, splice neighbors that fit together, so a circle becomes a handful of curve segments instead of hundreds of points. Needs: parts that can hold curve segments (today rings are polygons only), drawing and hit-testing for curves, point edit on curve nodes, and a decision on how Output (Stage 7) exports curves. Controls to decide: corner threshold, segment length, splice angle. Not designed yet.

### Stage 6 — Fine Edit Drawing
- [x] Polygon tool: tap points, tap near first to close (Sec 8)
- [x] Rectangle tool: two corners, live preview (Sec 8)
- [x] Ellipse tool: center, width radius, height radius (Sec 8)
- [x] Line tool: two points, open path (Sec 8)
- [x] Auto-commit shapes; each point and each completion is one undo step (Sec 8)
- [ ] Symmetry toggle: visible, draggable centerline, snap indicator, number input for position, live mirrored half (Sec 8)
- [ ] Symmetry angle mode (deferred): a number box 0-180 degrees in Settings for a non-orthogonal centerline (Sec 8, line 381). Does not change the file format.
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
- [ ] Open paths (Line, from 6A): SVG, PNG, JONV and JONP skip the closing segment and the fill for any ring with `open`; check each exporter with a Line and a mixed open/closed part.
- [ ] Open-path guard: force fill off on any part whose rings are all open, in `afterModel` / `restoreParts`, so a missed code path can never show a fill. Plus a scratch regression test that runs every operation on an open part. (Overrides a deliberate filled arc; needs an explicit exception if that is ever wanted.)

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
- [x] Stats strip now counts Fine Edit parts and their points (Stage 5A). It still shows `[0 layers]` before the first trace, and the Auto Trace tab never shows the trace's own counts.
- [x] Symmetry angle: Sec 8 allows a specific angle, Sec 13 says no free-angle mode. Decided: 6B follows Sec 13 (Vertical / Horizontal / Horizontal-Vertical). The angle mode is deferred (see the Stage 6 Planner item); the .jon `setMirrorAxis` already stores two points, so no file change is needed later.
- [ ] Minimum region size tops out at 500 px (my 4B choice). On a large canvas that is a small area; raise the limit or scale it with the canvas?
- [ ] The 4B trace shows only on the Trace sub-tab. A way to see the image with and without the layers is in no spec line (see P16 in PROPOSALS).
- [ ] Simplify Path barely reduces points on real traces (found in 5C). A traced outline is already a polygon with large turns at every point, so the angle rule removes about 0.1% on the hunter at 5° and about 23% at 45°; it only shines on dense runs like circles. Find the most efficient fix: a distance-based rule (drop a point if the outline moves less than N px), curve fitting (see P24 in PROPOSALS), or both. Not fixed; decide before changing.

## Build Log

_Entries before #17 are in `BUILD_LOG_ARCHIVE.md`._

### 17. Stage 5B — Fine Edit: context bar, palette, eyedropper, transform, part actions
`index.html`: `syncCtx()` / `ctxBuild()` (bar with Color, Style, Transform, Actions panes; replaces the sheet while a shape is selected), `setPartColor()` / `setPartOn()` / `setPartMatch()` (Fill OFF + Stroke OFF refused), `liveEdit()` / `commitLive()` (sliders, one undo step per drag), `flipPart()` / `scalePart()` / pinch (`pinchStart/Move/End`), `buildPalette()` / `addRecent()` (12), `sampleImage()` (source pixel), `renamePart()` / `duplicatePart()` / `deletePart()` (shared with the long-press menu), `openGmenu()`; snapshot fields `palette`, part `match`. Worked? Yes, 0 JS errors; 5B 63/63, 5A 44/45 (the stale "Eyedropper disabled" check). *(Added by Claude: tabbed bar; Settings strip button hides on phones under 700 px tall while the bar is up; picking a color switches that fill/stroke on; stroke width saved in half steps.)*

### 18. Stage 5C — Fine Edit: Point Edit and Simplify Path
`index.html`: `pe` (point mode: per-ring state 0 / selected / removed, keyed to the identity of `p.rings` so edits and undo never leave a stale index), `peTap()` / `peRectApply()` / `peApplyTool()` / `peBulk()` / `peDelete()` (ring under 3 points dropped, empty part asks first), `drawPe()` (dots, 6000 cap), point pane in the context bar, `simplifyRing()` / `simplifyRings()` / `openSimp()` / `simpClose()` (live preview, one undo step). Worked? Yes, 0 JS errors; 5C 47/47. *(Added by Claude: default angle 5.0; Select re-includes a removed point; one-finger drag draws the rectangle in point mode, two fingers still zoom; no double-tap view reset in point mode.)* Note: real traces are already polygons, so on the hunter Simplify cuts only about 4% at 5 deg and 23% at 45 deg.

### 19. Load tab: image scale, independent of the canvas size
`index.html`: `imgScale` (with `zoomBoth`), used by `render()`, `getRaster()` (cache key too), `screenToImage()` / `imageToScreen()`, `clampImgOff()`, `traceSig()` (only when not 100%), snapshots (`imgScale`, old ones load at 100%); slider + number (`loadUi.scale`, one undo step per drag), `fitBtn` (Fit to canvas), Match Image resets it, Load-tab pinch in `onTouchMove()` scales the image unless "Zoom canvas with image" is checked. Worked? Yes, 0 JS errors; scale 32/32; 4B 52/52, P19 48/48, P21 24/24, 5C 47/47, trace 15/15; 5A, 5B and P22 fail only their old-behavior checks (Eyedropper/Simplify were "disabled"; Load pinch zooms the view; Load panel fits without scrolling). *(Added by Claude: the Load panel now scrolls at 360x640; Fit clamps at 1%.)*

### 20. App version on screen (v0.16)
`index.html`: `APP_VERSION` (the one place it is written), filled into every `[data-ver]`: splash top right, Projects screen top right, Settings header "Settings (v0.16)" in normal weight. Worked? Yes, 0 JS errors; checked at 360x640 and 390x844. Rule from now on: bump `APP_VERSION` by one every build (next: v0.17).

### 21. Stage 6A — Fine Edit: drawing tools (v0.17)
`index.html`: `draw` / `drawTool` with `drawPlace()` / `drawComplete()` / `drawPreview()` / `drawStop()`, Draw flyout (Polygon, Rectangle, Ellipse, Line), open rings (`ring.open`) through `partPath`, `mapRings`, `peDelete`, `simplifyRing`, `serializeParts` / `restoreParts` (type and `open` now saved), drawn parts land in the Manual group. Worked? Yes, 0 JS errors; 6A 48/48; 5C, scale, 4B, P19, P21, trace pass; 5A, 5B, P22 fail only their old-behavior checks (strip now has Draw).
