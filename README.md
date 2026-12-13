# VectorTrace
App to Trace images to Vectors

## Build Queue

### Load tab: image scale (independent of canvas size)
**Status:** Not yet authorized. **Target version:** next build, before Stage 6.
- **Why:** canvas size is already free (type any W x H), but the image is always drawn at 100%. A 1000x1000 image under a 100x100 canvas can only be cropped, not shrunk to fit.
- **Image scale control** (Load tab, under Fine rotation): slider + number box in %, range 1 to 1000, step 1, default 100. Scales the image only; the canvas frame stays put. Scales about the point under the frame center (the slide offset scales with it, so what is centered stays centered) *(Added by Claude. Change before authorizing if wanted.)*
- **Fit to canvas** button: scale so the whole image sits inside the frame, offset reset to 0 (one undo step). A 1000x1000 image in a 100x100 canvas gives 10%.
- **Match Image** also resets the scale to 100% (with its existing undo).
- **Pinch on the Load tab follows a checkbox, "Zoom canvas with image", default UNCHECKED.** Unchecked: pinch scales only the image behind the fixed frame (about the point between the fingers, and the finger drift slides the image, like the one-finger drag), and it updates the scale slider and number. Checked: pinch zooms image and frame together, exactly as today. Double-tap still resets the view. Other tabs pinch-zoom as today. The checkbox is not saved: it is unchecked on every app start. *(Added by Claude. Change before authorizing if wanted.)*
- **Plumbing:** `imgScale` joins `imgOff` in `render()`, `getRaster()` (smoothing quality high so a 10:1 shrink is not jagged), `screenToImage()` / `imageToScreen()` (so the 5B eyedropper still samples the right pixel), `clampImgOff()` (uses the scaled image size), snapshots (`imgScale`, old snapshots load at 100%), and `traceSig()` (only when not 100%, like the offset). One undo step per slider drag.
- **Checks:** (pinch) unchecked: a pinch changes the image scale and number box, not the frame or the view zoom; checked: view zoom changes and the image scale does not; the point between the fingers stays put when scaling; one undo step per pinch; checkbox resets to unchecked on restart; other tabs unaffected; 50% halves the image on screen with the frame unchanged; Fit on 1000x1000 / 100x100 gives 10% and the whole image inside the frame; slider and number box stay in sync; screenToImage / imageToScreen round-trip at several scales with rotation, flip and slide; the raster pixel at the frame center equals the source pixel under it; trace shows Out of date after a scale change and not at 100%; Match Image resets and undoes; save/resume keeps it and an old snapshot loads at 100%; eyedropper pixel equals the source pixel at a non-100% scale; slide clamp keeps the image reachable at 10% and 1000%; Auto Pick and a trace still run on a scaled image; layout 360x640 (the Load panel gains a row, check it still fits or scrolls cleanly); P22, 4B, P19, 5A-5C regressions; 0 JS errors.
- **Risk:** every place that maps screen, frame and image coordinates now has a third factor; a missed spot shows as the trace or eyedropper being off when the scale is not 100%.

### Stage 6 — Fine Edit Drawing (split into two builds)
**Status:** Not yet authorized. **Target version:** 6A first, then 6B.
**Why split:** drawing needs open paths and a new part type (touches the 5A/5B/5C code); symmetry and reference points sit on top of that, so 6A ships a working app alone.

#### 6A. Drawing tools
- **Tool strip:** a Draw button opens a small flyout with Polygon, Rectangle, Ellipse, Line (one tap picks the tool; tap Draw or Select again to leave). Keeps the strip at 8 buttons, which fits 360x640. *(Added by Claude. Change before authorizing if wanted.)*
- **Polygon:** tap to place points, tap within 14 px of the first point (3+ points) to close. **Rectangle:** tap two corners, live preview while the second point moves, auto-closes (axis-aligned, 4 points). **Ellipse:** tap the center, then the width radius, then the height radius (axis-aligned, live preview); stored as a 64-point polygon until curve fitting exists *(Added by Claude)*. **Line:** two taps, open path, stroke only.
- **Auto-commit, no confirm button.** Each placed point is one undo step (undo removes that point); finishing a shape is one undo step. Switching tool or tab with an unfinished polygon of 3+ points closes it; fewer than 3 discards it *(Added by Claude)*.
- **New parts:** type `drawn`, named Polygon 1, Rectangle 1, Ellipse 1, Line 1, added to the front of the Manual group (created on first use, shown at the top of the Layers list). Fill and stroke come from the Settings defaults (fill color: the first Recently used color, else gray) *(Added by Claude)*.
- **Open paths:** a ring gets an `open` flag. Drawn with no closing segment, never filled, hit-tested on the stroke only. Fill OFF + Stroke OFF stays blocked; for an open path the Fill controls are disabled. Point Edit, Delete and Simplify treat open rings as 2-point minimum and do not wrap the last point to the first.
- **Save/resume:** part type and the `open` flag are saved and restored (today `restoreParts()` forces type `traced`).
- **Checks:** each tool places the right geometry (Polygon close by tap near first, under 3 points cannot close; Rectangle 4 points; Ellipse radii match the taps; Line open); live previews; per-point undo walks back to an empty canvas; completion is one undo step; shapes land in Manual at the front; open path never fills and selects by its stroke; Point Edit, Simplify, flip, scale, pinch, duplicate work on drawn parts; Settings defaults applied; unfinished polygon on tool switch (3+ closes, fewer discards); save/resume keeps type and open flag; one-finger drag still pans while a tool is on; layouts 360x640 and 390x844 (flyout inside the screen, bar and strip uncovered); 0 JS errors.
- **Risk:** open rings reach code written for closed polygons (drawing, hit-testing, point edit, simplify, flip/scale, serialize); a missed spot shows as a filled or wrapped open line.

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
- [ ] Image scale independent of the canvas size: slider + number, Fit to canvas button (not in the spec; Jon's request, like ShipBuilder). Queued as "Load tab: image scale".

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
- [ ] Polygon tool: tap points, tap near first to close (Sec 8)
- [ ] Rectangle tool: two corners, live preview (Sec 8)
- [ ] Ellipse tool: center, width radius, height radius (Sec 8)
- [ ] Line tool: two points, open path (Sec 8)
- [ ] Auto-commit shapes; each point and each completion is one undo step (Sec 8)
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

_Entries before #14 are in `BUILD_LOG_ARCHIVE.md`._

### 14. P23 (option A) — Auto Pick in CIELAB
`index.html`: `rgbToLab()`, `labDist2()` (replace `rmDist2`), `pickCenters()` (Lab distance, square-root pixel weights for seeding and center updates), `ensureAutoMasks()` (nearest center in Lab). Worked? Yes, 0 JS errors; P19 48/48, 4B 52/52, P21 24/24. Hunter at 16 colors: the face now gets its own skin tones (#9a7b63, #cbb499) where it used to share grays with the hat and coat. Pick time unchanged (0.1 s).

### 15. P22 — Slide the image under the canvas frame (Load tab)
`index.html`: `imgOff` (image center vs frame center, level frame px), `clampImgOff()`, `screenToImage()` / `imageToScreen()` / `render()` / `getRaster()` use it, Load-tab one-finger drag in `onTouchMove()` / `onTouchEnd()` (one undo step per drag), "Center image" button and hint, Match Image resets it, `imgOffX/imgOffY` in snapshots (older ones load centered), added to `traceSig()` only when non-zero. `.sheet.tall` 44dvh to 50dvh for the extra row. Worked? Yes, 0 JS errors; 25/25 new checks; P15, 1B, 2, 4B, P19, P21 pass. Two Stage 3 and 1A checks that expected a Load-tab drag to pan now fail by design.

### 16. Stage 5A — Fine Edit: parts, selection, tool strip, Layers panel
`index.html`: `model` (groups back-to-front, parts share ring arrays with the trace), `rebuildParts()` / `restoreParts()` / `serializeParts()`, `modelEdit()` (one undo step per change), `drawParts()`, `partAt()` / `fineTap()` (14 px tolerance, frontmost, skips hidden and locked), tool strip (side from Settings), Layers panel (groups, reorder by handle within and across groups, hide, lock, long-press Rename / Duplicate / Delete), confirm before a trace run or Clear Trace replaces edited parts, stats strip counts. Changes from the Queue: the panel hides the background-cycle button while open (they overlapped at 360 px). Worked? Yes, 0 JS errors; 45/45 new checks; 4B, P19, P21, P22, P15, 1B, 2 pass. Hit tests stay under 15 ms on 205k points. The Stage 3, 1A and 4A checks that expect a Load-tab drag to pan or placeholder text still fail by design.

### 17. Stage 5B — Fine Edit: context bar, palette, eyedropper, transform, part actions
`index.html`: `syncCtx()` / `ctxBuild()` (bar with Color, Style, Transform, Actions panes; replaces the sheet while a shape is selected), `setPartColor()` / `setPartOn()` / `setPartMatch()` (Fill OFF + Stroke OFF refused), `liveEdit()` / `commitLive()` (sliders, one undo step per drag), `flipPart()` / `scalePart()` / pinch (`pinchStart/Move/End`), `buildPalette()` / `addRecent()` (12), `sampleImage()` (source pixel), `renamePart()` / `duplicatePart()` / `deletePart()` (shared with the long-press menu), `openGmenu()`; snapshot fields `palette`, part `match`. Worked? Yes, 0 JS errors; 5B 63/63, 5A 44/45 (the stale "Eyedropper disabled" check). *(Added by Claude: tabbed bar; Settings strip button hides on phones under 700 px tall while the bar is up; picking a color switches that fill/stroke on; stroke width saved in half steps.)*

### 18. Stage 5C — Fine Edit: Point Edit and Simplify Path
`index.html`: `pe` (point mode: per-ring state 0 / selected / removed, keyed to the identity of `p.rings` so edits and undo never leave a stale index), `peTap()` / `peRectApply()` / `peApplyTool()` / `peBulk()` / `peDelete()` (ring under 3 points dropped, empty part asks first), `drawPe()` (dots, 6000 cap), point pane in the context bar, `simplifyRing()` / `simplifyRings()` / `openSimp()` / `simpClose()` (live preview, one undo step). Worked? Yes, 0 JS errors; 5C 47/47. *(Added by Claude: default angle 5.0; Select re-includes a removed point; one-finger drag draws the rectangle in point mode, two fingers still zoom; no double-tap view reset in point mode.)* Note: real traces are already polygons, so on the hunter Simplify cuts only about 4% at 5 deg and 23% at 45 deg.
