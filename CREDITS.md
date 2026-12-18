# High Guard site – audio credits

## Music

The background music is by [Scott Buckley](https://www.scottbuckley.com.au/), used under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). The files were re-encoded to 128 kbps MP3 and leading/trailing silence was trimmed for looping; the music itself is unchanged.

| File | Track | Credit |
|---|---|---|
| music.mp3 | Sentinel (main site background music) | 'Sentinel' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au |
| officers-music.mp3 | Legionnaire (2022 Remaster) (Officer Manual background music) | 'Legionnaire' by Scott Buckley - released under CC-BY 4.0. www.scottbuckley.com.au |

## Sound effects

The sound effects were made from scratch for this site with Python (numpy/scipy) by procedural synthesis. There are no samples or third-party recordings in them. They are original work, dedicated to the public domain under CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/).

| File | What it is |
|---|---|
| sword-hit.wav | Blade scrape + uneven (non-harmonic) steel shimmer, light thud |
| shield-slam.wav | Trailer-style BRAAM impact: 60→30 Hz sub drop, 80–150 Hz body, saturated saw brass, rumble tail, metal clang layer |
| ui-hover.wav | Menu hover tick |
| ui-click-v3.wav | Bright two-note rising menu-select blip (A6→E7, 170 ms), synthesized with numpy/scipy, CC0 |
| officers-unlock.wav | Officer Manual unlock fanfare: ascending D major horn/chime flourish (D4 → F#4 → A4, landing on a D major chord with high shimmer), 1.3 s |
| clang-fallback.js | Base64 copies of the sfx (fallback only) |

Generator script: vanguard-art-kit/audio/gen_audio.py
