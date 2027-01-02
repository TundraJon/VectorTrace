# VectorTrace
App to Trace images to Vectors

## Build Queue

### P37: Working size (trace at a smaller size than the canvas)
**Status:** Not yet authorized. **Target version:** v0.51. Source: P37 in PROPOSALS.md (Boxy SVG's Vectorize panel "working size"). Builds on `getRaster()` (it already scales the sampling raster down above 4 MP and keeps everything in canvas units), `traceSig`, the Denoise control on the Load tab, and the snapshot/JONP state (`snapObject`).
**Why:** today the canvas size is the trace resolution, and a big canvas means a big file (measured in the size tip: each doubling is about 3x). With a working size you keep the big canvas, and the trace reads a smaller copy, so it is faster and the file is smaller.
**Measured with a scratch prototype (not in the app), canvas = image size, Auto Pick 16 colors (city: 12), straight-edged trace, file = SVG at 1 decimal:**

| Image (canvas) | Working size | Reads at | Points | SVG raw | SVG gzip | Time |
|---|---|---|---|---|---|---|
| Moon (2200x2700, over 4 MP) | full | 1805x2216 | 110,300 | 863 KB | 272 KB | 2.1 s |
| | 1024 | 834x1024 | 75,906 | 591 KB | 171 KB | 0.9 s |
| | 512 | 417x512 | 43,874 | 387 KB | 64 KB | 0.6 s |
| | 256 | 209x256 | 13,215 | 128 KB | 18 KB | 0.2 s |
| Hunter (848x1264) | full | 848x1264 | 56,005 | 369 KB | 108 KB | 0.9 s |
| | 512 | 343x512 | 48,435 | 378 KB | 65 KB | 0.5 s |
| | 256 | 172x256 | 24,179 | 208 KB | 30 KB | 0.3 s |
| City (1080x946, flat art) | full | 1080x946 | 8,134 | 48 KB | 8.0 KB | 0.5 s |
| | 256 | 256x224 | 6,523 | 51 KB | 7.6 KB | 0.1 s |
| | 128 | 128x112 | 3,427 | 30 KB | 4.6 KB | 0.1 s |

**What that says (so the decision is honest):** it is a big win on photos (moon at 256: 88% fewer points, gzip 272 KB to 18 KB), a moderate one at 512, and almost nothing on flat art that is already clean (city). Raw size can even grow at mild reductions (hunter at 1024 was 456 KB against 369 KB), because the shapes land on non-whole canvas coordinates; gzip and the new relative-coordinate SVG (v0.48) absorb most of that. At 256 on a 1264 px image the look is a coarse poster, still readable (screenshot in the build reply).
- **Control:** a slider with number box, **"Working size (0 = full)"**, on the **Load tab**, under the canvas size row and above the size tip, next to Denoise and Remove background (they also prepare the image for the trace). *(Added by Claude: the Planner said Auto Trace; Load fits better because it is image prep and the canvas size is right above it. Change before authorizing if wanted.)*
- **Range:** 0 to 2048, step 16. **0 means full**: exactly today's behavior, including the 4 MP cap, and the default. A value from 1 to 63 acts as 64. The value is the **longest side** of what the trace reads, in pixels. It never enlarges: if the canvas is already smaller than the value, nothing changes.
- **Readout under the slider:** "Trace reads at 512 x 448 px (0.47 of the canvas)", or "Trace reads at the full canvas size", or "Reduced by the 4 MP limit: reads at 1,805 x 2,216 px". It updates live as you type or slide.
- **How it works:** one shared function `rasterScale(W, H)` returns the reduction, `min(1, sqrt(4 MP / (W*H)), working / longest side)`, and `getRaster()` and the readout both use it. The raster's cache key and `traceSig` include the setting, so changing it rebuilds the raster and the color masks, and marks an existing trace out of date (as a canvas size change does). Color picks are stored in canvas units, so they stay valid.
- **What it changes downstream (all already scaled by the raster factor in the code):** Auto Pick, sampling taps, Remove background, Denoise (fast and stronger per pixel at small sizes), the speck size and simplify tolerance (in canvas px, so the same look of detail loss as other sizes), the corner window in curve mode. Shapes and exports stay in canvas units.
- **Saved:** with the project and snapshots (in `snapObject`, so also in JONP). Not app-wide. No conversion for old saves (you said none are needed).
- **Not undoable,** like the other Lines and color sliders (they are settings, not edits).
- **Not in this build:** an automatic working size, changing the size tip text (a later sentence can point here), sub-pixel or smoothed coordinates to shrink raw files at mild reductions, and any change to Fine Edit or the exports.
- **Check list:** 0 gives the same point counts as v0.50 on the hunter, city and moon; the three images at 512 and 256 print the table above (within 5%); the readout is correct for under-cap, over-cap (moon) and larger-than-canvas values; changing the value marks the trace out of date and a re-run uses the new size; Auto Pick, a manual tap and Remove background still pick the right pixels at 256 (tap lands on the same canvas point, within one raster pixel); a saved project and a snapshot keep the value and restore it; the canvas-size tip still shows; Denoise at 5 on the moon at 256 is faster than at full (timing printed); undo of a trace still works; slider and number box in sync, 40 px targets at 390x844 and 360x640 with the tip below; earlier checks pass; 0 JS errors.
- **Risk:** medium. It touches the raster that every color and trace function reads. The default (0) keeps today's numbers exactly, which the check list proves first. The visible cost is a coarser outline at small sizes, which is the point of the setting and why it is a slider you choose.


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
- [x] Simplify Path barely reduced points on real traces (5C). Distance mode (Douglas-Peucker) built in v0.46; it pays off from about 2 px up because the trace already simplifies at about 1 px. Curve mode and Visvalingam are not built.

## Build Log

_Entries before #18 are in `BUILD_LOG_ARCHIVE.md`._






























### 52. Simplify Path: Distance mode (v0.46)
`index.html`: `simplifyDist` (Ramer-Douglas-Peucker), `simplifyRings(..., mode)`, `simpMode`, Distance/Angle switch and 0.1 to 20 px slider in the Simplify panel. Angle mode gives the v0.45 counts exactly. Measured on the hunter's biggest part (1,310 points, already simplified at trace time): Angle 5 deg 1,308; Distance 1 px 1,306, 2 px 1,024, 5 px 609; worst deviation stays within the setting. Worked? Yes, 0 JS errors.

### 53. Simplify Path: default distance 2 px (v0.47)
`index.html`: `simp.dist` 1 to 2. Panel opens at 2.0 px; hunter's biggest part previews 1,310 to 1,024 points. Worked? Yes, 0 JS errors.

### 54. SVG export: relative coordinates and trimming (v0.48)
`index.html`: `svgRingsD` (M absolute, then l/h/v/c/z relative, rounded running position), `svgHex`, `buildSvg(dec, square, names)` (no newlines, stroke-linejoin once on the root, optional `data-name`), `gzipSize`, Output status shows the gzip size, "Layer names in the SVG" On/Off switch. Hunter, measured: curves off 96,182 to 71,050 bytes (-26%), gzip 13,793 to 11,434; curves on 1 decimal 170,327 to 123,268, gzip 23,111 to 18,095. All 10,395 points identical to v0.47; rendered pixels match; JONV bytes identical. Worked? Yes, 0 JS errors.

### 55. P29: snap toggle (v0.49)
`index.html`: `snapTo` (replaces `symSnapToAxis`), `snapOn`, `snapHit`, magnet button `#tool-snap` under Symmetry, snap in `drawPlace` and the Point Edit Move drag (`peMvBegin/peMvMove`, ring drawn in `drawParts`). Targets: corners of visible parts, then the axis, then canvas edges, 10 screen px; off means off. 0.06 ms per search on the 10,395-point hunter. At 360x640 the strip's Settings button is tucked away (it also lives in the stats strip). Worked? Yes, 0 JS errors.

### 56. Size tip on the Load tab (v0.50)
`index.html`: `sizeTipSync()` and `#size-tip` under the canvas size row (always-on tip, notes for over 1,024 px, over 4 MP and Match Image); called from `setCanvasSize` and where an image loads or clears. Text only; trace output unchanged. The Load sheet already scrolled, and the tip scrolls into view (worst case six lines at 390 px). Worked? Yes, 0 JS errors.
