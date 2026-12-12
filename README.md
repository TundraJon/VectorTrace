# VectorTrace
App to Trace images to Vectors

## Build Queue

### P21 — Whole-image color matching (Colors sub-tab) — Not yet authorized
**Target version:** next build after 4B (no app version number yet). **Build before P19**, which needs it.

**What changes** *(Added by Claude. Change before authorizing if wanted.)*
- Each color gets a **Scope** switch: **Connected** (today's flood fill) or **Whole image** (every pixel in the frame within tolerance of the tapped color, wherever it is).
- **New colors default to Whole image.** Colors saved before this build restore as Connected, so existing projects look exactly as they did.
- The switch sits in the focus panel in its own row under the tolerance slider, labeled "Match". It applies to the whole color (all its taps), not per tap.
- Add and Subtract keep working in tap order. Subtract still uses half tolerance. Whole-image Subtract removes every pixel near the tapped color from the selection.
- Changing Scope recomputes the region, is one undo step, and marks a trace Out of date.

**How**
- `computeMask()`: for a Whole-image color, each tap does one pass over the raster instead of the flood. The similarity test (redmean distance to the tapped pixel, alpha under 128 never matches) is pulled out of `floodInto()` into one shared function, so both modes use the same math.
- New `scope` field on each entry, saved in snapshots (`'whole'` or `'connected'`; anything else or missing restores as Connected) and included in the trace signature.
- Overlay, Show All, tolerance bar and trace code need no change.

**Checks I will run**
- Test image with the same red in two separate squares: Connected selects one, Whole image selects both (exact pixel counts), switching back and forth gives the right counts.
- Zones image: blue minus patch unchanged in both modes.
- Whole-image Subtract removes the matching pixels everywhere; Add then Subtract order still holds.
- New color defaults to Whole image; an old snapshot without `scope` restores as Connected; corrupt `scope` values are sanitized.
- Undo of a Scope change; a trace goes Out of date, then Run Trace uses the new region.
- One whole-image tap on a 4 MP frame takes under 100 ms.
- Persistence (save, resume), Rotate 90 / flip, 0 JS errors, focus panel fits at 390×844 and 360×640 (if the extra row overflows at 360, the switch moves into the Add/Subtract row with shorter labels).

**Risk:** whole-image matching picks up stray specks of the same color (fur, noise); Minimum region size on the Lines tab filters them at trace time. New colors behave differently from 4A's flood fill by default.

### P19 — Auto Pick colors (Colors sub-tab) — Not yet authorized
**Target version:** next build after P21 (no app version number yet). **Depends on P21** (whole-image matching and the shared match code).  The color limit stays at 32.

**What you get** *(Added by Claude. Change before authorizing if wanted.)*
- **Auto Pick** button beside Add New Color and Clear All. It opens a small panel in the list slide: **Number of colors** slider + number (2–32, default 16), **Pick**, **Cancel**.
- You pick the important colors by hand first. Auto Pick then covers **only the pixels your manual colors have not claimed** ("remaining"). After it runs, every opaque pixel in the frame belongs to a manual color or to exactly one auto color. Nothing is left over and the auto colors never overlap each other. Pixels outside the image (transparent) are not counted.
- Auto colors are named Color N like the rest and show a small **Auto** tag. They are nearest-color regions: no tolerance slider, no taps, not focusable. You can delete one (its pixels go to the nearest remaining auto color, so coverage stays complete) or Clear All.
- Auto regions follow your manual colors: change or delete a manual color later and the auto regions rebalance on their own, so coverage stays complete.
- Pressing Auto Pick again **replaces** the current auto colors (one auto group at a time). One undo step for a pick.
- If nothing is left over, it says "Everything is already selected." and does nothing.
- If the number asked for is more than the room left (32 total), it is capped to the room left.

**See what is selected** *(your request)*
- **Coverage view**, two small switches under Show All, each with an Off state (both Off by default, so nothing changes until you ask):
  - **Covered:** Normal | **Dark grey** | **Green**. Covered pixels (claimed by a manual or auto color) show as the image in dark greyscale (about 40% brightness), or get a green tint (about 45% opacity, the same green as Add mode) over their real colors.
  - **Uncovered:** Normal | **Yellow**. Unclaimed pixels get a yellow tint (about 45% opacity) over their real colors.
- Any mix works, e.g. covered dark grey with uncovered yellow (the "what is left" view), or covered green with uncovered Normal (the "what is done" view). With auto colors in place nothing is uncovered, so Yellow shows nothing and the whole image reads covered.
- Both are view-only: not saved, not undoable, reset to Normal on a new image. Show All and Coverage view can be on together; Coverage view draws underneath the color tints.
- A readout above the list: "Selected: 92.4% of the image" (manual + auto, opaque pixels only). Shown whenever there is at least one color.

**How it picks**
1. Remaining pixels = opaque frame pixels not matched by any manual color's region.
2. Sample the remaining pixels from the frame raster, shrunk to at most 256×256, then k-means (k-means++ start, fixed seed so the same image gives the same result, 10 rounds) in RGB with the same redmean distance the tolerance uses. Main thread, well under 100 ms.
3. Each cluster center becomes one auto entry: `scope: 'nearest'`, the center color (also its swatch), and a shared group id. Clusters under 0.1% of the remaining pixels are skipped, so asking for 12 colors on a 5-color image gives about 5.
4. An auto entry's region = remaining pixels whose nearest center in the group is its own, computed over the **full raster** (not the sample). It is cached by raster, manual-color versions and the group's centers.
5. Sorted largest region first. The group (centers + id) is saved in snapshots like any entry; old snapshots load unchanged.

**Not included:** it never runs Run Trace for you; editing an auto color's region by hand; renaming (Stage 5). Note: Minimum region size (Lines tab) drops tiny islands at trace time, which can leave a few pixels uncovered in the trace. Set it to 0 for full coverage.

**Checks I will run**
- Zones image, red picked by hand, Auto Pick 3: auto colors cover exactly the remaining pixels, no overlap between them, and manual + auto = every opaque pixel (exact pixel counts). Selected readout reads 100%.
- Coverage view: Dark grey makes claimed pixels R=G=B and dark while unclaimed keep their image color; Green tints only claimed pixels; Yellow tints only unclaimed pixels; Normal restores the image; the four mixes behave; with auto colors in place Yellow shows nothing; not saved, reset on a new image (exact pixel reads).
- Delete an auto color: its pixels go to its neighbors, coverage still 100%. Delete a manual color: auto regions grow into its pixels.
- Auto Pick again replaces the group; one undo step; Cancel changes nothing; "Everything is already selected" path.
- Asking for more colors than exist gives fewer entries, no empties; same image twice gives identical results.
- 16 and 32 colors on the hunter image: that many entries, 100% coverage, pick under 1 s, Run Trace with 32 layers works.
- 4 MP frame, 32 auto colors: overlay and readout update within about 1 s, no out-of-memory.
- Persistence (save, resume), corrupt data sanitized, Rotate 90 / flip, 0 JS errors, 390×844 and 360×640 layouts.

**Risk:** the coverage readout and Coverage view loop over every color's mask, which is slowest at 4 MP with 32 colors (checked above). The two extra switch rows may not fit at 360×640 next to the list; if not, they collapse into a single "Coverage" row that opens a small panel. Soft gradients (the hunter's sky) split into several bands; fewer colors there. Auto entries have no tolerance, so they cannot be fine-tuned in this version.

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

_Entries before #6 are in `BUILD_LOG_ARCHIVE.md`._

### 6. Stage 2 — Save system, resume screen, loading screen, undo stack
- [x] `index.html` storage: IndexedDB `vt-projects`; `openDb()`, `projects` store (id, name, createdAt, original image Blob stored once) and `snaps` store (indexed by `projectId`): `{ projectId, savedAt, kind, thumb, canvasW, canvasH, rotQuarters, rotFine, viewScale, viewOffsetX, viewOffsetY, colors: [], schema: 1 }`. Every access in try/catch or promise rejection handling
- [x] 10 rolling snapshots per project (user decision): `doSave()` adds a snapshot and deletes that project's oldest past `SNAP_LIMIT`; saves are chained (`saveSnapshot()`) so auto and manual never overlap; no cap on projects
- [x] Session: `session { projectId, name, createdAt, imageBlob, stored, dirty }`, `beginProject()` (a new image starts a new project), `markDirty()` called from new image, rotation, canvas size
- [x] Auto-save: `restartAutoSave()` on start and when `autoSaveOn` / `autoSaveMinutes` change (hook in `setSetting()`); saves only when dirty; a failure re-marks dirty so the next tick retries; silent. Pan/zoom alone does not count
- [x] Manual save: "Save now" on the Output tab (`#output-controls`), disabled until an image loads, status line with the time or the reason it failed (storage full / unavailable)
- [x] Thumbnail: `makeThumb()` captures the visible workspace, letterboxed to 120×80 JPEG 0.8
- [x] Loading screen: `#splash` with the wordmark, 700 ms minimum (`SPLASH_MS`), fades 250 ms
- [x] Landing: `#landing`, `renderLanding()`: empty state ("No saved projects yet." + Start New Project) or project cards (thumbnail of newest snapshot, name, newest timestamp, snapshot count, delete); Start New Project pinned below; `refreshProjects()`, `loadProjects()`
- [x] Snapshot list: tap a card; Back + project name; up to 10 rows (thumbnail, timestamp, Auto/Manual tag); tap a row to resume
- [x] Rename (`renameFlow()`, `renameProject()`, reuses the name modal, 60 chars max, blank ignored) and delete (`deleteFlow()`, `deleteProject()`, new `showConfirmModal()` with a Delete button; removes the project and all its snapshots)
- [x] Resume: `resumeSnapshot()` + `imageFromBlob()`: restores image, canvas size, rotation, view; syncs inputs, slider and stats; clears undo; fades in. Stored values are re-validated (bad ones fall back to safe values; a non-image thumbnail is ignored)
- [x] Undo engine: `pushUndo()`, `undo()`, `clearUndo()`, 20 levels; wired to Rotate 90, fine rotation (one step per drag or typed commit), canvas size commit, Match Image; cleared on new image, resume, Start New Project. No button
- [x] Small changes to existing code: `rotateClockwise()`, the slider's `onChange`, `setCanvasSize()` and the size handlers, `selectTab()`, `setSetting()`, `showNameModal()` (resets the OK label), image-load handler (calls `beginProject()`, enables Save now); new icon `i-back`
- Finding during verification, fixed in this build: the saved view offset was measured from the workspace center, which moves with each tab's panel height, so a project saved from the Output tab would resume shifted. It is now measured from the screen center. (Queue said workspace center; corrected here.)
- Behavior choices: a new image always starts a new project; snapshot rows have no delete; Start New Project does nothing else (the app opens empty); a project with no snapshots is not listed; the landing page only appears on app open
- Verification: Playwright against the real file, 93/93 new checks; the Stage 3 suite 72/72, 1B 83/83, 1A 73/74 (the known stale check on the Load Image button's own `hidden` flag). The 1A/1B/3 scratch tests were patched to tap Start New Project first, since the landing overlay now covers the app on open. Covered: splash and timing; empty state; Start New fade; Save now on Output only; saved record (size, rotation, view, original file bytes, 120×80 JPEG); rolling (12 saves leave 10); auto-save (idle, pan only, change, off, back on, interval restart); new image = new project; reload shows both cards, newest first; snapshot list and Back; rename (modal over the landing, blank ignored, survives reload); resuming an older snapshot restores its own values and draws the image; resumed project keeps saving into itself; undo (grouping, order, empty, cap of 20, cleared on new image / resume / Start New); delete (confirm, cancel, last-project empty state, OK label restored); corrupt stored values; IndexedDB unavailable; storage full; four layouts × light/dark at 390×844 and 360×640 (no sideways scroll, Start New pinned, 44px zones); 0 JS errors. Screenshots checked for the list, snapshot list and 360 Sage.
- Needs a real-device check: IndexedDB and Blob storage in Android WebView (including after the OS clears space); save/resume speed with a 4000 px photo; the 120×80 thumbnail looking right on a high-density screen; whether the Output tab's Save now is easy to find until Stage 7; the splash length; time formatting in the phone's locale; app killed mid-save.

### 7. P15 — Flip image H / V (Load tab)
`index.html`: `flip`, `flipScreenAxis()` (toggles the flag and negates rotation so it mirrors on screen), `view.fx/fy` in `screenToImage`, `imageToScreen`, `render`; snapshot `flipX/flipY`; Flip buttons and Load Image moved to the title row. Worked? Yes, 0 JS errors; 57/59 new checks. Misses: Sage at 360×640 overflows the panel by 14px (the Stage 3 suite shows the same).

### 8. Load panel height
`index.html`: `.sheet.tall` (44dvh) toggled in `selectTab()` for the Load tab only. Worked? Yes, 0 JS errors; Stage 3 suite 72/72 and P15 suite 59/59 (the Sage 360×640 scroll is gone).

### 9. Stage 4A — Auto Trace: Colors sub-tab
`index.html`: sub-tab bar; `colors`, `getRaster()`, `floodInto()`, `computeMask()`, `getOverlay()`, `fadeTo()`, focus mode (`enterFocus()`, `exitFocus()`, `sampleTap()`), list/delete/clear, `serializeColors()` / `restoreColors()` in snapshots. Corrections: the canvas frame now stays level on screen while the image rotates or flips (it rotated with the image, so straightening changed nothing); Subtract taps flood at half the tolerance (full tolerance would flood back into the selection); an empty dropped color returns its number. Worked? Yes, 0 JS errors; 93/93 new checks, older suites pass (Stage 3 test expectations updated for the level frame and the Auto Trace tab).

### 10. Stage 4B — Auto Trace: Lines + Trace sub-tabs
`index.html`: `traceCore()` (edge tracing, staircase removal, smoothing, simplify; also runs in a Web Worker via Blob URL, main-thread fallback), `runTrace()`, `clearTrace()`, `drawTrace()`, `traceSig()` ("Out of date"), `lines` settings, `serializeTrace()` / `restoreTrace()` in snapshots, `.sheet.xtall` (54dvh) for Lines. Worked? Yes, 0 JS errors; 52/52 new checks; hunter image 6 layers in 0.35 s, 4 MP × 32 colors in 2.3 s. Notes: density curve is squared (4 px to 0.25 px), Minimum region max 500; old 4A/Stage 3 placeholder-text checks are stale by design.
