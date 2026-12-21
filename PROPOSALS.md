# VectorTrace Proposals

Ideas and "extras" proposed along the way. Nothing here is authorized. Each one stays parked until you say so, then it follows the normal flow: Planner, design, Queue, "go ahead and build it".

Status: **Open** (not built), **Done** (built), **Set aside** (decided against, kept so it isn't re-proposed by accident).

---

## Open

### P1. "Show hit areas" overlay
- Proposed in: Stage 0 mockup
- What: a toggle that outlines every control's 44px hit zone so you can see them on a real phone.
- Why it might be gold: the 40px-visual / 44px-zone rule is invisible by design; this makes it checkable at a glance. Also useful as a debug switch in the real app.
- Suggested home: a dev toggle in Settings, or the mockup only.

### P2. Contrast-ratio badges on the theme palette
- Proposed in: Stage 0 mockup
- What: show the computed contrast ratio next to each text/background pair in the theme tokens.
- Why it might be gold: catches unreadable color pairs the moment a theme token is edited.
- Suggested home: mockup / dev tool.

### P3. A third density option
- Proposed in: Stage 0 mockup
- What: another spacing and size preset beyond Blueprint's compact and Sage's comfortable.
- Suggested home: after the theme setting exists (Settings, appearance).

### P4. Accent-color picker per theme
- Proposed in: Stage 0 mockup
- What: let the user pick their own accent color within a theme; everything else stays as designed.
- Suggested home: Settings, appearance. Can reuse the hex field from Stage 1B.

### P5. Denoise + posterize pre-pass before tracing
- Proposed in: auto-trace research discussion
- What: a cheap local clean-up step before the tracer runs, so photos behave more like flat art.
- Why it might be gold: VTracer-style tracing is great on flat art and messy on photos; this narrows the gap without any online service.
- Also seen in: Boxy SVG review. Its Vectorize panel has a blur pre-pass (blur radius 0, blur delta 20, an edge-preserving threshold) and a "line filter for noise reduction" checkbox. A model for the blur half of this idea.
- Note: you answered "No" when I offered to add it to the Planner at the time. Kept here so the idea isn't lost.
- Suggested home: Stage 4 (Auto Trace).

### P6. Corner-aware cleanup after trace
- Proposed in: research on what top vectorizers do (my inference, not confirmed by any vendor)
- What: detect corners and fit tangents after tracing so curves meet cleanly. This looks like the main polish gap between VTracer-level output and the best commercial tools.
- Note: overlaps with Smoothing, Simplify Path and Fine Edit; may only need small additions.
- Suggested home: Stage 4 or Stage 5.

### P7. Desktop mouse drag and wheel zoom
- Proposed in: Stage 1A
- What: pan with mouse drag and zoom with the wheel. The viewport is touch-only today, as in ShipBuilder.
- Why it might be gold: the spec says the app runs on desktop too.
- Suggested home: any time; small.

### P9. "Reset to defaults" button in Settings
- Proposed in: Stage 1B
- What: one button (with a confirm) that puts every setting back to its default.
- Suggested home: Settings; small.

### P10. Long-press a hex code to copy it
- Proposed in: Stage 1B
- What: long-press any shown hex code (custom backgrounds, later the palette) to copy it.
- Suggested home: Settings now; palette in Stage 5.

### P11. Remember the last tab
- Proposed in: Stage 1B
- What: reopen on the tab you were last on instead of always Load.
- Note: probably belongs with the session resume screen.
- Suggested home: Stage 2.

### P12. Save when the app goes to the background
- Proposed in: Stage 2
- What: also auto-save the moment the app is hidden or switched away from (not just on the timer). Phones kill background apps without warning; a 5-minute timer can lose work.
- Suggested home: Stage 2.

### P13. Undo button on the Load tab
- Proposed in: Stage 2
- What: a small Undo button beside Rotate 90 so the new undo stack is usable before the trace stages exist.
- Suggested home: Stage 2 or Stage 3 follow-up.

### P14. Duplicate project on the resume card
- Proposed in: Stage 2
- What: a copy button on each card to branch a project before trying something risky.
- Suggested home: after Stage 2.

### P16. Show / hide the traced layers
- Proposed in: Stage 4B. An eye toggle plus a 0–100% opacity slider on the Trace tab, so you can flip between your image and the trace to judge it. Competing tracers all have a before/after view.

### P17. Cancel button while a trace runs
- Proposed in: Stage 4B. Clear Trace stops a run today, but a dedicated Cancel is clearer on a slow phone.

### P18. Live low-resolution preview while you drag the Lines sliders
- Proposed in: Stage 4B. Re-trace a small copy as you move Point density or Smoothing, so you see the effect without pressing Run Trace.

### P20. Per-layer point count and merge
- Proposed in: Stage 4B. Show points per layer, and merge a tiny layer into its neighbor.

---

### P24. Shape fitting: circles, ellipses, lines, curves
- Proposed in: Stage 5C. Detect when a ring is a circle or ellipse (or a straight run, or a smooth curve) and offer to replace its hundreds of points with a few exact ones. Options: (A) "Fit shape" button in the context bar, per part, with a preview and Confirm; (B) Simplify Path gains a "curves" mode that refits runs of points with Bezier segments; (C) detection at trace time. Pick A first, B later. Needs a curve-capable part model, which the 5A parts model (polygon rings only) does not have yet, so Output (Stage 7) decides how exact shapes export.

### P25. Mirror an existing part across the axis
- Proposed in: Stage 6B. A "Mirror across axis" button in the Actions pane that copies the selected part to the other side of the centerline (one undo step). Illustrator's Reflect does this; it also fixes shapes drawn before symmetry was turned on.

### P26. Snap drawn points onto the axis
- Proposed in: Stage 6B. While symmetry is on, a point placed within about 10 px of the centerline jumps onto it, so the two halves meet with no hairline gap (Inkscape-style snapping).

### P27. Axis through the reference points
- Proposed in: Stage 6B. A button that puts the centerline through the middle of Point A and Point B (nose to tail), or exactly through one of them.

### P28. History panel
- Proposed in: Boxy SVG review. A list of undo steps (the labels already exist, e.g. "Add rectangle", "Move axis") where a tap jumps back to that point. Boxy has this as a clock button.

### P29. Snap toggle
- Proposed in: Boxy SVG review. A magnet button that snaps placed and dragged points to the axis, other points and the canvas edges. Overlaps P26 (snap onto the axis); build them together.

### P30. Align and flip bar
- Proposed in: Boxy SVG review. Align the selected part to the canvas or to another part (left, center, right, top, middle, bottom), plus distribute. Flip H/V already exists in the Transform pane.

### P31. View SVG code
- Proposed in: Boxy SVG review. A read-only code view of the SVG that would be exported, for checking and copying. Fits Stage 7.

### P32. Procedural shapes: star, gear, cross
- Proposed in: Boxy SVG review. More entries in the Draw flyout (Boxy has cogwheels and crosses). Suits RPG and dice icons; each is a polygon generator on top of the 6A drawing code.

### P33. Preset palette libraries
- Proposed in: Boxy SVG review (its Libraries panel lists Color Hunt palettes). A few built-in palettes (for example RPG, board game, pastel, earth tones) in the color picker, offline and bundled. Today the palette is the trace colors, recent colors and the HSL picker.

### P34. Stroke cap, join and miter limit
- Proposed in: Boxy SVG review. Butt / round / square caps (useful for the Line tool) and miter / round / bevel joins. Needs a spec change first: the JONV opcode table (Sec 10) has line width and stroke color but nothing for cap or join, so it would need new opcodes, and every exporter would carry them.

### P35. Search box in the Layers panel
- Proposed in: Boxy SVG review. Type to filter parts by name. Traces can produce hundreds of parts, so finding "Color 12" or "Wing" by scrolling gets slow.

### P36. Corner drag handles on the selected shape
- Proposed in: Boxy SVG review. A selection box with corner and edge handles for drag-scaling, alongside the existing pinch and Scale % field. Overlaps the one-finger-versus-pinch rules from 5B, so design the touch handling first.

## Done

### D3. Flip image H / V (was P15)
- Proposed in: Stage 4A planning. Built as its own small build before 4A: screen-space mirror, icon buttons on the Load tab.

### D2. "Reset view" double-tap (was P8)
- Proposed in: Stage 1A. Built in Stage 3: double-tap refits pan and zoom, keeps rotation.

### D1. Remember the last theme and mode
- Proposed in: Stage 1A. Built in Stage 1B: every setting, including theme, mode and canvas background, is saved and restored.

---

## Set aside

### S1. Optional online "AI assist" for tracing
- Proposed as an option in the Gemini / AI-tracing discussion. You said you are not looking for an online AI API call, so it is set aside. AI-only tracing was also advised against (offline use, cost, image privacy).

### S2. Gradient fills (linear, radial)
- Proposed in: Boxy SVG review. Set aside: the JONV format stores flat 3-byte colors, so gradients would need a spec change first (and every exporter). Reopen only if the format is revised.

### S3. Text tool (font, weight, size)
- Proposed in: Boxy SVG review. Set aside: VectorTrace traces images into shapes; text editing is a different product. JONV does have a `drawText` opcode (0x0B), so the format could carry text, but SVG export would need either system-font text or font outlines (embedding fonts breaks the single-file, offline rule). Reopen only if a real use case appears.

---

*Add new proposals at the bottom of the matching section with the next number. Keep the "Proposed in" line so we remember where the idea came from.*
