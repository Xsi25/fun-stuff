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


## Chinese New Year theme demos (branch `develop`)

A combined main card plus three single-theme concept demos live in [`cny/`](./cny/), with a chooser page at `cny/index.html`:

| File | Theme | Interactions |
| --- | --- | --- |
| `cny/street.html` | **Lantern Street & 福 Gate** (combined main card) — blue-hour old street with deliberately varied shopfronts (wall colours, tiled vs flat roofs, open first-floor shop bays with glowing shelf-lined interiors, timber fronts, roller shutters, striped awnings, balconies, only a few signs, no wires), market stalls on the street edge (steaming food carts with bamboo steamers, red-cloth jewellery tables with gold rings, jade and pearls), eave and string lanterns, a traditional wooden gate (牌楼) with the 福 sign at the far end, and fireworks over the gate | Click a lantern to swing/chime it; click the sky to launch a firework rocket (sphere / ring / willow shells); click the 福 to flip it upside down ("福到啦！"); auto fireworks every ~2 s; `Space` pokes a lantern or launches one |
| `cny/theme-1-lanterns.html` | **Lantern Street** — swaying red lanterns over a moonlit skyline | Click a lantern to swing it, make it glow & chime pentatonic notes; click empty sky to release a rising sky lantern; `Space` pokes a random lantern |
| `cny/theme-2-dragon.html` | **Dragon & Pearl** — 40-segment golden dragon chasing a glowing pearl | Move mouse / drag to lead the pearl, dragon flows behind; click (or `Space`) to roar with golden sparks + gong |
| `cny/theme-3-fireworks.html` | **Fireworks & 福** — hanging 福 sign over a pagoda skyline with idle fireworks | Click the sky to launch a rocket (sphere / ring / willow shells); click the 福 to flip it upside down ("福到啦!") with a gong + gold burst |

All three use the same conventions as the Christmas card: single HTML file, Three.js r169 from CDN, Web Audio synth (gongs/bells/pops; the street card has no background drone, the other two keep a quiet pad), starts audio on first gesture, and a "← All themes" link back to `cny/index.html`.

### Street card music

The combined street card plays the score from `Capture.PNG` — a 3/4 tune in **E♭ major** at **♩ = 120**, starting at the last bar of the first line (bar 6) through the end of line 3 (bars 6–18, 13 bars = 19.5 s), looped. It is synthesised with Web Audio and no background drone or percussion:

- **Melody**: plucked string timbre (triangle fundamental + short sine partials), echo send. Runs "do do do sol | mi mi mi do | do mi sol sol | fa mi re~" etc. exactly as written
- **Accompaniment**: "oom-pah-pah" per bar — bass root on beat 1 (E♭2 / B♭1), three-note chord voicing on beats 2 and 3 (E♭3–G3–B♭3 for E♭ chords, D3–F3–B♭3 for B♭ chords)
- **Ending**: last bar is a single E♭ bass + F melody quarter note, then two beats rest before looping
- Starts on first gesture (or immediately if autoplay is allowed), loops seamlessly, recovers if the tab was hidden; click sounds (bells, gong, firework pops) layer on top
- To edit: `MELODY`, `BAR_CHORDS`, `CHORD_VOICING`, `BASS_ROOT`, `TUNE_BEAT` in the audio section of `cny/street.html`

> Note: 2026 is the Year of the Horse — the Dragon theme uses the dragon as a classic Lunar New Year symbol rather than the zodiac animal, easy to swap if you'd prefer a horse.
