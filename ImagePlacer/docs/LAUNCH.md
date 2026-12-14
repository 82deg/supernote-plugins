# Image Placer: launch kits

Texts ready to paste. Newest release first.

# Image Placer 1.1.0: borders

## A. GitHub release

**Tag:** `image-placer-v1.1.0`  **Title:** `Image Placer 1.1.0: borders`  **Attach:** `ImagePlacer-1.1.0.snplg` (build 36)

```markdown
Frame your pictures: a new **Border** button in the lasso menu adds a line border or washi tape.

**Requires** Chauvet 3.30.45 or later.

### What's new in 1.1.0
- **Border** (lasso → More), with a live preview. Pick a section on the left, options on the right.
- **Line borders:** Solid, Dashed or Dotted, with round dashes spaced evenly all the way round. Thin, Medium or Thick, in four greys.
- **Washi tape:** Slim or Wide, on the top corners, all corners, across the top or as a full frame.
- **31 tape patterns** in four groups: Basics, Geometric (houndstooth, herringbone, plaid…), Nature (leaves, clouds, snowflakes…) and Fun (hearts, music, coffee…).
- Works with rounded and Circle corners: corner tape follows the curve.
- The photo stays where it is; the border goes around it. Crop and Rotate keep the border and redraw it to fit.
- New pictures without a border start from the last one you used, so framing a whole page of photos is quick.

### Install or update
1. Download `ImagePlacer-1.1.0.snplg` below.
2. Copy it into the **MyStyle** folder on your Supernote (on a Mac: OpenMTP).
3. Settings → Apps → Plugins → **Add Plugin** → pick the file. (Don't use "reinstall" on the old entry; it reuses the old copy.)

### Privacy
Unchanged: file read/write only, fully offline, no network requests, and it never changes or deletes your files.

Full list of changes: [CHANGELOG](https://github.com/82deg/supernote-plugins/blob/main/ImagePlacer/CHANGELOG.md)
Feedback: https://github.com/82deg/supernote-plugins/issues/new/choose
```

---

## B. Reddit update: r/Supernote_dev

**Title:** `[Plugin] Image Placer 1.1: borders and washi tape for your pictures`

```markdown
Image Placer 1.1 is out. A friend who decorates their journals asked for frames, so pictures can now get a **border**.

**New: Border** (lasso → More)
- **Lines:** solid, dashed or dotted (round dashes, evenly spaced through the corners), three widths, four greys.
- **Washi tape:** slim or wide, on the top corners, all corners, across the top, or as a full frame.
- **31 tape patterns** in four groups: Basics, Geometric, Nature and Fun. Houndstooth, herringbone, leaves, snowflakes, music notes, coffee cups and more.
- Live preview. The photo doesn't move; the border goes around it.
- Crop and Rotate keep the border, and it remembers the last border you used.

Everything from 1.0 is still there: insert from Supernote's own picker, crop with presets, rounded corners, rotate, optional Images layer.

**Update:** download the `.snplg`, copy it to **MyStyle**, then Settings → Apps → Plugins → Add Plugin.
Release: https://github.com/82deg/supernote-plugins/releases/tag/image-placer-v1.1.0

**Permissions:** unchanged. File read/write only, fully offline, open source (MIT).

**Tested on:** Nomad, Chauvet 3.30.45.

**Known:** Undo doesn't cover Border (same as Crop and Rotate): open Border and pick None to remove it. A bordered picture's selection frame includes the tape.

Ideas for more patterns are welcome, here or on GitHub: https://github.com/82deg/supernote-plugins/issues
```

Attach screenshots from `docs/screenshots/`: 6-tape-page, 7-border-patterns, 8-border-place.

---

## C. Message to the plugin-list maintainer (u/theBlackOddity)

```text
Hi! Image Placer has a new version, could you update the entry?

- Plugin: Image Placer — add pictures to notes; crop, round corners, rotate, and (new in 1.1) add line borders or washi tape
- Download: https://github.com/82deg/supernote-plugins/releases/tag/image-placer-v1.1.0
- Version: 1.1.0
- Permissions-compatible: yes (FILE:READ + FILE:WRITE only, no network)

Thanks!
```

---

## D. Optional: r/Supernote (users)

**Title:** `Washi tape and borders for pictures in your notes (Image Placer 1.1)`

```markdown
For anyone who journals on their Supernote: my free plugin **Image Placer** can now frame pictures with a line border or washi tape (31 patterns: stripes, houndstooth, leaves, hearts, coffee cups…).

Insert a picture from Supernote's own file picker, then select it with the lasso → More → **Border**. Fully offline, open source.

Download and install steps: https://github.com/82deg/supernote-plugins/releases/tag/image-placer-v1.1.0
```

Attach `docs/screenshots/6-tape-page.png`.

---

# Image Placer 1.0.0 (published)

The 1.0.0 texts, kept for reference.

---

### A. GitHub release

**Tag:** `image-placer-v1.0.0`  **Title:** `Image Placer 1.0.0`  **Attach:** `ImagePlacer-1.0.0.snplg`

```markdown
Add pictures to your regular notes on Supernote Manta / Nomad, then crop them, round their corners and rotate them from the lasso menu.

**Requires** Chauvet 3.30.45 or later.

### Install
1. Download `ImagePlacer-1.0.0.snplg` below.
2. Copy it into the **MyStyle** folder on your Supernote (on a Mac: OpenMTP).
3. Settings → Apps → Plugins → **Add Plugin** → pick the file.
4. In a note, tap **Insert Image** in the toolbar. Crop and Rotate are under the lasso's **More** menu.

### What's in 1.0.0
- Insert Image via Supernote's own file picker. The picture lands selected, centred at half the page width.
- Crop: edges, corners, drag to move. Presets: Free, Original, 1:1, 4:3, 3:4, 16:9, 9:16.
- Rounded corners: None, Small, Medium, Large or Circle, with a live preview. Set a default for new pictures in the plugin's settings.
- Optional: keep new pictures on their own **Images** layer, below your writing (off by default; turn it on in the plugin's settings).
- Undo doesn't cover Crop and Rotate: rotate back, or re-crop (it always reopens the full original).
- Re-crop later from the full original (your 50 most recent crops).
- Rotate left / right, in place.
- Big photos are scaled down to the size they're shown at, so notes stay quick.

### Privacy
Fully offline. It only asks for file read/write, makes no network requests, and never changes or deletes your files.

Feedback: https://github.com/82deg/supernote-plugins/issues/new/choose
```

---

### B. Reddit post: r/Supernote_dev

**Title:** `[Plugin] Image Placer: add, crop & rotate pictures in your notes`

```markdown
I wanted to drop images into my regular notes, so I built **Image Placer**.

**What it does**
- **Insert Image** (toolbar) opens Supernote's own file picker. The picture lands on the page already selected, so you can move/resize it right away.
- **Crop** (lasso → More): drag edges, corners or the whole frame, with presets Free / Original / 1:1 / 4:3 / 3:4 / 16:9 / 9:16. Re-crop later from the full original.
- **Rounded corners** (in Crop): None / Small / Medium / Large / Circle, previewed live. Set a default for new pictures under Settings → Apps → Plugins → Image Placer.
- **Optional Images layer:** keep new pictures grouped on their own layer, below your writing (off by default).
- **Rotate left / right** (lasso → More), in place.
- Large photos are scaled down to their on-page size so notes stay fast.

**Install:** download the `.snplg` from the release, copy it to **MyStyle**, then Settings → Apps → Plugins → Add Plugin.
Release: https://github.com/82deg/supernote-plugins/releases/tag/image-placer-v1.0.0

**Permissions:** file read/write only. Fully offline, no network access, and it never changes or deletes your files. Source is public (MIT).

**Tested on:** Nomad, Chauvet 3.30.45.

**Known:**
- Supernote's selection frame shows side handles that can stretch plugin pictures. That's the system frame, which plugins can't change, so use the corners to keep proportions.
- Undo doesn't cover Crop and Rotate. Rotate back, or re-crop (it always reopens the full original).

Feedback and bug reports welcome, here or on GitHub: https://github.com/82deg/supernote-plugins/issues
```

Attach screenshots from `docs/screenshots/`: 1-page, 3-crop, 4-circle (and 2-picker, 5-settings if the post allows more).

---

### C. Message to the plugin-list maintainer (u/theBlackOddity)

```text
Hi! Could you add Image Placer to the List of ALL Available Plugins?

- Creator: 82deg (GitHub: 82deg)
- Plugin: Image Placer — add pictures to notes; crop (with ratio presets), round corners and rotate them from the lasso menu
- Repo: https://github.com/82deg/supernote-plugins/tree/main/ImagePlacer
- Download: https://github.com/82deg/supernote-plugins/releases/tag/image-placer-v1.0.0
- Version: 1.0.0
- Permissions-compatible: yes (FILE:READ + FILE:WRITE only, no network)

Thanks for keeping the list!
```

---

### D. Optional: r/Supernote (users)

Same as B but shorter: what it does, a screenshot, the install steps, and a link to the dev post.
