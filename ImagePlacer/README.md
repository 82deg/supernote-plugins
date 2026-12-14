# Image Placer for Supernote

Add pictures to your **regular notes** on a Supernote Manta or Nomad. Pick an image with Supernote's own file picker and it lands on the page already selected, so you can move or resize it straight away. Crop it, round its corners, rotate it, or frame it with a line or washi tape, all from the lasso's **More** menu.

<p>
  <img src="docs/screenshots/1-page.png" width="32%" alt="A note with a rounded photo and a circular photo placed among handwriting">
  <img src="docs/screenshots/3-crop.png" width="32%" alt="Crop screen with ratio presets and Large rounded corners">
  <img src="docs/screenshots/4-circle.png" width="32%" alt="Crop screen with a 1:1 Circle crop">
</p>
<p>
  <img src="docs/screenshots/2-picker.png" width="32%" alt="Supernote's own file picker, including the SD card">
  <img src="docs/screenshots/5-settings.png" width="32%" alt="Image Placer settings: corners for new pictures and the Images layer option">
</p>
<p>
  <img src="docs/screenshots/6-tape-page.png" width="32%" alt="A journal page with a photo held on by a strip of wavy washi tape">
  <img src="docs/screenshots/7-border-patterns.png" width="32%" alt="Border screen: side menu with Type, Pattern, Width and Place, and the Basics tape patterns">
  <img src="docs/screenshots/8-border-place.png" width="32%" alt="Border screen: tape placements Top corners, All corners, Top and Frame">
</p>

## What it does

- **Insert Image** (note toolbar): opens Supernote's file picker. The picture appears in the middle of the page at half its width, selected with the lasso. It keeps enough detail to enlarge it to almost full width.
- **Crop** (lasso → More): drag the edges, the corners, or the whole frame. Ratio presets: Free, Original, 1:1, 4:3, 3:4, 16:9, 9:16. The kept part stays exactly where it was on the page.
- **Rounded corners** (in Crop): None, Small, Medium, Large or Circle, previewed live. Circle picks a square crop; choose another ratio for a pill shape. You can change or remove the corners later.
- **Settings** (Settings → Apps → Plugins → Image Placer → settings button):
  - **Corners for new pictures:** None, Small, Medium or Large.
  - **Add images to a dedicated layer called "Images"** (off by default). When it's on, new pictures go on an Images layer below your writing, one per page, so they stay grouped. Supernote's lasso only selects things on the *current* layer, so to select, crop or rotate those pictures, first choose the **Images** layer in the Layers panel. When it's off, pictures go on the main layer and you can select them straight away. Real-time recognition notes have no layers, so pictures always go on the main layer there.
- **Re-crop:** crop the same picture again later and the full original comes back, so you can widen the crop, reset it or change the corners. Rotating keeps this too. The plugin remembers originals for your 50 most recent crops.
- **Rotate left / Rotate right** (lasso → More): turns the picture in place.
- **Border** (lasso → More): frame one picture at a time, with a live preview. Pick a section in the menu on the left and its options appear on the right.
  - **Line:** Solid, Dashed or Dotted (round dashes, evenly spaced all the way round); Thin, Medium or Thick; light grey, medium grey, dark grey or black.
  - **Washi tape:** Slim or Wide; on the two top corners, all four corners, across the top, or as a full frame. 31 patterns in four groups:
    - *Basics:* Plain, Stripes, Dots, Grid, Wavy, Checks, Crosses, Zigzag
    - *Geometric:* Triangles, Scales, Diamonds, Honeycomb, Plaid, Houndstooth, Herringbone, Terrazzo, Confetti, Squiggles
    - *Nature:* Leaves, Flowers, Sprigs, Clouds, Moons, Stars, Sparkles, Snowflakes
    - *Fun:* Hearts, Arrows, Music, Coffee, Doodles
  - The border sits around the photo, so the photo stays where it is. Crop and Rotate keep the border and redraw it to fit. To remove it, open Border and pick **None**.
  - A picture without a border starts from the last border you applied, so framing several pictures the same way takes two taps each.
- **Large photos are handled:** they're scaled down to the size they're shown at, so your notes stay quick.

## Requirements

- Supernote **Manta or Nomad**, firmware **Chauvet 3.30.45** or later (the first stable release with plugins)
- Images in **PNG, JPG or JPEG**

## Install

1. Download `ImagePlacer-<version>.snplg` from the [latest Image Placer release](https://github.com/82deg/supernote-plugins/releases).
2. Connect your Supernote to your computer and copy the file into the **MyStyle** folder. On a Mac, use [OpenMTP](https://openmtp.ganeshrvel.com/) or Android File Transfer.
3. On the Supernote, go to **Settings → Apps → Plugins → Add Plugin** and pick the file.
4. Open a note. The **Insert Image** button is in the toolbar. Crop, Rotate and Border are in the lasso's **More** menu when a picture is selected.

**Updating:** install the new file with **Add Plugin** in the same way. Don't use "reinstall" on the existing entry, because that reuses the old copy.

## Good to know

- Supernote shows side handles on the selection frame of plugin pictures, which can stretch them. That's Supernote's own frame, and plugins can't change it. Use the corner handles to keep the proportions.
- Rounded corners and borders are part of the picture, so they grow or shrink when you resize it with the lasso. To redraw them at the new size, open Crop or Border and tap Apply.
- A border makes the picture's selection frame larger, because the frame includes the line or the tape. Where the tape hangs over the edge, the page shows through.
- The page template (ruled lines, grids), and writing on other layers, show through pictures. That's how Supernote combines layers. Within one layer, a newer picture covers what's under it. For a clean picture, use a blank template on that page, or hide the **Background** layer in the Layers panel (not in real-time recognition notes, which have no layers).
- Supernote's **Undo** doesn't cover Crop, Rotate and Border (the button greys out after them). To go back, rotate the other way, open Crop again and tap Reset or pick Corners: None, or open Border and pick None. The plugin always works from the full original.
- Crop, Rotate, Border and Insert each take a few seconds. Most of that is Supernote saving the picture into the note. A progress bar shows while it works.

## Permissions and privacy

| Permission | Why |
|---|---|
| `FILE:READ` | Show and read your images (Document, EXPORT, INBOX, MyStyle, Note, SCREENSHOT and the SD card). |
| `FILE:WRITE` | Put the picture into the note you have open. |

Image Placer works **fully offline**: it makes **no network requests**, collects nothing, and **never changes or deletes your files**. Crop, Rotate and Border replace only the picture you selected, and only when you tap them. The plugin keeps the uncropped originals, temporary renders and its settings in its own private folder, and cleans them up itself.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/82deg/supernote-plugins/issues/new/choose) and choose **Image Placer**. Please include your device, firmware version, and what you tapped.

## Development

From the workspace root (see [`../CLAUDE.md`](../CLAUDE.md) for conventions):

```bash
tools/bump.sh ImagePlacer      # versionCode +1 for every build you install
tools/build.sh ImagePlacer     # tsc + jest + package → ImagePlacer/build/outputs/ImagePlacer.snplg
tools/mtp.sh push ImagePlacer  # copy to the Nomad over USB (quit OpenMTP first)
```

Pinned on purpose: `react-native` 0.79.2 and `react` 19.0.0, because the Supernote plugin host requires them, plus `sn-plugin-lib` 0.2.3. Release builds are shrunk with R8 (`android/app/proguard-rules.pro`). Research notes from development are in [docs/spike-findings.md](docs/spike-findings.md).

## Credits & licence

- Icons and the motifs in the tape patterns: [Lucide](https://lucide.dev) (ISC licence).
- Image Placer: [MIT](LICENSE) © 82deg.
