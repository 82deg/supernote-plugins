# Changelog: Image Placer

## 1.1.0 (2026-12)

- **Border** from the lasso menu, with its own screen: a live preview on top, a menu on the left and the options on the right.
  - **Line borders:** Solid, Dashed or Dotted (fully rounded dashes, evenly spaced through the corners); Thin, Medium or Thick; four greys from light to black.
  - **Washi tape:** Slim or Wide; top corners, all corners, top centre or full frame.
  - **31 tape patterns** in four groups: Basics, Geometric, Nature and Fun.
  - Works with every corner style, Circle included: corner tape sits on the curve.
- The border sits outside the photo, so the photo doesn't move. It's kept through Crop and Rotate and redrawn to fit, and "top" placements stay on top after a rotate.
- Pictures without a border start from the last border you applied.
- One picture at a time for Border; with several selected, the plugin says so.
- Near the page edge, a bordered picture shifts to stay on the page, and shrinks evenly if it's larger than the page (it's never stretched).
- No new permissions: still `FILE:READ` and `FILE:WRITE` only, no network access.

## 1.0.0 (2026-11)

First public release.

- **Insert Image:** opens Supernote's file picker. The picture lands centred at half the page width, selected with the lasso.
- **Crop** from the lasso menu:
  - edge bars, corner marks, and drag-to-move;
  - ratio presets: Free, Original, 1:1, 4:3, 3:4, 16:9, 9:16;
  - the kept part stays in place;
  - non-destructive re-crop (originals kept for the 50 most recent crops).
- **Rounded corners** in the crop screen: None, Small, Medium, Large, Circle (8 / 16 / 24 dp, or half the short side), with a live preview. Change or remove them later.
- **Settings** (plugin manager's settings button): corners for new pictures, and an optional **Images** layer for new pictures (off by default; below your writing, one per page).
- **Rotate left / right** from the lasso menu, in place. Crop history and corners survive rotating.
- Crop and Rotate change the picture in place (no duplicates). Supernote's Undo doesn't cover them; rotate back or re-crop instead.
- Large photos are scaled down to their displayed size before going into the note.
- Fully offline: only `FILE:READ` and `FILE:WRITE`, no network access.
