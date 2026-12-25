# 🎄 Christmas Snow Globe Card (Three.js)

A single-file, interactive 3D Christmas card. No build step — Three.js loads from a CDN.
The card file is **`index.html`** — rename it to personalise (see below).

## Run it

Just open `index.html` in a modern browser (Chrome / Edge / Firefox / Safari), or serve the folder:

```bash
python -m http.server 8123
# then open http://localhost:8123/
```

## What you can do

| Action | Result |
| --- | --- |
| **Drag** | Orbit around the snow globe |
| **Click / tap the globe** (or press `Space`) | Shake it: snow swirls, the globe wobbles, jingle bells play |
| **Click the star** | Cycle the fairy lights: party → warm white → off |
| **Click a bauble** | It jiggles, glows and chimes |
| **Click a gift** | The lid pops open with a burst of sparkles and a chime |

## Music

A quiet, looping music-box arrangement of *Jingle Bells* (16 bars, ~38 s per loop) plays in the background:
sine "tine" melody, soft bass and chords, and very quiet sleigh bells, all synthesised with Web Audio and sent
through a short echo. No audio files.

- The card tries to start the music **immediately on load**. If the browser's autoplay policy blocks that (the usual case), the music starts on your **first click / tap / key press anywhere on the page** (there are no buttons — both music and jingles are always on).
- Loops are scheduled ahead of time, so the repeat is seamless; the scheduler also recovers if the tab was hidden.
- To change the tune, edit `MELODY` / `BARS` / `CHORDS` and `BEAT` in the audio section of the file.

## Personalise it

The name after "Dear" comes from the **filename** — just rename the file and reload:

| Filename | Card shows |
| --- | --- |
| `Mum.html` | Dear **Mum**, |
| `Dear Emma.html` | Dear **Emma**, |
| `Merry Christmas Olivia.html` | Dear **Olivia**, |
| `Liam - Christmas card.html` | Dear **Liam**, |
| `Dear_Hao_and_Maggie.html` | Dear **Hao and Maggie**, |
| `index.html` | Dear **someone special**, (fallback) |

Prefixes like `Dear`, `To`, `Merry Christmas` and suffixes like `Christmas card`, `e-card`, `(1)`, `copy` are stripped automatically. The browser tab title updates too.

The sign-off is plain HTML in the card file: `<p class="from">From Hao and Maggie</p>`.

## Layout

- Landscape / desktop: title at the top, globe in the middle, hint badge at the bottom.
- Portrait phones: the camera pulls back so the globe fits the screen width, and the title / hint badge are pinned right above and below the globe (so nothing hugs or gets clipped by the screen edges).

## Notes

- Everything (geometry, materials, textures, snow particles, confetti, audio) is generated in code — no assets.
- Three.js is pinned to `0.169.0` via an import map in the HTML file.
- Tested in headless Chrome (WebGL2 / SwiftShader): no runtime errors; music loop and first-gesture start verified via Web Audio analyser output.
