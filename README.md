# VectorTrace
App to Trace images to Vectors

## Build Queue

### Stage 7C1: JONV export (lean vector file)
**Status:** Not yet authorized. **Target version:** v0.26. Spec: Sec 10 (JONV, opcode table, coordinate encoding, v1.7 smooth nodes), Sec 9 Zone 2. 7C2 (JONP) follows.
**Why first:** JONV is the file the game engine reads, and writing it needs only the model we already export for SVG. A scratch decoder in the test proves the format before JONP builds on the same pieces.
- **Button:** **Export JONV** under Export PNG in the Export zone. Same disabled rule and hint as SVG. Filename `VectorTrace-YYYYMMDD-HHMM.jonv`, status line "name, size, N parts". Download through the existing helper (Blob of bytes).
- **Encoder (`buildJonv()`), reusable by JONP:** a small byte writer (`u8`, `i16`, `str`) and one function per record. Header: `JONV`, version byte, canvasW, canvasH (Int16), refPointA and refPointB (2 x Int16 + null-terminated name), then draw codes, then `0xFF`. Coordinates are x10, rounded, Int16 (frame coordinates, origin at the frame center, same as SVG). A coordinate outside -3276.8 to 3276.7 is clamped and the status line says "N points clamped".
- **Draw codes:** per group `beginGroup(name)` ... `endGroup`; per visible part in model order: `setFillColor` / `setStrokeColor` (3 bytes), `setLineWidth` (1 byte, rounded, 0-255), `setOpacity` (0-255), `setFillOff` / `setStrokeOff` when off; then `beginPath`, per ring `moveTo` or `moveToSmooth`, `lineTo` or `smoothTo` for each node, `closePath` unless the ring is open, then `fill` and/or `stroke`. Open rings never get `fill` or `closePath`. Smooth nodes read through `ring.k`; the version byte is 1, and 2 only when a file has a smooth node (spec v1.7).
- **Reference points and axis:** `refPointA` / `refPointB` in the header always (default positions when never moved, as in SVG). `setMirrorAxis(x1,y1,x2,y2)` only when symmetry is on, written once before the first group. *(Added by Claude: parts are written as real shapes, with no `mirrorModeOn` / `mirrorModeOff`, because the model stores a mirrored part as its own part today; the opcodes stay unused until a part has a mirror flag. Change before authorizing if wanted.)*
- **Skipped on purpose:** `fillRect`, `strokeRect`, `ellipse`, `drawText` (no part uses them; ellipses and rectangles are polygons).
- **Check list:** a scratch decoder (test file only, never committed) reads the bytes back and re-draws; decoder output equals the model (node counts, colors, kinds, open flags); render of the decoded file matches the Output preview (pixel diff, as in 7A); open Line and mixed open/closed part; smooth ring writes version 2 and a corner-only project writes version 1; opacity and stroke width round trip; hidden part skipped; names with non-ASCII characters (UTF-8, length byte) and a name over 255 bytes is cut; clamp case; empty project disabled; hunter curve trace size (expect well under the 398 KB SVG) and under 2 s; layouts 390x844 and 360x640; 7A, 7B, C1 to C3 and Remove background checks still pass; 0 JS errors.
- **Risk:** the byte writer is new code every later format leans on; the scratch decoder is the guard.

### Stage 7C2: JONP project file (Save Project / Load Project)
**Status:** Not yet authorized. **Target version:** v0.27. Spec: Sec 10 (JONP), Sec 9 Zone 1. Needs 7C1's byte writer.
**Why:** a file you can keep, send and reopen, separate from the in-app snapshots. This is the "continue later" half of the Output tab.
- **Zone 1:** Save Project and Load Project buttons under the existing Save now, in the "Save" zone, visually distinct from Export (the existing label and divider). Save Project asks **Include source image?** (Yes / No, default Yes) and writes `VectorTrace-YYYYMMDD-HHMM.jonp`. Load Project opens the file picker, confirms before replacing the open project when it has unsaved changes, then resumes exactly like a snapshot resume.
- **Contents:** everything the snapshot holds today, in the Sec 10 layout: canvas size, palette, group names, reference points, image flag and image, app state (view, rotation, flips, image offset and scale, Remove background settings), color entries and taps, trace settings and result, parts with all properties, symmetry axis. Strings are null terminated; the part records reuse the JONV draw-code writer so shapes are written once.
- **How the file is read:** only files this version wrote. Load checks the `JONP` header and the version byte; anything else shows "That is not a VectorTrace project file" and changes nothing. No migration code for older files (nothing has shipped).
- **Source image:** stored as the original file bytes (Sec 10 says base64; raw bytes are smaller, so I would store raw and call it out in the spec). *(Added by Claude: raw bytes, not base64, about 25% smaller. Change before authorizing if wanted.)* No image: the project loads with a placeholder and the Load tab asks for the image to be re-added.
- **Check list:** save then load equals the model (parts, curves with kinds, groups, colors, trace layers, reference points, axis, view, Remove background); with and without image; file size with the hunter; Cancel on the replace prompt changes nothing; a wrong file shows the message and changes nothing; Load while a project is open and dirty; undo history cleared after load; snapshots and autosave unaffected; layouts; all earlier checks pass; 0 JS errors.
- **Risk:** the biggest format so far. A field missed in the writer means that field resets on load; the round-trip equality check is the guard.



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
- [ ] Wrapping (later): downloads from a Capacitor WebView need the Filesystem and Share plugins; a plain Blob link only works in Chrome and a TWA. Decide when the app is wrapped; applies to every export in Stage 7.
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
- [x] Background removal by border flood fill (not in the spec; idea from a VTracer-based workflow). Flood-fill near-white pixels connected to the image border and drop only those, so interior whites (teeth, cut-outs) survive; a global white threshold would punch holes. Today flood fill exists only for color sampling, nothing removes a background. Simpler alternative seen in Boxy SVG: an "Ignore white" checkbox that skips all white; easy, but it punches holes in interior whites, so border flood fill stays the real answer. Open choices: Load tab or Auto Trace tab, tolerance control, whether the removed area is excluded from the trace or made transparent. Reference values from the Muse script: "near-white" = R, G and B all above 242; 4-connected flood (up, down, left, right) seeded from every border pixel; then crop to the foreground bounding box plus 12 px padding.
- [x] Edge erosion against JPEG halo (not in the spec; same source). Shave 1-2 px off the edge of the foreground mask before tracing so the pale fringe where the art met the white background is not traced as a speckled outline. Pairs with the item above. Reference method from the Muse script: scale 2x, erode the alpha edge with a 5x5 minimum filter (about 1 px at original size), scale back. Needs a real alpha/mask stage in our trace pipeline first.
- [ ] Size tip: trace at about 2x the largest size the art will be shown, not at the source size (the 256 px icon above is 6x smaller than the detailed one with no visible loss at dice sizes). Size comparison on one image at 128 px and 64 px, white and dark faces: source-size trace 175 KB; traced at 256 px wide with default clustering 67 KB (nearly identical at dice sizes); 256 px with looser clustering 30 KB (slightly flatter shading at 128 px, indistinguishable at 64 px). So the resize does most of the saving and loosening the clustering is an optional second step. Our canvas size is already independent of the image size, so this is mostly guidance: a short hint near the canvas size fields on the Load tab, or a README note. To confirm first: whether the trace samples at exactly the canvas size or higher (4 MP cap in `getRaster()`). Better version, from Boxy SVG's Vectorize panel: a "Working size" setting on Auto Trace (Boxy defaults to 512) that resizes the image for tracing only, independent of the canvas, so a large canvas can still trace small and fast with a small file. Would need its own build and a check of how the trace raster is chosen today.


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
- [ ] Curve fitting (not in the spec; see P24 and the Needs Decision note on Simplify Path). Idea, modeled on how VTracer works: remove pixel staircases, detect corners by a turn threshold, fit cubic Beziers over the smooth runs between corners, splice neighbors that fit together, so a circle becomes a handful of curve segments instead of hundreds of points. Needs: parts that can hold curve segments (today rings are polygons only), drawing and hit-testing for curves, point edit on curve nodes, and a decision on how Output (Stage 7) exports curves. Controls to decide: corner threshold, segment length, splice angle. Not designed yet. Tuning reference from a VTracer run that worked well on a detailed illustration: color precision 7, layer difference 10, speckle filter 3, length threshold 4 (finer shading kept, bigger file); a lighter icon version used 5 / 20 / 8; color precision 3-4 merged dark hair into a blue dress and lost legs, so there is a floor per image. Lighter setting from the same source (icon at 256 px wide): color precision 4, layer difference 32 took one trace from 175 KB to 30 KB (9.7 KB gzipped), still fine at 64 px. Full settings of the 30 KB icon run: speckle filter 6, color precision 4, layer difference 32, length threshold 8, path precision 1 decimal, then a multipass SVG optimizer at 1 decimal. The detailed run (speckle 3, color precision 7, layer difference 10, length threshold 4, 2 decimals) came out near 1.5 MB with about 5,700 paths, so a max-detail trace gets very large. Boxy SVG's Vectorize panel (looks like ImageTracer.js: its settings are line threshold, curve threshold, path omit, enhance right-angle corners) is a better model than a VTracer WASM build for our rules: it is small plain JavaScript with a permissive license, so the method can be ported into the single file. Its line and curve thresholds set how closely a ring is fitted with straight lines and quadratic curves; path omit drops tiny paths (like our minimum region); a right-angle corner option keeps square corners sharp, which would help board-game art, tiles and pixel-style images (candidate toggle). Its color sampling modes do not apply, since we pick colors by tapping. Verify the license and the exact method before porting. VTracer mode used: stacked layers, spline, corner threshold 60, splice threshold 45, max iterations 10. Compare against our Colors count, Lines and minRegion defaults when tuning.
  - **Measured on the hunter (scratch test, 424x632, nothing built):** the current trace is 24,300 points (median ring 7 points; distance-based simplify at 1 px saves under 1%). Fitting curves to those existing polygons saves only 0-16%. Fitting from the raw pixel outline (107,586 points) with no smoothing is worse than today. What works: raw outline > find corners (turn of 55 degrees or more over about 3 px) > pin corners > smooth between them (about 5 points) > Schneider cubic fit at 1.2 px. Result: 11,757 nodes, 48% of today's points, and a clearly smoother look (side-by-side picture shown in chat). **That 48% only holds with auto-handle nodes**: a node stores one point and its handles are worked out, as in Jon's decision. If every cubic stores two handles it is 36,805 numbers, 151% of today. **Decision (Jon): auto-handle nodes.** Needs a JONV spec revision (node kinds: corner and smooth, curve segments), plus app work for curves in Point Edit, flip, scale, mirror, hit-testing, Simplify and every exporter.
  - **Known weak spots:** the smoothing rounds tiny features into ovals (needs a minimum-size rule or lower smoothing); corner angle and window need tuning on more than one image; closed rings with no corner get an arbitrary seam.
  - **Code sources checked:** ImageTracer.js (Unlicense, public domain) and `fit-curve` (MIT, Schneider's algorithm) are safe to learn from or port; Potrace is GPL, avoid. Plan is our own roughly 200 lines of plain JS: corner finder, corner-pinned smoother, port of the Schneider fit.

### Stage 6 — Fine Edit Drawing
- [x] Polygon tool: tap points, tap near first to close (Sec 8)
- [x] Rectangle tool: two corners, live preview (Sec 8)
- [x] Ellipse tool: center, width radius, height radius (Sec 8)
- [x] Line tool: two points, open path (Sec 8)
- [x] Auto-commit shapes; each point and each completion is one undo step (Sec 8)
- [x] Symmetry toggle: visible, draggable centerline, snap indicator, number input for position, live mirrored half (Sec 8)
- [ ] Symmetry angle mode (deferred): a number box 0-180 degrees in Settings for a non-orthogonal centerline (Sec 8, line 381). Does not change the file format.
- [x] Two named reference points: default Point A / Point B, renamable, visibility toggle, draggable, saved in project (Sec 8). Export is a Stage 7 item.

### Stage 7 — Output and File Formats
- [ ] Exporters must read curves through `nodesToSegments()` (nodes with kind 0 corner / 1 smooth, `ring.k`); JONV writes smooth nodes with opcodes 0x18 / 0x19 and raises the version byte to 2 only when a file has one (spec v1.7). SVG: emit cubic `C` segments from the same utility. Added with the Curves builds.
- [x] Preview: vector only, background toggle black/white/checker (Sec 9) (7A)
- [ ] Zone 1: Save Project / Load Project (JONP), visually distinct (Sec 9)
- [x] Zone 2: SVG export (Sec 9) (7A)
- [x] SVG export options (7A) (not in the spec; from the VTracer workflow): coordinates rounded to 1 decimal by default (matches the JONV Int16 x10 precision; 2 decimals as the finer choice); optional square viewBox for icons and die faces, made by shifting the viewBox origin (x0 = -(side - width) / 2, y0 = -(side - height) / 2) so no path data is touched.
- [x] Zone 2: PNG export with resolution chooser (1x-4x, custom width, live output size, Confirm) (Sec 9)
- [ ] Zone 2: JONV export (Sec 9)
- [ ] JONP encoder/decoder with optional image flag (Sec 10)
- [ ] JONV encoder/decoder (Sec 10)
- [ ] Int16 ×10 coordinate encoding, 3-byte RGB colors (Sec 10)
- [ ] Full opcode table 0x01-0x17 and 0xFF (Sec 10)
- [ ] State-based opcode behavior; mirror stored once with setMirrorAxis, decoder reflects at runtime (Sec 10)
- [ ] Reference points (name, position, visibility) and the symmetry axis go into every export that carries project data (Sec 8, Sec 10; both are already saved in the snapshot as `refs` and `sym`).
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

_Entries before #18 are in `BUILD_LOG_ARCHIVE.md`._



### 25. Curves C2 — curve fitter and Auto Trace controls (v0.21)
`index.html`: `curveRing()` / `selectNodes()` / `segErr()` / `segSamples()` inside `traceCore()` (corner finder by turn angle, pinned corners, light smoothing between them, farthest-point node insertion against the Catmull-Rom curve; runs in the trace worker), `lines.curves / curveSmooth / cornerAngle` with a Curves switch and two sliders on the Lines tab, `drawTrace()` uses `ringToPath()`, `traceSig()` adds a curve part only when on, trace save and restore carry `k`. Rings under 4x Min region stay straight. Hunter, default sliders: 16,608 nodes = 68% of 24,300 (53-55% only at smoothness 100 with corner angle 80); mean 0.8 px, 95% within 2 px of the raw outline; 0.33 s. Curves off = identical to before. Worked? Yes, 0 JS errors.

### 26. Curves C3 — curve editing in Point Edit (v0.22)
`index.html`: Point Edit gets **Move** (drag moves the selected points, one undo step, 8 px dead zone, second finger cancels), **Add Node** (tap on the outline inserts and selects a node; smooth only if both neighbours are), **Smooth** / **Corner** (set the kind of selected points, selection kept). `peSetKind()`, `peAddNode()`, `peMvBegin/Move/End()`, `normK()`; Delete and Simplify carry node kinds; `drawPe()` draws smooth nodes round, corners square. Point Edit had no dragging before, so Move is new. Not done: mirror of a smooth shape (no mirror-existing-part yet; drawn shapes are corners). Worked? Yes, 0 JS errors.

### 27. Stage 7A — Output preview and SVG export (v0.23)
`index.html`: `drawParts(preview)` (no editing overlays), Output tab draws the parts only, clipped to the frame, no source image; `buildSvg()` / `svgRingsD()` / `svgNum()` / `xmlEsc()` (one `<g>` per group, one `<path>` per part, `L` and `C` from `nodesToSegments()`, open rings without `Z` or fill, hidden `vt-reference` group with reference points and the axis), `exportParts()`, `downloadText()`, Export zone on the Output tab (Export SVG, Decimals 1 / 2, Square viewBox). Hunter curve trace: 398 KB, 16 paths; renders within 0.12 mean difference of the preview. Not done: Open-path guard in `afterModel`, reference points in PNG, JONP, JONV (later 7 items). Worked? Yes, 0 JS errors.

### 28. Load tab: Remove background and Edge trim (v0.24)
`index.html`: `bgRem`, `bgApply()` (border flood, Edge trim growth, alpha 0 in `getRaster()`), `bgAutoColor()`, `bgTint()`, `bgPickTap()`, Load tab controls (switch, Tolerance, Edge trim, swatch, Pick background, Auto), snapshot field `bg`, `bg` part in `traceSig()`, tint in `render()`. 4 MP mask builds under 300 ms. Worked? Yes, 0 JS errors.

### 29. Stage 7B — PNG export with resolution chooser (v0.25)
`index.html`: Export PNG button and chooser panel (1x-4x, custom width, live output size, Transparent / White), `pngDims()`, `pngBlob()` (draws the `buildSvg()` text into an offscreen canvas), 16 MP cap. Hunter at 4x in under 3 s; matches the Output preview. Worked? Yes, 0 JS errors.
