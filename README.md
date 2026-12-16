<div align="center">
  <img src="media/ghati-route.svg" alt="Animated route through the six landscapes of Ghati Drive, an India-inspired 24 km Eastern Ghats journey" width="100%">
  <p>
    <a href="https://ghati-drive.vercel.app/"><strong>PLAY THE LIVE BUILD</strong></a>
    &nbsp; · &nbsp; <a href="#the-route">Explore the route</a>
    &nbsp; · &nbsp; <a href="#development">Development</a>
    &nbsp; · &nbsp; <a href="FILMS.md">Film notes</a>
  </p>
  <p>
    <a href="https://ghati-drive.vercel.app/"><img src="https://img.shields.io/badge/PLAY-LIVE%20BUILD-cb8849?style=for-the-badge" alt="Play the live build"></a>
    <img src="https://img.shields.io/badge/PLATFORM-WEBGL%202-263f38?style=for-the-badge" alt="WebGL 2">
    <img src="https://img.shields.io/badge/ENGINE-THREE.JS-263f38?style=for-the-badge" alt="Three.js">
    <a href="LICENSE"><img src="https://img.shields.io/badge/LICENCE-MIT-263f38?style=for-the-badge" alt="MIT licence"></a>
  </p>
</div>

# Ghati Drive

### An Indian mountain-road experience. Built for the open web.

Take a fictional 24 km journey inspired by the landscapes of India's Eastern Ghats. From quiet lakeside roads and dense forests to high mountain passes and the coast, **Ghati Drive** brings six distinct landscapes together in one continuous, cinematic drive.

Choose one of three cars, explore without a clock, chase your own ghost, or take on five simulated rivals. The road is yours to discover.

> **24 km** · **6 landscapes** · **3 cars** · **3 drive modes** · **1 continuous route**

## The route

The Mahendragiri Run is an imagined route, not a recreation of a real-world road. Its landscapes, names and atmosphere draw inspiration from eastern India's mountain country.

| Distance | Region | Along the way |
| --- | --- | --- |
| 0–4 km | **Chitradhara Lake** | Lakeside road, long viaducts and an island fortress |
| 4–8 km | **Salvan Forest** | Waterfall, woodland creek and rock shelters |
| 8–12 km | **Kalinga Gram** | Harbour, footbridge and hillside villages |
| 12–16 km | **Niyamgiri Valley** | Upper valley, tunnels and the high bridge |
| 16–20 km | **Deomali Pass** | Cable cars, mountain roads and the observatory |
| 20–24 km | **Neelachal Coast** | Clifftop villages and the final run to Udaya Point |

Each region has its own visual character and landmarks. Use the Route menu to revisit locations; a clean time trial always begins at the start line.

## Choose your drive

| Mode | The experience |
| --- | --- |
| **Free Drive** | Explore the full route, discover landmarks, change cars and use cruise control. No clock, no pressure. |
| **Ghost Time Trial** | Run the point-to-point course against your saved personal-best ghost. Contact and recovery penalties count towards the result. |
| **Road Race** | Launch from a six-car grid and race five simulated opponents. Choose Club or Pro difficulty. This is a single-player race. |

Opponent cars use the same core vehicle simulation as the player. Their pace responds to the road, grip, braking and traffic around them.

## The garage

Three Kalinga Motors machines bring three distinct powertrains and driving personalities.

| Car | Powertrain | Character |
| --- | --- | --- |
| **Taranga S6** | Twin-turbo flat six | Broad torque and a traditional analogue instrument cluster |
| **Garuda R** | Naturally aspirated V10 | High-revving character, fast shifts and a digital race display |
| **Vajra 82** | Turbocharged V6 | Light, rear-led handling and mechanical instruments |

Choose paint, wheels and trim for each car. Personalisation is saved separately per vehicle.

## A world that responds

Ghati Drive is more than a car moving along a fixed track. Its world and vehicle systems respond continuously as the drive unfolds.

- **Vehicle simulation:** A 120 Hz simulation step coordinates power delivery, gearbox, steering, braking, suspension, tyre contact and vehicle motion.
- **Contact and damage:** Impacts can deform body panels, wear surfaces, damage glass and lamps, affect tyres and alter how the car behaves. Damage is an approximate real-time model, not a full engineering crash simulator.
- **Changing conditions:** Choose Changing, After Rain, Rain or Dry weather. Rain fronts, wet surfaces, standing water and road cover influence the drive.
- **Responsive sound:** Real-time synthesized engine, road, tyre, traffic and weather sounds are shaped by the car and its surroundings, with separate in-cabin acoustics.
- **A living landscape:** Forests, creeks, bridges, tunnels, villages, road furniture and mountain structures are arranged along the route, with the landscape streamed as you travel.

## Photo mode

Pause the simulation and compose a shot with seven viewpoints: chase, three-quarter, nose, driver, passenger, steering-wheel and centre-console cameras.

Drag to reframe. Use the mouse wheel or the plus/minus controls to zoom. Adjust aperture with **F**, set the focus target with **G**, then press **Enter** or choose **Save Photo** to export a PNG.

## First drive

**[Launch Ghati Drive](https://ghati-drive.vercel.app/)** in a current desktop browser. WebGL 2, graphics acceleration and gzip decompression are recommended. The first launch loads the landscape and compiles shaders; the game begins when the first frame is ready. Browser audio starts after your first input.

Press **W** to set off. Press **Esc** to open the menu, where you can change car, route, camera, controls, settings and drive mode.

### Keyboard controls

| Key | Action |
| --- | --- |
| **W** / **↑** | Accelerate |
| **S** / **↓** | Brake and reverse |
| **A D** / **← →** | Steer |
| **Space** | Handbrake |
| **Z** / **X** | Shift down / up when Paddles is selected |
| **C** | Cycle camera views |
| **Q** / **E** / **B** | Look left / right / behind |
| **R** | Recover and repair |
| **V** | Toggle cruise control in Free Drive |
| **M** / **N** | Toggle sound / change music |
| **H** / **F** | Toggle instruments / fullscreen |
| **P** | Open or close Photo mode |
| **Esc** | Pause or go back |

A standard gamepad is supported: the left stick steers, triggers accelerate and brake, the right stick looks around, and the face buttons and bumpers control handbrake, camera and gear shifts. Touch controls appear on touch devices; landscape orientation gives more room to steer.

### Settings, saves and performance

- **Graphics:** Auto is the default. Low, Medium, High, X-High and Ultra presets are also available.
- **Resolution:** Adaptive adjusts internal shading and selected rendering workloads while driving. Fixed keeps the selected preset's pixel budget and can be more demanding.
- **Driving preferences:** Change speed units, gearbox, camera, audio, weather and other options from the Settings menu.
- **Local saves:** Preferences, previous times and a Free Drive bookmark are stored in the current browser profile. The live website and a locally opened portable file have separate browser saves.

## Development

Ghati Drive is built with **Three.js**, **WebGL 2** and **Vite**. The source archive includes runtime code, editable Blender scenes, procedural geometry and sound scripts, tests and film tools. Generated builds, dependencies, temporary captures and external music files are not included.

### Technology and creative tools

| Area | Tools |
| --- | --- |
| Real-time 3D | Three.js 0.180.0, WebGL 2 |
| Build and development | Vite 7, JavaScript modules, Node.js |
| 3D modelling and scene authoring | Blender 5.2 |
| AI-assisted development workflow | Astra 5.3 |

The project builds on an open-source foundation originally developed by [Leonxlnx](https://github.com/Leonxlnx), which provided the starting point for the expanded Ghati Drive experience.

### Requirements

- Node.js **22.22** or a compatible recent Node.js release.
- A current browser with WebGL 2 for playing the game.
- On Windows PowerShell, use `npm.cmd` if the `npm` command is restricted by the shell execution policy.

### Run locally

From the project root:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite.

### Build

```sh
npm run build
```

Creates the static website in `dist/`.

To build a standalone offline edition:

```sh
npm run portable
```

This creates `play/GhatiDrive.html`, a single-file build containing the game code, geometry, surfaces, music and gallery images. It can be copied to another computer and opened in a compatible browser.

### Tests and verification

Run the core test suite and route/portable checks:

```sh
npm test
npm run verify:route
npm run verify:portable
```

Additional checks:

```sh
node tools/check-canopy.mjs
node tools/check-signs.mjs long
node tools/check-audio.mjs --quick
```

- `npm run verify:shaders` requires the Khronos `glslangValidator` executable on `PATH` or in `GLSLANG_VALIDATOR`.
- Optional browser checks use Google Chrome and Playwright.
- `node tools/drive-check.mjs` tests the offline build silently. Set `WEBSITE` to a hosted game URL to check a deployed build.

<details>
  <summary><strong>World editing and technical notes</strong></summary>

  - The editable Blender scenes contain the three player cars. `art/Lampglass.blend` stores lamp optics and `art/Cockpits.blend` contains the three interiors. The corresponding Python scripts construct meshes in metres; Blender 5.2 was used for the authored assets.
  - `src/route.js` defines the road and terrain. The landscape worker streams 80 m packets. `src/renderer.js` coordinates lighting, road reflections, cabin mirrors and camera views. `src/fidelity.js` defines the graphics presets.
  - `src/drive.js` advances the vehicle simulation. `src/damage-core.js` computes panel deformation. `src/contact-trails.js` follows tyre contact positions. `src/engine.js` connects the real-time synthesizers to the AudioWorklet.
  - `src/instrument-type.js` contains the vector instrument legends. `src/cockpit-dials.js` draws the working instruments. `public/plates/` contains the Photo mode gallery images.
  - After changing the route, regenerate affected terrain tables with `node tools/crinale.mjs`, `node tools/riva.mjs` and `node tools/relief.mjs`. Recheck pre-positioned props and bridges.
  - Scripts in `art/` list their own tool requirements. Some surface and music generators use a separate Python environment with NumPy, Pillow, SciPy, Numba, ModernGL or FFmpeg. These are not needed to play the game or build from the included assets.

  To regenerate the cabins, run these commands in a working copy. They recreate the editable scene and runtime export from the scripts, replacing manual edits to those outputs:

  ```sh
  node tools/cockpit-layout.mjs
  blender -b --factory-startup --threads 1 --python-exit-code 1 --python art/cockpit.py --
  ```

  The shipped Sites deployment uses the same content with an additional lossless geometry-packing step. `tools/site-static.mjs` expects a separately initialized Sites checkout. `tools/check-site.mjs` verifies unpacked model and asset hashes against `dist/`. A standard static web server can serve the regular `dist/` output directly.
</details>

## Films

The 40-second trailer features all three cars, race cameras, a staged guardrail impact driven by the collision solver, the mountain pass and the coastal road. The revised 30-second car cut has its own soundtrack. See [Film workflow](FILMS.md) for reproduction instructions and the required music credits. Include the relevant track credit and links when sharing either film.

## Licence and third-party notices

The game code, project-authored assets, procedural generators and Blender scenes are released under the [MIT licence](LICENSE). The two separately licensed film tracks are not bundled; see [FILMS.md](FILMS.md) for their individual terms and credits.

Three.js and other libraries retain their own licences. The Three.js licence is included in the offline HTML, the hosted page and `THREE-LICENSE.txt` in the source kit.
