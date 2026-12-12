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

### P15. Flip image horizontally / vertically (Load tab)
- Proposed in: Stage 4A planning (user asked)
- What: Flip H and Flip V buttons beside Rotate 90°, mirroring the loaded image. Two flags, saved in snapshots, covered by undo; flips apply before rotation.
- Suggested home: small build before Stage 4A (touches the render matrix, `screenToImage`, snapshot shape).

---

## Done

### D2. "Reset view" double-tap (was P8)
- Proposed in: Stage 1A. Built in Stage 3: double-tap refits pan and zoom, keeps rotation.

### D1. Remember the last theme and mode
- Proposed in: Stage 1A. Built in Stage 1B: every setting, including theme, mode and canvas background, is saved and restored.

---

## Set aside

### S1. Optional online "AI assist" for tracing
- Proposed as an option in the Gemini / AI-tracing discussion. You said you are not looking for an online AI API call, so it is set aside. AI-only tracing was also advised against (offline use, cost, image privacy).

---

*Add new proposals at the bottom of the matching section with the next number. Keep the "Proposed in" line so we remember where the idea came from.*
