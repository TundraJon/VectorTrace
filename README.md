# VectorTrace
App to Trace images to Vectors

## Build Queue

### Load tab: Remove background and Edge trim
**Status:** Not yet authorized. **Target version:** v0.23.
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


### Stage 7A: Output tab preview and SVG export
**Status:** Not yet authorized. **Target version:** v0.24 (after Remove background, v0.23; swap the two if you want exports first). Spec: Sec 9 (preview, Zone 2 SVG), Sec 8 and Sec 10 (reference points in every export). 7B (PNG) and 7C (JONP and JONV, Zone 1 Save and Load Project) follow; the Stage 7 Planner items stay open until built.
**Why first:** nothing leaves the app yet, and SVG is the first real test of curves: it reads nodes through `nodesToSegments()` and writes cubic `C` segments.
- **Preview (Sec 9):** on the Output tab the canvas shows the finished vector only: every visible part in model order (back to front) with its fill, stroke and opacity, clipped to the canvas frame. No source image, no trace overlay, no selection outline, no point dots, no symmetry axis or reference points. Pan and pinch zoom work as elsewhere. Background toggle black / white / checker: the existing background-cycle button already does exactly this (it cycles `settings.canvasBg`), so it is reused and nothing new is added. *(Added by Claude: reuse, not a second toggle. Change before authorizing if wanted.)* Implemented by giving `drawParts()` a preview flag that skips the editing overlays.
- **Output tab layout:** the existing "Save now" stays as it is for now, under a small "Save" label; below it a divider and a labeled **Export** zone (Zone 2) with the SVG button. A labeled divider keeps "continue later" and "finished deliverable" visually apart (Sec 9). Zone 1's Save/Load Project file buttons arrive in 7C; PNG and JONV buttons arrive in 7B and 7C (no disabled stubs).
- **SVG export button:** disabled with the hint "Nothing to export yet. Run a trace or draw a shape." when there are no visible parts. Otherwise builds the file and downloads it as `VectorTrace-YYYYMMDD-HHMM.svg` (local time) through a Blob and a temporary link. Then a status line: file name, size, number of paths.
- **Two options above the button** (both from the Planner, saved with the settings of the session only, not the project): **Decimals** segmented 1 (default) / 2; **Square viewBox** checkbox (off by default).
- **File contents:** `<svg xmlns width height viewBox>`; viewBox is the canvas frame, which is centered on 0,0, so it is `-W/2 -H/2 W H` and no path data is rewritten; with Square viewBox on, side = the longer of W and H and the viewBox is `-side/2 -side/2 side side`, so the art stays centered with padding on the short side (still no path data touched). width and height attributes are the canvas size. One `<g>` per group, in order (`data-name` holds the group name, escaped); one `<path>` per part (`data-name` = part name, escaped). Path data: per ring `M`, then `L` for straight segments and `C` for curved ones (from `nodesToSegments()`), then `Z` unless the ring is open. Numbers rounded to the chosen decimals, trailing zeros trimmed. `fill-rule="evenodd"` (holes are rings, same as the canvas). Fill color, or `fill="none"` when Fill is off; stroke color, `stroke-width` and `stroke-linejoin="round"` only when Stroke is on; `opacity` only when under 100%. Hidden parts are skipped, locked parts are exported. Empty groups are skipped.
- **Open paths (Planner):** a ring with `open` has no `Z` and the part gets `fill="none"`, so a Line never shows a fill.
- **Reference points and axis (Sec 8, 10):** written as one hidden group at the end, `<g id="vt-reference" display="none">`: two `<circle>` elements (`data-name`, `data-visible`, position resolved from the default when never moved) and, only when symmetry is on, a `<line id="vt-axis">` through the axis. Hidden so the artwork is unchanged; design tools keep the data. *(Added by Claude. Change before authorizing if wanted.)*
- **No fonts, no gradients, no image** (S2, S3 are set aside), no CSS classes, no scripts: plain presentation attributes so every importer reads it.
- **Escaping:** `& < > " '` in names; control characters stripped.
- **Check list:** a drawn polygon, an open Line, an ellipse and a curve-traced part all export; open the file in Chromium and compare its render with the Output preview pixel by pixel (screenshot diff, expect no visible difference); curves present as `C` segments for a smooth ring and absent for an all-corner ring; Fill off and Stroke only; opacity; hidden part skipped; hole ring cuts out; names with `& " <`; 1 and 2 decimals (file size drops with 1); Square viewBox on a 424x632 canvas gives a 632x632 viewBox with the art centered; reference points present, hidden, with defaults when unmoved; axis only when symmetry is on; empty project shows the hint and the button is disabled; the hunter curve trace exports in under 2 s and under 1 MB; file validates as XML (parse with DOMParser, 0 errors); Output tab preview has no overlays even with a part selected in Point Edit; background toggle works on Output; layouts 390x844 and 360x640 (Output panel scrolls, buttons 44 px); old checks pass; 0 JS errors.
- **Android note (not part of 7A):** a Blob download link works in Chrome and a TWA; inside a Capacitor WebView it needs the Filesystem and Share plugins at wrap time. Logged in the Planner for the wrapping stage.
- **Risk:** low for existing features (new code, one flag on `drawParts()`); the preview flag must not leak into the editing views, so the check list includes a selected part in Point Edit.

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
- [ ] Exporters must read curves through `nodesToSegments()` (nodes with kind 0 corner / 1 smooth, `ring.k`); JONV writes smooth nodes with opcodes 0x18 / 0x19 and raises the version byte to 2 only when a file has one (spec v1.7). SVG: emit cubic `C` segments from the same utility. Added with the Curves builds.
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

### 22. Stage 6B — Fine Edit: symmetry and reference points (v0.18)
`index.html`: `symAxis` (centerline point + 0/90 orientation, mode from Settings), `symMirrorPt` / `symPolygon` / `drawComplete()` (polygon = one outline; Rectangle, Ellipse, Line also commit a "... mirror" part), `drawPreview()` / `drawPreviewOne()` (live mirror), axis dots with `axBegin` / `axMove` / `axEnd` (move, turn with 44 degree snap, one undo step per drag), `refPts` (Point A / Point B), Symmetry and Reference strip buttons with panels, `fitStrip()` (strip buttons the sheet or context bar would cover are tucked away), snapshot fields `sym`, `refs`. Worked? Yes, 0 JS errors; 6B 63/63; 5C, scale, 4B, P19, P21, trace pass; 5A, 5B, 6A, P22 fail only old-behavior checks. *(Added by Claude: reference points start hidden; the Layers button sits before Symmetry; on a 360x640 screen the Settings button hides under the sheet (it stays in the top bar); a number box that is unchanged adds no undo step.)*

### 23. Curves C1 — auto-handle nodes and curve drawing (v0.19)
`index.html`: `nodesToSegments()` (ring + optional `k` node kinds > line or cubic segments, Catmull-Rom handles), `ringToPath()` (all-corner rings use the old lineTo calls), `partPath()` / `partBox()` (box includes handles), `mapRings()` / `pinchMove()` carry `k`, `serializeParts()` / `restoreParts()` save and validate `k`. `VectorTrace_ProjectDefinition.md` v1.7: JONV opcodes 0x18 / 0x19, Smooth Nodes section. Nothing creates smooth nodes yet (C2 and C3). Worked? Yes, 0 JS errors.

### 24. Curves C1 cleanup: restore copies node kinds plainly (v0.20)
`index.html`: `restoreParts()` copies `k` with no validation (Jon: nothing is released, no old or damaged saves to guard against). Worked? Yes, 0 JS errors.

### 25. Curves C2 — curve fitter and Auto Trace controls (v0.21)
`index.html`: `curveRing()` / `selectNodes()` / `segErr()` / `segSamples()` inside `traceCore()` (corner finder by turn angle, pinned corners, light smoothing between them, farthest-point node insertion against the Catmull-Rom curve; runs in the trace worker), `lines.curves / curveSmooth / cornerAngle` with a Curves switch and two sliders on the Lines tab, `drawTrace()` uses `ringToPath()`, `traceSig()` adds a curve part only when on, trace save and restore carry `k`. Rings under 4x Min region stay straight. Hunter, default sliders: 16,608 nodes = 68% of 24,300 (53-55% only at smoothness 100 with corner angle 80); mean 0.8 px, 95% within 2 px of the raw outline; 0.33 s. Curves off = identical to before. Worked? Yes, 0 JS errors.

### 26. Curves C3 — curve editing in Point Edit (v0.22)
`index.html`: Point Edit gets **Move** (drag moves the selected points, one undo step, 8 px dead zone, second finger cancels), **Add Node** (tap on the outline inserts and selects a node; smooth only if both neighbours are), **Smooth** / **Corner** (set the kind of selected points, selection kept). `peSetKind()`, `peAddNode()`, `peMvBegin/Move/End()`, `normK()`; Delete and Simplify carry node kinds; `drawPe()` draws smooth nodes round, corners square. Point Edit had no dragging before, so Move is new. Not done: mirror of a smooth shape (no mirror-existing-part yet; drawn shapes are corners). Worked? Yes, 0 JS errors.
