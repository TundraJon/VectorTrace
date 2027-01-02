

### 15. P22 — Slide the image under the canvas frame (Load tab)
`index.html`: `imgOff` (image center vs frame center, level frame px), `clampImgOff()`, `screenToImage()` / `imageToScreen()` / `render()` / `getRaster()` use it, Load-tab one-finger drag in `onTouchMove()` / `onTouchEnd()` (one undo step per drag), "Center image" button and hint, Match Image resets it, `imgOffX/imgOffY` in snapshots (older ones load centered), added to `traceSig()` only when non-zero. `.sheet.tall` 44dvh to 50dvh for the extra row. Worked? Yes, 0 JS errors; 25/25 new checks; P15, 1B, 2, 4B, P19, P21 pass. Two Stage 3 and 1A checks that expected a Load-tab drag to pan now fail by design.

### 16. Stage 5A — Fine Edit: parts, selection, tool strip, Layers panel
`index.html`: `model` (groups back-to-front, parts share ring arrays with the trace), `rebuildParts()` / `restoreParts()` / `serializeParts()`, `modelEdit()` (one undo step per change), `drawParts()`, `partAt()` / `fineTap()` (14 px tolerance, frontmost, skips hidden and locked), tool strip (side from Settings), Layers panel (groups, reorder by handle within and across groups, hide, lock, long-press Rename / Duplicate / Delete), confirm before a trace run or Clear Trace replaces edited parts, stats strip counts. Changes from the Queue: the panel hides the background-cycle button while open (they overlapped at 360 px). Worked? Yes, 0 JS errors; 45/45 new checks; 4B, P19, P21, P22, P15, 1B, 2 pass. Hit tests stay under 15 ms on 205k points. The Stage 3, 1A and 4A checks that expect a Load-tab drag to pan or placeholder text still fail by design.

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

### 27. Stage 7A — Output preview and SVG export (v0.23)
`index.html`: `drawParts(preview)` (no editing overlays), Output tab draws the parts only, clipped to the frame, no source image; `buildSvg()` / `svgRingsD()` / `svgNum()` / `xmlEsc()` (one `<g>` per group, one `<path>` per part, `L` and `C` from `nodesToSegments()`, open rings without `Z` or fill, hidden `vt-reference` group with reference points and the axis), `exportParts()`, `downloadText()`, Export zone on the Output tab (Export SVG, Decimals 1 / 2, Square viewBox). Hunter curve trace: 398 KB, 16 paths; renders within 0.12 mean difference of the preview. Not done: Open-path guard in `afterModel`, reference points in PNG, JONP, JONV (later 7 items). Worked? Yes, 0 JS errors.

### 28. Load tab: Remove background and Edge trim (v0.24)
`index.html`: `bgRem`, `bgApply()` (border flood, Edge trim growth, alpha 0 in `getRaster()`), `bgAutoColor()`, `bgTint()`, `bgPickTap()`, Load tab controls (switch, Tolerance, Edge trim, swatch, Pick background, Auto), snapshot field `bg`, `bg` part in `traceSig()`, tint in `render()`. 4 MP mask builds under 300 ms. Worked? Yes, 0 JS errors.

### 29. Stage 7B — PNG export with resolution chooser (v0.25)
`index.html`: Export PNG button and chooser panel (1x-4x, custom width, live output size, Transparent / White), `pngDims()`, `pngBlob()` (draws the `buildSvg()` text into an offscreen canvas), 16 MP cap. Hunter at 4x in under 3 s; matches the Output preview. Worked? Yes, 0 JS errors.

### 30. Stage 7C1 — JONV export (v0.26)
`index.html`: Export JONV button, `jonWriter()` (shared byte writer: Int16 x10, null-terminated and length-byte strings, RGB), `buildJonv()` (header, ref points, optional `setMirrorAxis`, groups and parts as draw codes; version 2 only with smooth nodes; clamped points counted). Scratch decoder round trips the hunter (nodes, smooth kinds equal the model; re-drawn file matches the preview). Notes: stroke width is a whole number (1 byte); holes use even-odd. Worked? Yes, 0 JS errors.

### 31. Stage 7C2 — JONP project file, Save Project / Load Project (v0.27)
`index.html`: Save Project (Include source image? Yes / No) and Load Project in the Save zone; `snapObject()` (shared with the snapshot store), `buildJonp()`, `parseJonp()`, `jonpPack()` / `jonpUnpack()` (typed arrays in one block, shared arrays stored once), `jonpLoad()` (replace prompt when dirty, gray stand-in without an image). Fixes from my own earlier builds: the file-name stamp in 7A to 7C1 shadowed the project-name `fmtStamp(ms)` (now `fileStamp()`), and JONV canvas size is a plain Int16. Hunter project: 2.3 MB with image, 350 KB without. Worked? Yes, 0 JS errors.

### 32. Stage 7C3 — JONP hybrid body (v0.28)
`index.html`: JONP version 2. Palette, reference points, groups and parts are binary (`jonpPartsOut()` / `jonpPartsIn()`: JONV opcodes with Float32 coordinates plus JONP-only part and ring records); settings, color taps and the trace result stay JSON plus the array block. Round trip exact (fractional points, 10,000 px canvas, locked, hidden, stroke width, kinds). Not smaller: hunter without image is 389 KB against 350 KB in 7C2 (one opcode byte per point). A version 1 file is refused. Worked? Yes, 0 JS errors.

### 33. Open-path guard (v0.29)
`index.html`: `afterModel()` forces fill off on any part whose rings are all open. Scratch test ran flip, duplicate, move to group, undo, point edit and save/restore on a Line; none left a fill. Worked? Yes, 0 JS errors.

### 34. Stage 2 gap — back to Projects and a true New Project (v0.30)
`index.html`: Projects button in Settings (`openProjects()`: silent manual save, then the list; failed save asks "Leave anyway?"), Back to project button on the Projects screen, `newBlankState()` (Start New Project mid-session gives the first-open empty app), `resetWork()` shared with `beginProject()`, Load Image over an open project saves it first. Worked? Yes, 0 JS errors.

### 35. Auto Pick: Skin tones (v0.31)
`index.html`: Skin tones slider (0-4, default 0) in the Auto Pick panel; `isSkinRgb()` (YCbCr rule with a brightness floor); `pickCenters()` seeds reserved skin centers first, they average only skin-range colors and are exempt from the small-cluster drop; "No skin tones found" message. Skin 0 gives byte-identical centers to v0.30. Synthetic test: a small dark skin patch gets its own center with Skin 2 and none without. Hunter: no clear gain (tan fur and leather are mostly in the skin range, so the centers only reshuffle). Worked? Yes, 0 JS errors.

### 36. Fit shape (P24 option A) (v0.32)
`index.html`: Fit shape button in the Actions tab of the Fine Edit bar; `fitShape()` (centroid, principal axes, least-squares semi-axes, node count 6-24 within 0.5 px, max error measured against the original outline, accepted at 1.5 px or less), preview panel with dashed outline, Confirm (one undo step "Fit shape"), Cancel, Escape, tap elsewhere. Circle 64 points to 12 nodes at 0.2 px; rotated ellipse 40 to 12 at 0.3 px; traced disc 16 to 12 at 1.0 px. Star, square, kidney, multi-ring parts refused. Worked? Yes, 0 JS errors.

### 37. Fit shape on parts with several rings (v0.33)
`index.html`: `openFit()` fits every closed ring of the part on its own (holes too, hole flag kept); rings that do not fit, open rings and rings with nothing to gain stay as they are; text "N of M rings fit: A points to B. Max error X px."; early reject by the analytic distance keeps a 6,000-ring part at 0.8 s. Hole part 64 to 20 points; mixed part 2 of 4 fit with the square and open Line untouched; one undo step restores all rings. Open question: the 1.5 px rule is absolute, so tiny noisy rings (radius under about 10 px) can pass as ellipses (157 of 6,000 random specks did). Worked? Yes, 0 JS errors.

### 38. Fit shape: relative tolerance (v0.34)
`index.html`: `fitShape()` accepts a ring only when its error is within 1.5 px and within 8% of the smaller axis (`FIT_REL`). Clean circles r 3, 6, 60 still fit; noisy specks r 8 and r 10 are refused; the 6,000-speck part now fits 0 rings (was 157) in 0.13 s. Worked? Yes, 0 JS errors.

### 39. P17: Cancel a running trace (v0.35)
`index.html`: Cancel button under the trace progress bar; it bumps `trace.runId` so late worker answers are ignored and keeps any earlier trace. Worked? Yes, 0 JS errors.

### 40. P16: Show / hide the trace, trace opacity (v0.36)
`index.html`: on the Trace tab, Hide/Show trace eye button and a 0-100% Trace opacity slider (`traceView`, `drawTrace()`); layers are faded as one group through a scratch canvas so they do not show through each other. View only: not saved, not exported, Fine Edit and Output unaffected. Worked? Yes, 0 JS errors.

### 41. P5: Denoise before tracing (v0.37)
`index.html`: Load tab slider "Denoise (0 = off)", 0-10 (`dn`, `dnApply()`): 5x5 edge-preserving bilateral filter on the sampling raster, before Remove background; part of the trace signature and the project snapshot; Load tab previews the cleaned image. Default 0 leaves the raster byte-identical. Noisy test image: 3,398 rings / 15,908 points down to 215 / 976 at level 5; flat-patch noise halves, edge contrast kept. Full 4 MP raster: 0.9 to 3.7 s per change (drag is debounced). Worked? Yes, 0 JS errors.

### 42. P12: Save when the app goes to the background (v0.38)
`index.html`: `saveOnHide()` on `visibilitychange` (hidden) and `pagehide`: silent auto snapshot when changed, Auto-save on, Simplify closed and the newest snapshot over a minute old. Ten quick hide/show cycles add no snapshot. Worked? Yes, 0 JS errors.

### 43. Denoise in the worker (v0.39)
`index.html`: `dnCore()` is shared by the main thread and the trace worker; `getRaster()` returns a pending raster while the worker cleans a copy (`dnKick`, `dnFinish`, `dnPending`); Run Trace, Auto Pick and color taps wait; newest raster wins, stale answers dropped; main-thread fallback. 4 MP: longest main-thread gap under 150 ms, pixels identical to the main-thread filter, trace identical to v0.37. Worked? Yes, 0 JS errors.

### 44. P25: Mirror part across the axis (v0.40)
`index.html`: Mirror across axis button next to Duplicate (`mirrorPart()`, `mirrorRing()`, `mirrorSync()`); reflects every ring with `symMirrorPt`, reverses point order and smooth flags; copy named "<name> mirror", unlocked, selected, one undo step. Vertical, dragged and horizontal axes exact to 0.0001 px; holes, curves and open Lines checked. **Differs from the Queue:** a locked part cannot be mirrored (the whole Actions pane is disabled for locked parts, same as Duplicate); the Queue said it would work. Worked? Yes, 0 JS errors.

### 45. P26: Snap drawn points onto the axis (v0.41)
`index.html`: `symSnapToAxis()` in `drawPlace()`; with symmetry on, a placed point within 10 screen px of the centerline moves onto it (across-line coordinate only); the polygon close test still uses the raw tap. Half outline with two near-axis ends: 6 nodes and no gap, against 8 nodes and a 3 px gap each side without. Worked? Yes, 0 JS errors.

### 46. P27: Straighten the image to Point A and Point B (v0.42)
`index.html`: **Straighten to A and B** button in the Reference points panel (`straightenToPoints()`, `straightenApply()`): turns the image by the smallest angle (at most 45 degrees) that makes the A to B line vertical or horizontal, carries both points with it, switches symmetry on and puts the axis through both; confirm when a trace or parts exist; one undo step. 17, 70 and 45 degree skews, flip, offset and scale, and a roll into a quarter turn all end straight within 0.5 px; axis through both points under 0.001 px. Worked? Yes, 0 JS errors.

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

### 52. Simplify Path: Distance mode (v0.46)
`index.html`: `simplifyDist` (Ramer-Douglas-Peucker), `simplifyRings(..., mode)`, `simpMode`, Distance/Angle switch and 0.1 to 20 px slider in the Simplify panel. Angle mode gives the v0.45 counts exactly. Measured on the hunter's biggest part (1,310 points, already simplified at trace time): Angle 5 deg 1,308; Distance 1 px 1,306, 2 px 1,024, 5 px 609; worst deviation stays within the setting. Worked? Yes, 0 JS errors.

### 53. Simplify Path: default distance 2 px (v0.47)
`index.html`: `simp.dist` 1 to 2. Panel opens at 2.0 px; hunter's biggest part previews 1,310 to 1,024 points. Worked? Yes, 0 JS errors.
