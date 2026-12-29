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


## Chinese New Year street card

[`cny/street.html`](./cny/street.html) is a single-file 3D night market leading to a gate (牌楼) with a 福 sign, a pagoda behind it and fireworks above. Three.js r169 loads from a CDN; all scenery is generated in code.

- **Eight shops, eight trades**: dumplings, tea, candied hawthorn, spring flowers, couplet calligraphy, lucky fruit, gold & jade, fireworks
- **Signs** are all New Year greetings (恭喜发财, 岁岁平安, 大吉大利…), most with a small English gloss
- **Interactions**: lanterns, the 福, the sky, every sign, the steamer, teapot, candied hawthorn, flowers, calligraphy brush, fruit trees, coin tree, firecrackers, rocket barrel, pagoda, and the drum (calls out a lion dance). `Space` tries something at random
- **Hints**: there is no instruction text. Things you haven't tried yet fidget and glint now and then; hovering makes them react. Trying everything sets off a finale
- **Adding one**: wrap the prop's geometry in `live(g, 'kind', pivot)`, then add its action to `acts` (motion lives in `updateHots`)
- **To tweak**: `shopConfigs` holds each shop's walls, roof, stall and sign text; `stalls` holds the stall models. Static scenery is merged per material by `bakeScenery()`, so anything animated must be added to `scene`, not `scenery`

### Street card music

The street card embeds the actual recording `cny/newyear.m4a` directly in `cny/street.html` as a base64 data URI (`<audio id="bgm">`, ~558 KB file → ~743 KB base64), so the page is still a single self-contained HTML file. No separate request or external asset is needed.

- **Playback**: starts at **0:10** (the section the card is based on), plays to the end (91.4 s), then loops back to 0:10; fades in over 0.6 s; volume 0.2 (quiet)
- **Autoplay**: tries to start immediately; if the browser blocks autoplay it starts on the first click/tap/key, like the synth sounds
- **Fallback**: if the recording can't be decoded (e.g. no AAC support), the card automatically falls back to the synthesised score loop (below), so music never disappears
- **Synth fallback score**: a 3/4 tune in **E♭ major** at **♩ = 120**, bars 6–18 (starting at the last bar of the first line of `Capture.PNG`, 13 bars = 19.5 s): plucked-string melody, "oom-pah-pah" bass root + three-note chord voicings, echo send
- **Click SFX** still come from Web Audio on top of the recording: lantern bell chimes, gong on the 福, firework pops/whooshes
- **HUD & 福**: header shows just 新年快乐 + signature (no subtitle line); the 福 glow/light is steady (no pulsing) with a fixed draw order so it never flickers — it only brightens on hover or when flipped
- To tweak: `BGM_START` / `BGM_VOL` for the recording; `MELODY`, `BAR_CHORDS`, `CHORD_VOICING`, `BASS_ROOT`, `TUNE_BEAT` for the fallback tune
