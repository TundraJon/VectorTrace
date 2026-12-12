# VectorTrace
App to Trace images to Vectors

## Build Queue

### Stage 5 — Fine Edit core (split into three builds, like 4A/4B)
**Status:** Not yet authorized. Each part is authorized on its own. Order: 5A, 5B, 5C. **Target version:** 5A next, then 5B, 5C.
**Why split:** the full list in Sec 8 is bigger than any build so far. Splitting keeps each one testable and keeps a working app between builds.

#### 5A. Parts, Fine Edit view, selection, Layers panel
- **Parts model.** `parts[]` is the source for Fine Edit and later Output. A part: `id`, `name`, `group` (color entry id or `'manual'`), `type` (`'traced'` now; drawn types in Stage 6), `rings` (same format as trace layers: points in frame units, hole flag), `fill {on, color}`, `stroke {on, color, width}`, `opacity` 0-100, `visible`, `locked`. Array order = draw order (first = back).
- **From the trace.** One part per trace layer, named after its color entry, so a part keeps its holes (even-odd). A trace run creates or replaces the traced parts; "Manual" parts are never touched. If a traced part was edited since the last run, a confirm modal appears before it is replaced. *(Added by Claude. Change before authorizing if wanted.)*
- **Traced part defaults:** fill ON in the layer's color, stroke OFF, opacity 100. Drawn shapes (Stage 6) use the Settings defaults (stroke black, ON). *(Added by Claude. Change before authorizing if wanted.)*
- **Fine Edit tab** draws the parts (fill, stroke, opacity) over the image. The Trace sub-tab keeps showing the raw trace result as it does today. *(Added by Claude. Change before authorizing if wanted.)*
- **Permanent tool strip**, side from Settings (already built): Select, Point Edit (switches on in 5C), Layers toggle, Eyedropper (works in 5B), Settings. Drawing tools are added in Stage 6, not shown now. 44 px zones, flips with the Settings choice.
- **Select tool:** tap a shape to select it (hit test = inside a filled shape or within 14 px of its edge, topmost wins; locked and hidden parts are skipped). Selected shape gets a highlight outline. Tap empty space to deselect. A lower layer hidden under a smaller one is chosen from the Layers panel.
- **Layers panel:** slides in from the left, tap canvas to dismiss. Groups named after the Tab 2 color entries, "Manual" appears with the first drawn shape; triangle expand/collapse. Part row: drag handle, visibility, lock, fill swatch, stroke swatch, name, type icon. Two-way selection (tap row = highlight on canvas; tap shape = row scrolls into view). Drag to reorder within and across groups; list order = draw order. Long press: rename, duplicate, delete.
- **Stats strip** now shows the real layer count and, once a part is selected, `[selected/total pts]`.
- **Save/undo:** `parts` saved in snapshots (older ones load with none; traced parts rebuild from a saved trace on first open of Fine Edit). Every change is one undo step.
- **Checks:** parts match the trace layers (rings, holes, order); rerun replaces traced parts only and the edited-part confirm shows; tap selection picks the topmost, skips locked/hidden, 14 px tolerance on a thin line; panel slide/dismiss; two-way selection; reorder within and across groups changes canvas order; long-press actions; hide/lock work; tool strip flips with Settings; save/resume; undo; 4 MP trace (about 240k points) still pans smoothly and taps respond in under 100 ms; 360x640 and 390x844 layouts fit; 0 JS errors.
- **Risk:** parts become a second copy of the trace data, so memory use roughly doubles for big traces and the two must not drift.

#### 5B. Appearance, palette, transform, part actions
- **Fill and stroke** per part: independent swatches with on/off toggles, match-stroke-to-fill checkbox. Fill OFF + Stroke OFF is blocked with a warning (the toggle that would cause it is refused).
- **Context bar** (slides up when a shape is selected, down on deselect), shape mode. Appearance: fill swatch + toggle, stroke swatch + toggle, match checkbox, opacity slider + number, stroke width slider + number. Transform: Flip H, Flip V, Scale % number input, pinch to scale on canvas (about the shape's center). Actions: Name (inline rename), Duplicate, Simplify Path (button here, working in 5C), Move to Group, Delete. Every slider has its number box.
- **Color palette** sheet: Tab 2 colors at the top (auto and manual, by name), HSL picker for custom colors, Eyedropper (tap any pixel of the background image; samples the image under the tap, not the frame crop), Recently used (last 12). All saved with the project. *(Recent count: Added by Claude. Change before authorizing if wanted.)*
- **Checks:** every control changes the right part and renders; the four fill/stroke states (and the blocked one); match-stroke follows fill; opacity; flip and scale about the shape's center (rings with holes stay intact); pinch scales; duplicate/rename/delete/move to group update the Layers panel; eyedropper sample equals the image pixel under the tap; palette and recents survive save/resume; undo for each; layouts at 360x640 and 390x844 (the bar must not cover the selected shape's handles); 0 JS errors.
- **Risk:** the context bar and the Layers panel both edit the same part, so a stale row or swatch after an edit is the likely bug.

#### 5C. Point edit and Simplify Path
- **Point Edit tool** shows a part's points as dots (a screen-size cap on dot count: very dense parts show points only inside the viewport). Context bar switches to point mode.
- **Selection tools:** Select (adds), Deselect (removes from the selection, still counts for Invert), Remove (takes points out of the working set; Invert ignores them). Each works by drag rectangle and by tap (14 px tolerance).
- **Selection actions:** Select All, Deselect All, Invert, Delete (selected points), Delete Unselected (ignores removed points). A ring that drops below 3 points is deleted; a part with no rings is deleted after a confirm.
- **Simplify Path:** 0.1° to 45.0° slider + number, live preview, Confirm / Cancel. Rule: walking each ring, a point is removed when the direction change at it is under the threshold angle, measured against the last kept segment (so slow curves are simplified and sharp corners stay). Works on the selected points if any, else the whole part. *(Added by Claude. Change before authorizing if wanted.)*
- **Checks:** rectangle and tap selection, Deselect/Remove/Invert semantics (removed points stay out of Invert and Delete Unselected), Delete and Delete Unselected counts, ring-size guard, simplify at 0.1 / 5 / 45° on a circle and on the hunter (point counts fall, shape stays within tolerance), cancel restores, one undo step per action, stats strip `[selected/total pts]`, save/resume, 4 MP part stays responsive, layouts, 0 JS errors.
- **Risk:** deleting points rewrites a part's rings in place, so an index kept elsewhere (selection, undo) can point at the wrong point.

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

_Entries before #11 are in `BUILD_LOG_ARCHIVE.md`._

### 11. P21 — Whole-image color matching
`index.html`: `makeMatcher()` (shared similarity test), `wholeInto()`, `entry.scope` (`'whole'` default for new colors, saved in snapshots, in the trace signature), "Match" row in the focus panel, `.sheet.focusing` limit 42dvh. Colors saved before this build restore as Connected. Worked? Yes, 0 JS errors; 24/24 new checks.

### 12. P19 — Auto Pick colors, Coverage view (Colors sub-tab)
`index.html`: `pickCenters()` (seeded k-means over a 6-bit histogram of the unclaimed pixels), `ensureAutoMasks()` (nearest-center regions, follow the manual colors), `getCoverage()`, `getCoverageOverlay()`, `updateCoverageReadout()`, `autoPick()`, `isSampled()`, auto entries in `serializeColors()` / `restoreColors()`, trace signature and list rows (Auto tag). Changes from the Queue: k-means reads every remaining pixel through a histogram instead of a 256×256 sample; Auto Pick and Coverage sit on the Show All row as two collapsible panels. Worked? Yes, 0 JS errors; 48/48 new checks; hunter 16/32 colors in about 0.1 s, 100% covered; 4 MP × 32 colors picks in 0.5 s.

### 13. Trace quality: stacking, speckle absorption, crossing guard
`index.html`: `runTrace()` (largest-first order, each job mask = itself + all smaller layers above), `absorbSpecks()` (specks under Minimum region size go to the neighbour with the longest border, on private mask copies), `traceCore()` two phases with a grid segment index, `chordCrosses()`, and a retry with a finer tolerance when a ring would lose over 30% of its area. Layer `area` is now the stacked area. Worked? Yes, 0 JS errors; 15/15 new checks.

### 14. P23 (option A) — Auto Pick in CIELAB
`index.html`: `rgbToLab()`, `labDist2()` (replace `rmDist2`), `pickCenters()` (Lab distance, square-root pixel weights for seeding and center updates), `ensureAutoMasks()` (nearest center in Lab). Worked? Yes, 0 JS errors; P19 48/48, 4B 52/52, P21 24/24. Hunter at 16 colors: the face now gets its own skin tones (#9a7b63, #cbb499) where it used to share grays with the hat and coat. Pick time unchanged (0.1 s).

### 15. P22 — Slide the image under the canvas frame (Load tab)
`index.html`: `imgOff` (image center vs frame center, level frame px), `clampImgOff()`, `screenToImage()` / `imageToScreen()` / `render()` / `getRaster()` use it, Load-tab one-finger drag in `onTouchMove()` / `onTouchEnd()` (one undo step per drag), "Center image" button and hint, Match Image resets it, `imgOffX/imgOffY` in snapshots (older ones load centered), added to `traceSig()` only when non-zero. `.sheet.tall` 44dvh to 50dvh for the extra row. Worked? Yes, 0 JS errors; 25/25 new checks; P15, 1B, 2, 4B, P19, P21 pass. Two Stage 3 and 1A checks that expected a Load-tab drag to pan now fail by design.
