# Glow Maze 3D

A neon arcade maze game in 3D, playable on a computer or a phone. Steer Glim, the little hover-drone, through the maze and clear every dot. Avoid the glitch bots, and grab a pink orb to turn the tables and hunt them down.

by Jonas Lund 2026

## Controls
| | Keyboard | Game controller | Phone |
|---|---|---|---|
| Move | Arrow keys / WASD | D-pad or left stick | Swipe anywhere or use the on-screen pad |
| Choose a menu button | Arrow keys | D-pad or left stick | Tap it |
| Start / confirm | Enter / Space | A (Cross) | Tap PRESS START |
| Exit to game selector (start screen) | Choose or click EXIT GAME | B (Circle), or choose EXIT GAME and press A | Tap EXIT GAME |
| Pause | P / Esc | Start (Options) | ❚❚ button |
| Camera (arcade / chase) | C | Y (Triangle) | ◎ button |
| Sound | M | Back (Share) | ♪ button |
| Graphics (high / fast) | G | X (Square) | HD button |

Any standard USB or Bluetooth controller works (Xbox, PlayStation, Switch Pro, 8BitDo…), with rumble where supported.

## Features
- 3D neon look built with three.js: perspective arcade camera with a swooping stage intro, chase camera, glossy walls with real shadows, a mirror-polished floor, starfield sky, drifting light dust, light trails, floor ripples, anti-aliasing and a cinematic finish (vignette, subtle film grain, power-mode tint)
- Graphics quality switch (HD button / G): High for computers, Fast for phones and older machines
- Detailed characters: Glim the hover-drone (visor face, thrusters, banking turns) and 4 unique glitch bots (Spike, Prism, Rotor, Halo) with expressive eyes
- Each bot has its own hunting style, scatter/chase phases, and power orbs with combo scoring (200 / 400 / 800 / 1600)
- Relaxed opening stages (slow, wandering bots), then difficulty rises each stage; endless stages with rotating neon color themes
- Bonus gems, 5 lives plus an extra life at 10,000 points, high score saved in the browser
- Chip-tune sound effects, particles and screen shake

## Publish on GitHub Pages
1. Create a new public repository on GitHub, e.g. `glow-maze`.
2. Upload `index.html` (and this `README.md`) to the root of the `main` branch.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick `main` and `/ (root)`, and save.
4. After a minute the game is live at `https://<your-username>.github.io/glow-maze/`.

Tip: on a phone, open the link and use *Add to Home Screen* for a full-screen, app-like experience.

## Notes
- Everything is in the single `index.html`. three.js and the pixel font load from CDNs, so an internet connection is needed.
- To play locally, serve the folder with any static server (e.g. `python3 -m http.server`) and open `http://localhost:8000`.
