# VectorTrace
App to Trace images to Vectors

## Build Queue

### Simplify Path: distance mode (Ramer-Douglas-Peucker)
**Status:** Not yet authorized. **Target version:** v0.46. Source: the Needs Decision note "Simplify Path barely reduces points on real traces" (the distance-based option). Builds on `simplifyRing`, `simplifyRings`, `openSimp`, `simpPreview`, `simpClose` (Stage 5C) and `createSegmented`. The Angle rule stays exactly as it is.
**Why:** the angle rule measures the turn at each point, and a traced outline turns a little at every point, so it removes about 0.1% at 5 degrees. A distance rule asks a better question: does the outline move by more than N px if this point goes? That is what Ramer-Douglas-Peucker does, and it is the standard way to cut points without changing the look.
**What exists already (so the gain is honest):** the trace itself already runs a Douglas-Peucker pass (`simplify()` in the worker, 0.25 to 4 px, set by Point density and Smoothing), and with Curves on, Point density is not used. So this helps most on: curve-mode traces, shapes you drew or edited, mirrored and fitted shapes, and any part you want thinner than the trace made it, one part at a time with a preview.
- **Mode switch:** the Simplify panel gets a two-option switch at the top, **Distance** and **Angle**. Angle is today's slider, unchanged. *(Added by Claude. Change before authorizing if wanted.)*
- **Default mode:** Distance, because the angle mode does almost nothing on real traces. The chosen mode is remembered while the app is open, not saved. *(Added by Claude. Change before authorizing if wanted.)*
- **Distance slider:** "Distance (px)", 0.1 to 20, step 0.1, default 1.0, with the usual paired number box. Units are canvas (frame) pixels, so it does not change with zoom. 1 px is the usual starting point for icons and logos. *(Added by Claude. Change before authorizing if wanted.)*
- **Algorithm:** Douglas-Peucker per ring. A closed ring is split at the point farthest from point 0 and each chain is handled on its own; an open path keeps both ends. Every dropped point is within the distance of the new outline, so the result never strays more than the slider value. Sharp corners survive on their own because they are the farthest points.
- **Selected points only:** same rule as today. With points selected in Point Edit, unselected points are fixed anchors and only the runs between them are simplified.
- **Limits:** a closed ring never goes under 3 points and an open path never under 2 (the ring is left as it was, same as Angle mode). Smooth-node rings keep their node kinds with their points, as Angle mode does; the curve can shift a little because the handles are recalculated from the remaining nodes.
- **Live preview, Confirm, Cancel, one undo step "Simplify path":** as today, including the "N to M points" line.
- **Not in this build:** a check that the shorter outline does not cross itself or another ring (the trace pass has one; with distance under about 2 px the risk is very small, and Cancel and Undo are there), Visvalingam, a "best fit" auto distance, and any change to the trace-time simplify or its sliders.
- **Spec:** Sec 8 ("Simplify Path button, slider 0.1 to 45 degrees") gets a line for the Distance mode when built (spec v2.0). The Needs Decision note on Simplify Path is closed.
- **Check list:** hunter trace, one big part: point counts at 0.5, 1, 2, 5 px, printed next to the Angle result at 5 and 45 degrees; every original point lies within the slider distance of the simplified outline (measured, worst error at or under the setting); a square and a star keep all their corners at 1 px; a 2,000-point circle drops to far fewer points and still looks round at 1 px (screenshot before and after); open path keeps both ends; hole ring simplifies without dropping under 3 points; selected-only leaves unselected points untouched (same coordinates); smooth-node kinds follow their points; switching mode resets the preview to the new mode cleanly; Angle mode gives exactly the same point counts as v0.45 on the same part; Cancel and Undo restore rings exactly; a 10,000-point ring previews in under 150 ms per slider step; layout at 390x844 and 360x640 with the switch and slider (40 px targets); earlier checks pass; 0 JS errors.
- **Risk:** low to medium. It is new math on live shapes, but it only runs on Confirm-able preview and is one undo step. The real risks are a self-crossing outline on very thin shapes at a large distance, and the smooth-node shift above. Defaults (1 px) keep both small.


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
- [x] Slot contents: project data, colors with names, timestamp, ~120×80 base64 thumbnail (Sec 5)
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
- [x] Skin tones option for Auto Pick (P23 option B) (v0.31; default 0, see Build Log 35): a "Skin tones" count (default 2) reserves centers from pixels in a skin-hue range before the rest are picked. Tan coats and brown leather fall in the same range, so decide after P23 option A is tested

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
- [x] Symmetry angle mode: dropped. Straighten to A and B (v0.42) turns the image instead, and the spec's free-angle line was removed in v1.8.
- [x] Two named reference points: default Point A / Point B, renamable, visibility toggle, draggable, saved in project (Sec 8). Export is a Stage 7 item.

### Stage 7 — Output and File Formats
- [ ] Exporters must read curves through `nodesToSegments()` (nodes with kind 0 corner / 1 smooth, `ring.k`); JONV writes smooth nodes with opcodes 0x18 / 0x19 and raises the version byte to 2 only when a file has one (spec v1.7). SVG: emit cubic `C` segments from the same utility. Added with the Curves builds.
- [x] Preview: vector only, background toggle black/white/checker (Sec 9) (7A)
- [x] Zone 1: Save Project / Load Project (JONP), visually distinct (Sec 9) (7C2)
- [x] Zone 2: SVG export (Sec 9) (7A)
- [x] SVG export options (7A) (not in the spec; from the VTracer workflow): coordinates rounded to 1 decimal by default (matches the JONV Int16 x10 precision; 2 decimals as the finer choice); optional square viewBox for icons and die faces, made by shifting the viewBox origin (x0 = -(side - width) / 2, y0 = -(side - height) / 2) so no path data is touched.
- [x] Zone 2: PNG export with resolution chooser (1x-4x, custom width, live output size, Confirm) (Sec 9)
- [x] Zone 2: JONV export (Sec 9) (7C1)
- [x] JONP encoder/decoder with optional image flag (Sec 10) (7C2; body layout differs from Sec 10, see Needs Decision)
- [x] JONV encoder (Sec 10) (7C1; the decoder is a scratch test only)
- [x] Int16 ×10 coordinate encoding, 3-byte RGB colors (Sec 10) (7C1)
- [ ] Full opcode table 0x01-0x17 and 0xFF (Sec 10)
- [ ] State-based opcode behavior; mirror stored once with setMirrorAxis, decoder reflects at runtime (Sec 10)
- [ ] Reference points (name, position, visibility) and the symmetry axis go into every export that carries project data (Sec 8, Sec 10; both are already saved in the snapshot as `refs` and `sym`).
- [ ] Open paths (Line, from 6A): SVG, PNG, JONV and JONP skip the closing segment and the fill for any ring with `open`; check each exporter with a Line and a mixed open/closed part.
- [x] Open-path guard (v0.29): force fill off on any part whose rings are all open, in `afterModel` / `restoreParts`, so a missed code path can never show a fill. Plus a scratch regression test that runs every operation on an open part. (Overrides a deliberate filled arc; needs an explicit exception if that is ever wanted.)

### Needs Decision (logged inconsistencies, not fixed)
- [ ] JONV per-file coordinate scale (user-approved earlier) is not built: coordinates clamp at plus or minus 3276.7 and the Output tab reports the count; canvases wider than about 6,550 px are affected. Spec v1.8 documents the clamp. Build the scale later if big canvases matter (JONV version byte 3).
- [x] JONP body: hybrid built in 7C3 (shapes, palette, reference points and groups as binary; settings and trace data as JSON plus one array block). Float32 coordinates, version byte 2. Spec Sec 10 updated to match in v1.8.
- [x] JONV canvas size is a plain Int16 (not x10) as of 7C2; Sec 10 says "Int16, canvas width", so no spec change needed, but the 7C1 build wrote it x10 (v0.26, never shipped).
- [x] Doc has no Section 11 (numbering jumps 10 to 12). Resolved in spec v1.8: a reserved Section 11 line keeps every reference valid.
- [x] Header says v1.6; Sec 16 says locked as of v1.5. Resolved in spec v1.8.
- [x] Symmetry: Sec 8 allowed a specific non-orthogonal angle; Sec 13 says no free-angle mode. Resolved in spec v1.8: the Sec 8 line is gone; Straighten to A and B covers the skewed-image need.
- [x] Sec 2 points to Sec 14 for settings; settings are Sec 13. Fixed in spec v1.8.
- [x] Reference-points "included in all export formats" line appeared twice in Sec 8. Fixed in spec v1.8.
- [x] Int16 ×10 caps coordinates at ±3276.7; "Match Image" on a large photo (e.g. 4000 px) would overflow. Resolved by user: store a per-file scale in the header; the encoder picks the largest scale (up to x10) that fits the biggest coordinate and the decoder divides by it. Sec 10 and the Stage 7 spec need updating when that stage is queued
- [ ] Stage 1 item "Visual design defined" now overlaps Stage 0
- [x] Theme setting is not in the source doc's Sec 13. Sec 13 now lists the two themes with light and dark modes (spec v1.8).
- [x] Touch target 40/44px vs Sec 4 tap tolerance 12-15 px. Sec 4 now says the 12 to 15 px radius is for canvas elements and controls are 40 px with a 44 px tap area (spec v1.8).
- [ ] Sage layer names can truncate at 360px wide ("Horizo…" for "Horizon line"); row has little room at that width (seen in Stage 0 mockup)
- [x] Tab bar position: spec Sec 2 says tabs "across the top"; the approved Stage 0 mockup showed them at the bottom. Resolved by user: tabs on top (built in 1A)
- [ ] Sec 13 puts custom canvas-background presets inside the project file, but there are no projects until Stage 2 (JONP in Stage 7). Queue 1B keeps them in localStorage for now
- [x] Sec 12 shows the resume screen only on app open: Settings > Projects now saves and shows it, with Back to project and a true empty New Project (v0.30).
- [x] Sec 5 says "rolling 10 slots" without saying per what. Resolved by user: 10 rolling slots per project; resume screen is one card per project, tap opens its snapshot list, no project cap
- [x] Sec 13 leaves defaults open for canvas background, symmetry mode and stroke-width range, and says app theme default is "TBD when visual design is defined"; Queue 1B proposes values. Resolved: built in 1B with the proposed values (user authorized the build)
- [x] Stats strip now counts Fine Edit parts and their points (Stage 5A). It still shows `[0 layers]` before the first trace, and the Auto Trace tab never shows the trace's own counts.
- [x] Symmetry angle: Sec 8 allows a specific angle, Sec 13 says no free-angle mode. Decided: 6B follows Sec 13 (Vertical / Horizontal / Horizontal-Vertical). The angle mode is deferred (see the Stage 6 Planner item); the .jon `setMirrorAxis` already stores two points, so no file change is needed later.
- [ ] Minimum region size tops out at 500 px (my 4B choice). On a large canvas that is a small area; raise the limit or scale it with the canvas?
- [ ] The 4B trace shows only on the Trace sub-tab. A way to see the image with and without the layers is in no spec line (see P16 in PROPOSALS).
- [ ] Simplify Path barely reduces points on real traces (found in 5C). A traced outline is already a polygon with large turns at every point, so the angle rule removes about 0.1% on the hunter at 5° and about 23% at 45°; it only shines on dense runs like circles. Find the most efficient fix: a distance-based rule (drop a point if the outline moves less than N px), curve fitting (see P24 in PROPOSALS), or both. Not fixed; decide before changing.

## Build Log

_Entries before #18 are in `BUILD_LOG_ARCHIVE.md`._

























### 47. Nudge arrows for the reference points (v0.43)
`index.html`: in the Reference points panel, a point chooser (shows your own names), four 40 px arrows (`nudgeRef()`, `nudgeSync()`), a position readout; 1 canvas px per tap, direction always as seen on screen; taps on one point within 2 s are one undo step; dragging a point chooses it. Checked at rotation 0, 90, and 17 plus Flip H; marker moves 1 px at 1x and 4 px at 4x. Worked? Yes, 0 JS errors.

### 48. Spec cleanup, v1.7 to v1.8 (docs only)
`VectorTrace_ProjectDefinition.md`: header and Sec 16; Sec 2 pointer to Sec 13; reference points (nudge, Straighten), symmetry (snap, Mirror across axis, free-angle line removed); Sec 10 Concept, JONP structure rewritten to the built version 2 layout, JONV notes, coordinate clamp documented; theme in Sec 13; tap tolerance in Sec 4; reserved Sec 11. Needs Decision list updated, Symmetry angle mode closed. No app code changed (stays v0.43). Worked? Yes, spec checked against the code.

### 49. P20: points per layer, Merge down (v0.44)
`index.html`: `partRow` and `renderLayers` (second line "N pts" per row, "N · X pts" per group header), `partBelow`, `mergeOk`, `mergeSync`, `mergeDown`, button `#ctx-merge` in the Actions pane. Counts add up to the stats total; Merge down removes the part, selects the one below, one undo step; disabled for bottom, locked, drawn parts. Fits at 390 and 360 px. Worked? Yes, 0 JS errors.

### 50. P36: drag handles on the selected shape (v0.45)
`index.html`: `hdOn`, `hdList`, `drawHandles`, `hdBegin/hdMove/hdEnd/hdCancel`, hooks in `onTouchStart/Move/End` and `drawParts`. Corners scale uniformly about the opposite corner, edges stretch one axis; 40 px grab area; small shapes get 4 outward corners; zero-size axes get no handle; clamp 0.02 to 50; one undo step "Resize part"; a handle drag never pans; a second finger cancels it; tap on a handle is consumed. Worked? Yes, 0 JS errors.

### 51. Single-file rule lifted (docs only)
`CLAUDE.md` Target environment and spec Sec 1 Tech Stack (spec v1.9): separate HTML, CSS and JS files are allowed; offline, no CDN and no frameworks still apply. The app stays one file for now. No app code changed (v0.45). Worked? Yes, text checked.
