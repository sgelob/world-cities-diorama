# World Cities Diorama

Floating low-poly dioramas of city centres, built entirely in code with [three.js](https://threejs.org/) (r147), in the spirit of the [`webgl_animation_keyframes`](https://threejs.org/examples/#webgl_animation_keyframes) example. There are no model files: every building, bridge and tram is made from basic geometry at load time, and all movement (trams, boats, cars, birds, clouds) runs on `THREE.AnimationClip` keyframe tracks.

| City | File | Highlights | Extra toggle |
| --- | --- | --- | --- |
| Torino | [`torino.html`](torino.html) | Mole Antonelliana with Merz's Fibonacci numbers at night, Via Po porticoes, Gran Madre, Superga, tram line 13 | — |
| Milano | [`milano.html`](milano.html) | Duomo with its 135 spires and the Madonnina, Galleria, La Scala, Castello Sforzesco, Palazzo Borromeo, Navigli, Porta Nuova, Ventotto trams on the ring | Nebbia (fog) |
| Rīga | [`riga.html`](riga.html) | St. Peter's, the Cathedral, House of the Blackheads, Three Brothers, Vanšu bridge, Castle of Light, Central Market | Sniegs (snow) |
| Москва | [`moscow.html`](moscow.html) | Kremlin walls and towers with ruby stars, St. Basil's, Red Square, GUM, Zaryadye, Christ the Saviour, Spasskaya clock on real Moscow time | Снег (snow) |

## Running

Each city is a single self-contained HTML file. Open [`index.html`](index.html) or any city file in a browser, or serve the folder with any static server (GitHub Pages works as is). three.js and the fonts load from public CDNs (jsDelivr and Google Fonts), so an internet connection is needed.

## Controls

- Drag to orbit, scroll or pinch to zoom.
- Time of day: day, dusk, night (windows, lamps and landmark lighting switch on after dark).
- Fly to: a list of landmarks; click one, or its label in the scene, to move the camera there.
- Pause, Orbit (slow auto-rotate) and Labels toggles.

## Notes

The layouts are simplified and compressed so a whole centre fits on one island: distances are shortened, some streets are straightened, and heights are scaled for legibility. The models are stylised impressions of the landmarks, not surveys.

## License

[MIT](LICENSE). three.js is also MIT-licensed and is loaded from a CDN, not bundled.
