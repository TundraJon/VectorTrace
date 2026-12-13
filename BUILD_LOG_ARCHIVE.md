

### 15. P22 — Slide the image under the canvas frame (Load tab)
`index.html`: `imgOff` (image center vs frame center, level frame px), `clampImgOff()`, `screenToImage()` / `imageToScreen()` / `render()` / `getRaster()` use it, Load-tab one-finger drag in `onTouchMove()` / `onTouchEnd()` (one undo step per drag), "Center image" button and hint, Match Image resets it, `imgOffX/imgOffY` in snapshots (older ones load centered), added to `traceSig()` only when non-zero. `.sheet.tall` 44dvh to 50dvh for the extra row. Worked? Yes, 0 JS errors; 25/25 new checks; P15, 1B, 2, 4B, P19, P21 pass. Two Stage 3 and 1A checks that expected a Load-tab drag to pan now fail by design.
