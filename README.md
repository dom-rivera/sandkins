# 🏖️ Sandkins

A 3D sandcastle-building game for kids, playable right in the browser — no install, no app store. Built with [Three.js](https://threejs.org/), running entirely client-side.

**🎮 Play it live:** https://dom-rivera.github.io/sandkins/

---

## What is it?

Sandkins lets kids build, decorate, dig, and draw on a fully 3D beach — stack sand as high as they want, dig deep enough to hit water, paint the sand any color, and fill the beach with wandering people, dogs, crabs, and birds.

Designed for ages 3 and up, and built to run smoothly on phones, tablets, iPads, and desktop — Android, iOS, and Windows included.

## Features

- 🏰 **Build** — 6 sand shapes (mound, block, tower, turret, spire, wall), stackable with no height limit
- 🐚 **Decorate** — flags, people, dogs, crabs, birds, starfish, shells, and palm trees
- 🚶 **Wandering characters** — people, dogs, crabs, and birds placed on the sand roam the beach on their own
- 🪏 **Shovel** — dig anywhere on the beach; dig deep enough and you hit the water table, creating pools, wells, or rivers to the sea
- 🪵 **Stick** — draw thin lines and pictures directly in the sand
- 🎨 **Paint & color** — 8 preset sand colors plus a full custom color picker, and a size control (S/M/L) for every tool
- 🧽 **Erase & undo** — remove pieces, smooth dug sand back flat, or undo your last action
- 🔊 **Sound** — procedurally generated build, dig, splash, and ambient wave sounds (no audio files, all Web Audio API)
- 📱 **Cross-platform optimized** — adaptive rendering quality, touch/pen/mouse support, safe-area handling for notches, and battery-saving pause when backgrounded

## Controls

| Action | How |
|---|---|
| Place a piece | Tap the sand |
| Spin the camera | Drag |
| Zoom | Pinch or scroll |
| Dig / draw | Select Shovel or Stick, then drag on the sand |
| Paint / erase | Select the tool, then tap or drag |

## Tech stack

- [Three.js](https://threejs.org/) (r128) for 3D rendering
- Vanilla JavaScript — no build step, no dependencies to install
- Web Audio API for all sound effects (synthesized, not sampled)
- Single self-contained `index.html` file

## Running locally

No build process needed. Just clone the repo and open the file:

```bash
git clone https://github.com/dom-rivera/sandkins.git
cd sandkins
open index.html   # or double-click it in your file browser
```

## Deployment

This project is deployed with [GitHub Pages](https://pages.github.com/), serving directly from the `main` branch. Any push to `main` updates the live site within a minute or two.

## License

**All Rights Reserved.** See [LICENSE](./LICENSE) for details. This code may not be copied, modified, or redistributed without express written permission.

## Credits

Made by **[dom-rivera](https://github.com/dom-rivera)**

© 2026 dom-rivera. All Rights Reserved.
