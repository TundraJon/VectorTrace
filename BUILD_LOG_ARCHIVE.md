

### 14. P23 (option A) — Auto Pick in CIELAB
`index.html`: `rgbToLab()`, `labDist2()` (replace `rmDist2`), `pickCenters()` (Lab distance, square-root pixel weights for seeding and center updates), `ensureAutoMasks()` (nearest center in Lab). Worked? Yes, 0 JS errors; P19 48/48, 4B 52/52, P21 24/24. Hunter at 16 colors: the face now gets its own skin tones (#9a7b63, #cbb499) where it used to share grays with the hat and coat. Pick time unchanged (0.1 s).
