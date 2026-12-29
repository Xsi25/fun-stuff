# 🏮 Chinese New Year Street Card (Three.js)

**Live: https://xsi25.github.io/fun-stuff/**

[`index.html`](./index.html) is a single-file 3D night market leading to a gate (牌楼) with a 福 sign, a pagoda behind it and fireworks above. Three.js r169 loads from a CDN; all scenery is generated in code.

- **Eight shops, eight trades**: dumplings, tea, candied hawthorn, spring flowers, couplet calligraphy, lucky fruit, gold & jade, fireworks
- **Signs** are all New Year greetings (恭喜发财, 岁岁平安, 大吉大利…), most with a small English gloss
- **Interactions**: lanterns, the 福, the sky, every sign, the steamer, teapot, candied hawthorn, flowers, calligraphy brush, fruit trees, coin tree, firecrackers, rocket barrel, pagoda, and the drum (calls out a lion dance). `Space` tries something at random
- **Hints**: there is no instruction text. Things you haven't tried yet fidget and glint now and then; hovering makes them react. Trying everything sets off a finale
- **Adding one**: wrap the prop's geometry in `live(g, 'kind', pivot)`, then add its action to `acts` (motion lives in `updateHots`)
- **To tweak**: `shopConfigs` holds each shop's walls, roof, stall and sign text; `stalls` holds the stall models. Static scenery is merged per material by `bakeScenery()`, so anything animated must be added to `scene`, not `scenery`

## Music

The street card embeds the actual recording `cny/newyear.m4a` directly in `index.html` as a base64 data URI (`<audio id="bgm">`, ~558 KB file → ~743 KB base64), so the page is still a single self-contained HTML file. No separate request or external asset is needed.

- **Playback**: starts at **0:10** (the section the card is based on), plays to the end (91.4 s), then loops back to 0:10; fades in over 0.6 s; volume 0.2 (quiet)
- **Autoplay**: tries to start immediately; if the browser blocks autoplay it starts on the first click/tap/key, like the synth sounds
- **Fallback**: if the recording can't be decoded (e.g. no AAC support), the card automatically falls back to the synthesised score loop (below), so music never disappears
- **Synth fallback score**: a 3/4 tune in **E♭ major** at **♩ = 120**, bars 6–18 (starting at the last bar of the first line of `Capture.PNG`, 13 bars = 19.5 s): plucked-string melody, "oom-pah-pah" bass root + three-note chord voicings, echo send
- **Click SFX** still come from Web Audio on top of the recording: lantern bell chimes, gong on the 福, firework pops/whooshes
- **HUD & 福**: header shows just 新年快乐 + signature (no subtitle line); the 福 glow/light is steady (no pulsing) with a fixed draw order so it never flickers — it only brightens on hover or when flipped
- To tweak: `BGM_START` / `BGM_VOL` for the recording; `MELODY`, `BAR_CHORDS`, `CHORD_VOICING`, `BASS_ROOT`, `TUNE_BEAT` for the fallback tune

## Run it locally

```bash
python -m http.server 8123
# then open http://localhost:8123/
```

GitHub Pages serves the root of `main`. The earlier Christmas snow globe card is in the git history: `git show 4e436aa:index.html`.
