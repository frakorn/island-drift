# Island Drift

A 3D arcade racing game that runs in the browser. Three laps of a coastal circuit on a Mediterranean island, four opponents, and a nitro tank you fill by drifting.

![Island Drift gameplay: a red sports car chasing four opponents along the coast](docs/screenshot.jpg)

> **Note:** the in-game text is in Italian. The whole interface is styled after Italian road signs.

## Features

- **Drift to earn nitro**: sliding through corners fills the tank, and the nitro raises both acceleration and top speed
- **4 opponents** named after Mediterranean winds (Bora, Maestrale, Libeccio, Scirocco), with three difficulty levels: *Facili*, *Normali*, *Tosti*
- **5 car colors** and two camera views, chase and in-car
- **Procedural island**: terrain, road, cars, sky and textures are all generated in code, with no image or model files
- **Synthesized audio**: engine, tires, wind and beeps come from the Web Audio API
- **Keyboard and touch controls**, with layouts for portrait and landscape phones
- **Adaptive quality**: resolution, shadows and grass are reduced automatically on slower devices
- **Saved locally**: best lap per difficulty, car color, difficulty and audio setting are kept in `localStorage`

## Play

Clone the repository and open `index.html` in a modern browser with WebGL. There is nothing to install or build.

```bash
git clone https://github.com/frakorn/island-drift.git
```

You can also serve the folder over HTTP, which is handy for playing on a phone on the same network:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

### Publish on GitHub Pages

The game is a static site, so GitHub Pages can host it as is:

1. Go to **Settings → Pages**.
2. Set **Source** to *Deploy from a branch*, then pick `main` and `/ (root)`.
3. The game will be served at `https://frakorn.github.io/island-drift/`.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Accelerate | `↑` or `W` | Automatic |
| Brake / reverse | `↓` or `S` | *Freno* button |
| Steer | `←` `→` or `A` `D` | Slide your left thumb |
| Drift | `Space` | *Derapa* button |
| Nitro | `Shift` or `N` | *Nitro* button |
| Back on track | `R` | Pause menu |
| Change camera | `C` | Pause menu |
| Pause | `P` or `Esc` | Pause button |
| Mute | `M` | Speaker button |

## Driving tips

- You start with the nitro tank at 40%.
- Hold drift while steering at speed. The wider the slide, the faster the tank fills.
- Drifting costs some speed, so save it for the corners and use the nitro on the straights.
- Grass slows you down. Falling into the sea or going too far off course puts you back on the track.

## Project structure

```
index.html            The whole game: HTML, CSS and JavaScript
three.min.js          three.js r128, bundled locally
docs/screenshot.jpg   Image used in this README
```

The script in `index.html` is split into commented sections (in Italian). Useful starting points:

| Section | What it contains |
|---|---|
| `circuito` | Control points of the track |
| `terreno` | Island shape and ground |
| `automobili` | Car model, colors and opponents |
| `comandi` | Keyboard and touch input |
| `fisica` | Lap count, car handling and opponent AI |
| `gara` | Race flow, results and menus |

## Credits

- 3D rendering: [three.js](https://threejs.org/) r128, MIT License
- Font: [Overpass](https://fonts.google.com/specimen/Overpass), SIL Open Font License, loaded from Google Fonts. Without a connection the game falls back to a system font.
