# Central Library & Computer Centre, IISER Bhopal: 360° Virtual Tour

A walk-through of the Central Library and Computer Centre at IISER Bhopal,
built from 360° panoramas with [Marzipano](https://www.marzipano.net/).
It is the tour served on the library website at
<https://library.iiserb.ac.in/streetview/streetview.html>.

![Library and CC Front](docs/screenshots/library-front.jpg)

| Inside the library | Reading area |
|---|---|
| ![Inside Central Library](docs/screenshots/inside-library.jpg) | ![Library Reading Area](docs/screenshots/reading-area.jpg) |

![Viewpoint list](docs/screenshots/scene-list.jpg)

## What's in the tour

54 connected viewpoints:

- **Outside (22):** library front, the way to the Lecture Hall Complex, LHC lawn,
  all sides of the Computer Centre, CCD, the flower garden and the main entrance plaza.
- **Inside the library (32):** entrance, reading areas, the first and second floors,
  and the Librarian's office & photocopy facility.

## Using it

| Action | How |
|---|---|
| Walk | Click an arrow on the floor |
| Look around | Drag, or use the arrow buttons at the bottom |
| Zoom | Scroll, or the `+` / `−` buttons |
| Jump to a place | Open the viewpoint list (top left) |
| Go back a step | **Back** button, or `Backspace` / `Esc` |
| Auto-rotate / full screen | Buttons at the top right |

## Run it locally

No build step. Any static file server works:

```bash
git clone https://github.com/Shailesh22290/streetview-cc.git
cd streetview-cc
python3 -m http.server 8000
```

Open <http://localhost:8000/streetview.html> (or `index.html` for the demo landing page).
Opening the file directly with `file://` will not load the tiles.

## Files

```
streetview.html   tour page (viewpoint list, controls)
index.js          viewer logic: scene switching, back/history, loading indicator
data.js           the 54 scenes: names, link arrows, initial views
style.css         base Marzipano styles
tour-theme.css    library theme (colours, buttons, loading indicator)
tiles/<scene>/    cube-map tiles, levels 1-3, faces b d f l r u, plus preview.jpg
vendor/           marzipano.js, screenfull, bowser, reset.css
img/              control icons
index.html        demo landing page linking to the tour
```

## Changes in this update (December 2026)

Synced from the version running on the library website:

- **Named viewpoints.** Every scene in the list has a real place name instead of a number.
- **Back button and history.** 24 of the arrows are one-way, so the viewer now keeps
  a history and **Back** (or `Backspace` / `Esc`) always returns to the previous spot.
- **Natural facing on arrival.** When you walk into a viewpoint you face the direction
  you were walking, instead of the panorama's arbitrary default heading.
- **Loading indicator** while tiles for a new viewpoint download.
- **Library theme** (`tour-theme.css`) and a page title.
- **Privacy blurring.** Faces of people and a staff name sign are blurred in the
  "Inside Central Library" and "First floor" viewpoints, at every zoom level.
- **New link** from "Library Reading Area" up the stairs to the first floor.
- **Removed 24 unused path viewpoints** (old ids `22-25` to `43-47`, `0-38l`, `1-37l`)
  that were no longer linked from the tour. They remain in git history.

## Editing the tour

**Rename a viewpoint:** change `"name"` for that scene in `data.js` and the matching
`<li class="text">` in `streetview.html`.

**Add an arrow:** add to the scene's `linkHotspots` in `data.js`:

```js
{ "yaw": 0.4556, "pitch": 0.1073, "rotation": 0, "target": "27-58" }
```

`yaw` and `pitch` are in radians; positive pitch points down. To place an arrow at
pixel `(x, y)` of front face `f` (with `x`, `y` as 0-1 fractions of the face):
`yaw = atan(2x − 1)`, `pitch = atan((2y − 1) / sqrt(1 + (2x − 1)²))`.

**Blur something:** edit the same region in every level (`1/`, `2/`, `3/`) and in
`preview.jpg`, or it reappears when zooming in.

## Credits

Central Library, IISER Bhopal. Viewer: Marzipano 0.10.2 (Apache 2.0, Google).
