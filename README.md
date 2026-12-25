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

All three use the same conventions as the Christmas card: single HTML file, Three.js r169 from CDN, Web Audio synth (gongs/bells/pops; the street card's background is a recording embedded in the HTML, the other two keep a quiet pad), starts audio on first gesture, and a "← All themes" link back to `cny/index.html`.

### Street card music

The combined street card embeds the actual recording `cny/newyear.m4a` directly in `cny/street.html` as a base64 data URI (`<audio id="bgm">`, ~558 KB file → ~743 KB base64), so the page is still a single self-contained HTML file. No separate request or external asset is needed.

- **Playback**: starts at **0:10** (the section the card is based on), plays to the end (91.4 s), then loops back to 0:10; fades in over 0.6 s; volume 0.4 (comfortably quiet)
- **Autoplay**: tries to start immediately; if the browser blocks autoplay it starts on the first click/tap/key, like the synth sounds
- **Fallback**: if the recording can't be decoded (e.g. no AAC support), the card automatically falls back to the synthesised score loop (below), so music never disappears
- **Synth fallback score**: a 3/4 tune in **E♭ major** at **♩ = 120**, bars 6–18 (starting at the last bar of the first line of `Capture.PNG`, 13 bars = 19.5 s): plucked-string melody, "oom-pah-pah" bass root + three-note chord voicings, echo send
- **Click SFX** still come from Web Audio on top of the recording: lantern bell chimes, gong on the 福, firework pops/whooshes
- **HUD & 福**: header shows just 新年快乐 + signature (no subtitle line); the 福 glow/light is steady (no pulsing) with a fixed draw order so it never flickers — it only brightens on hover or when flipped
- To tweak: `BGM_START` / `BGM_VOL` for the recording; `MELODY`, `BAR_CHORDS`, `CHORD_VOICING`, `BASS_ROOT`, `TUNE_BEAT` for the fallback tune

> Note: 2026 is the Year of the Horse — the Dragon theme uses the dragon as a classic Lunar New Year symbol rather than the zodiac animal, easy to swap if you'd prefer a horse.
