# VectorTrace
App to Trace images to Vectors

## Build Queue

### Load tab: Remove background and Edge trim
**Status:** Not yet authorized. **Target version:** v0.19.
**Why:** the trace never matches pixels with alpha under 128, so a mask that sets alpha to 0 in `getRaster()` keeps the background out of Auto Pick, tap sampling and every trace with no other changes. Interior whites (teeth, wing cut-outs) are kept because only background connected to the frame edge is removed. Source: the VTracer workflow notes in the Planner (Stage 4).
- **Remove background** switch on the Load tab, next to rotate, flip and scale. **Off by default.** Below it, only while on: a **Tolerance** slider with a number box (same 0-100 scale and matcher as color sampling), a **Edge trim** slider with a number box (0-5 px, default 1), a background swatch with its hex, a **Pick background** button and an **Auto** button.
- **The flood:** starts from every pixel on the frame border and spreads (4-connected) through pixels that are transparent (alpha under 128, i.e. outside the image) or match the background color within Tolerance. Everything it reaches becomes alpha 0 in the raster. Interior pixels it cannot reach stay. Uses the existing `makeMatcher()` with the background color as the seed. *(Added by Claude: passing through transparent pixels, so an inset image still works. Change before authorizing if wanted.)*
- **Auto color:** the most common color (5 bits per channel) among opaque pixels that touch the frame edge or a transparent pixel, i.e. the image's outer rim. If the winner covers under 30% of the rim, the swatch shows it anyway and the hint says "Pick the background". *(Added by Claude.)*
- **Pick background:** the button arms one tap on the image; the tap sets the color from the source pixel (same sampling as the eyedropper) and turns Auto off. **Auto** goes back to the detected color. Escape or tapping the button again cancels. Pick mode and Remove background are separate from the color-sampling taps on Auto Trace.
- **Edge trim (option B, chosen):** after the flood, grow the removed area up to N px (N = Edge trim) into pixels that are next to a removed pixel and within a looser tolerance of the background color (Tolerance + 25 points, capped at 100), so only pale fringe pixels go and dark outlines are not thinned. N = 0 does nothing. *(Added by Claude: the +25 looseness; one fixed value, no second slider.)*
- **Preview:** removed pixels are tinted (semi-transparent pink) on the Load and Auto Trace tabs, so you can see what the trace will skip. During an image slide, pinch or slider drag the tint is hidden and redrawn when the gesture ends. Not shown on Fine Edit or Output. Tapping a removed pixel in color sampling already says "That pixel is transparent."
- **Saved and traced:** snapshot field `bg` ({ on, auto, color, tol, trim }); old snapshots load with it off. `traceSig()` adds a `bg:` part only when on, so old traces stay current and a change shows "Out of date". Raster cache key includes the settings; the mask is computed once per change, not per frame. One undo step per switch, per slider drag, per pick and per Auto.
- **Check list:** switch off = raster identical to today (compare bytes on zones.png); white-background test image: border white removed, interior white kept; inset image (frame wider than the image) still removes the border area; tolerance low/high; auto color on a white rim, on a colored rim, on a mixed rim (hint shows); pick overrides and Auto restores; Edge trim 0 vs 3 on a JPEG-style fringe (pale ring gone, dark outline pixel count unchanged); trace with removal on: no background part, interior white traced; Auto Pick skips the background; Out of date appears and clears; save and resume; undo each control; tint visible and hidden during a drag; 4 MP raster mask under 300 ms; layouts 390x844 and 360x640 (Load panel still scrolls, controls 44 px); old checks (P22, scale, 4B, P19, P21, 5A to 6B, trace stack) pass except known stale ones; 0 JS errors.
- **Risk:** the mask changes the raster every trace reads, so a bug here affects all tracing; the switch-off byte comparison and the trace stack are the guard.

### Curves (3 stages): auto-handle nodes, curve fitting, curve editing
**Status:** Not yet authorized. **Target versions:** C1 v0.20, C2 v0.21, C3 v0.22 (after the Remove background build, v0.19). Source: Planner Stage 5 "Curve fitting" (hunter test: 48% of today's points with auto-handle nodes, much smoother look). Stage 7 exporters build on these.
**Decision (Jon):** auto-handle nodes. A node stores one point and a kind; handles are worked out, never stored.
**Open risk to settle in C2 first:** the hunter picture used Schneider's own handles. Auto handles are a different curve, so the shape and the 48% must be re-measured with auto handles before the fitter is built on them. If it drifts, the fitter picks nodes directly against the auto-handle curve (more nodes, same method). *(Added by Claude.)*

#### C1: Node model and curve drawing (v0.20)
- **Spec first:** revise `VectorTrace_ProjectDefinition.md` (v1.7): JONV gets a node-kind flag per point (corner or smooth) and an opcode for "smooth path through these nodes". Old files still load; no kind flag = corner. Written and approved before code.
- **Model:** a ring point gets `k` ('c' corner, default; 's' smooth). Open and closed rings both supported. Snapshots save `k`; old snapshots load as all corners, so nothing changes visually.
- **One shared utility** `nodesToSegments(ring)`: returns line or cubic segments from the nodes. Handle rule: Catmull-Rom, handle = (next - previous) / 6 on a smooth node; corner nodes have no handle; a segment between corner and smooth uses the handle only on the smooth end. Drawing, hit-testing, flip, scale, mirror and later the exporters all call it. *(Added by Claude. Change before authorizing if wanted.)*
- **Drawing:** canvas draws segments from the utility (fill, stroke, selection outline). A ring with all corners draws exactly as today.
- **Check list:** all-corner ring pixel-identical to today (zones.png); smooth ring draws a curve; open smooth ring (Lines part); save and resume; undo; 4 MP not needed; old checks pass except known stale ones; 0 JS errors.

#### C2: Curve fitter and Auto Trace controls (v0.21)
- **Step 0:** re-measure the hunter with auto handles (see Open risk). Report before building the rest.
- **Fitter (plain JS, ours, ~200 lines):** raw outline > corner finder (turn of 55 degrees or more over about 3 px) > pin corners > smooth between corners (about 5 points) > node selection against the auto-handle curve, 1.2 px tolerance > nodes with kinds. Learn from ImageTracer.js (Unlicense) and `fit-curve` (MIT); write our own, no copied blocks. *(Added by Claude.)*
- **Rules:** tiny regions (under Min region) stay as corner polygons so specks do not turn into ovals; a closed ring with no corner starts its seam at the sharpest point; every node is within the tolerance of the raw outline.
- **Controls (Auto Trace > Lines):** a **Curves** switch (off = today's polygons, default **off** until you trust it), **Smoothness** slider with number box (0-100), **Corner angle** slider with number box (30-120 degrees, default 55). Folded into `traceSig()` only when Curves is on, so old traces stay current.
- **Worker:** the fit runs in the trace worker with the main-thread fallback, like the rest of the trace.
- **Check list:** hunter: node count at or under 55% of the polygon count, max deviation from the raw outline within 1.5 px (measured), side-by-side screenshot; circle test image: a handful of nodes; icon test image: corners stay sharp; Curves off = identical output to today; Out of date appears and clears; time on the hunter reported; old checks pass; 0 JS errors.

#### C3: Curve editing in Point Edit (v0.22)
- **Point Edit:** dragging a node re-derives its handles and its two neighbors' handles live. Per-node **Smooth / Corner** toggle in the context bar. Add node splits a segment at the tap and keeps the shape (new node smooth when both neighbors are smooth). Delete node keeps the neighbors' kinds.
- **Other tools:** drawn shapes (polygon, rect, line) create corner nodes as today; Ellipse keeps its ellipse opcode and is untouched. Flip, scale, rotate, symmetry mirror and snap work on nodes and the utility. Hit-testing uses the curve, not the straight lines between nodes.
- **Simplify Path:** on a curved ring it removes nodes the curve does not need (same tolerance meaning). Straight-line rings behave as today.
- **Check list:** drag, toggle, add, delete each with undo; hit-test on a curve bulge; flip and scale keep the curve; symmetry mirror of a smooth polygon is one smooth outline; Simplify on curved and straight rings; save and resume; layouts 390x844 and 360x640; old checks pass; 0 JS errors.

#### After the three
- Stage 7 exporters (SVG, PNG, JONP, JONV) read nodes through `nodesToSegments()`; the open-path and reference-point items stay there.
- Shape fitting (P24 circles and ellipses) stays a separate proposal.
- **Risk:** C1 changes how every ring draws and hit-tests, so the all-corner identical-pixels check is the guard; C2 is isolated behind the Curves switch (off by default).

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
- [ ] Background removal by border flood fill (not in the spec; idea from a VTracer-based workflow). Flood-fill near-white pixels connected to the image border and drop only those, so interior whites (teeth, cut-outs) survive; a global white threshold would punch holes. Today flood fill exists only for color sampling, nothing removes a background. Simpler alternative seen in Boxy SVG: an "Ignore white" checkbox that skips all white; easy, but it punches holes in interior whites, so border flood fill stays the real answer. Open choices: Load tab or Auto Trace tab, tolerance control, whether the removed area is excluded from the trace or made transparent. Reference values from the Muse script: "near-white" = R, G and B all above 242; 4-connected flood (up, down, left, right) seeded from every border pixel; then crop to the foreground bounding box plus 12 px padding.
- [ ] Edge erosion against JPEG halo (not in the spec; same source). Shave 1-2 px off the edge of the foreground mask before tracing so the pale fringe where the art met the white background is not traced as a speckled outline. Pairs with the item above. Reference method from the Muse script: scale 2x, erode the alpha edge with a 5x5 minimum filter (about 1 px at original size), scale back. Needs a real alpha/mask stage in our trace pipeline first.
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
- [ ] Preview: vector only, background toggle black/white/checker (Sec 9)
- [ ] Zone 1: Save Project / Load Project (JONP), visually distinct (Sec 9)
- [ ] Zone 2: SVG export (Sec 9)
- [ ] SVG export options (not in the spec; from the VTracer workflow): coordinates rounded to 1 decimal by default (matches the JONV Int16 x10 precision; 2 decimals as the finer choice); optional square viewBox for icons and die faces, made by shifting the viewBox origin (x0 = -(side - width) / 2, y0 = -(side - height) / 2) so no path data is touched.
- [ ] Zone 2: PNG export with resolution chooser (1x-4x, custom width, live output size, Confirm) (Sec 9)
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

### 18. Stage 5C — Fine Edit: Point Edit and Simplify Path
`index.html`: `pe` (point mode: per-ring state 0 / selected / removed, keyed to the identity of `p.rings` so edits and undo never leave a stale index), `peTap()` / `peRectApply()` / `peApplyTool()` / `peBulk()` / `peDelete()` (ring under 3 points dropped, empty part asks first), `drawPe()` (dots, 6000 cap), point pane in the context bar, `simplifyRing()` / `simplifyRings()` / `openSimp()` / `simpClose()` (live preview, one undo step). Worked? Yes, 0 JS errors; 5C 47/47. *(Added by Claude: default angle 5.0; Select re-includes a removed point; one-finger drag draws the rectangle in point mode, two fingers still zoom; no double-tap view reset in point mode.)* Note: real traces are already polygons, so on the hunter Simplify cuts only about 4% at 5 deg and 23% at 45 deg.

### 19. Load tab: image scale, independent of the canvas size
`index.html`: `imgScale` (with `zoomBoth`), used by `render()`, `getRaster()` (cache key too), `screenToImage()` / `imageToScreen()`, `clampImgOff()`, `traceSig()` (only when not 100%), snapshots (`imgScale`, old ones load at 100%); slider + number (`loadUi.scale`, one undo step per drag), `fitBtn` (Fit to canvas), Match Image resets it, Load-tab pinch in `onTouchMove()` scales the image unless "Zoom canvas with image" is checked. Worked? Yes, 0 JS errors; scale 32/32; 4B 52/52, P19 48/48, P21 24/24, 5C 47/47, trace 15/15; 5A, 5B and P22 fail only their old-behavior checks (Eyedropper/Simplify were "disabled"; Load pinch zooms the view; Load panel fits without scrolling). *(Added by Claude: the Load panel now scrolls at 360x640; Fit clamps at 1%.)*

### 20. App version on screen (v0.16)
`index.html`: `APP_VERSION` (the one place it is written), filled into every `[data-ver]`: splash top right, Projects screen top right, Settings header "Settings (v0.16)" in normal weight. Worked? Yes, 0 JS errors; checked at 360x640 and 390x844. Rule from now on: bump `APP_VERSION` by one every build (next: v0.17).

### 21. Stage 6A — Fine Edit: drawing tools (v0.17)
`index.html`: `draw` / `drawTool` with `drawPlace()` / `drawComplete()` / `drawPreview()` / `drawStop()`, Draw flyout (Polygon, Rectangle, Ellipse, Line), open rings (`ring.open`) through `partPath`, `mapRings`, `peDelete`, `simplifyRing`, `serializeParts` / `restoreParts` (type and `open` now saved), drawn parts land in the Manual group. Worked? Yes, 0 JS errors; 6A 48/48; 5C, scale, 4B, P19, P21, trace pass; 5A, 5B, P22 fail only their old-behavior checks (strip now has Draw).

### 22. Stage 6B — Fine Edit: symmetry and reference points (v0.18)
`index.html`: `symAxis` (centerline point + 0/90 orientation, mode from Settings), `symMirrorPt` / `symPolygon` / `drawComplete()` (polygon = one outline; Rectangle, Ellipse, Line also commit a "... mirror" part), `drawPreview()` / `drawPreviewOne()` (live mirror), axis dots with `axBegin` / `axMove` / `axEnd` (move, turn with 44 degree snap, one undo step per drag), `refPts` (Point A / Point B), Symmetry and Reference strip buttons with panels, `fitStrip()` (strip buttons the sheet or context bar would cover are tucked away), snapshot fields `sym`, `refs`. Worked? Yes, 0 JS errors; 6B 63/63; 5C, scale, 4B, P19, P21, trace pass; 5A, 5B, 6A, P22 fail only old-behavior checks. *(Added by Claude: reference points start hidden; the Layers button sits before Symmetry; on a 360x640 screen the Settings button hides under the sheet (it stays in the top bar); a number box that is unchanged adds no undo step.)*
