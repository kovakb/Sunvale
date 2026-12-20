# Sunvale

Sunvale is a first-person voxel sandbox in a single HTML file. Explore a wooded valley, dig through layers of stone, or build a bridge across the winding river.

**GPT-6.3 Astra built Sunvale in 6 minutes and 42 seconds for only $0.727.**

## Play locally

1. Download [index.html](./index.html) using GitHub’s **Download raw file** button.
2. Open the file in a desktop browser with WebGL 2 support.
3. Click **Play** to capture the mouse and enter the valley.

No installation or build step is required. The game loads [Three.js](https://threejs.org/) and `PointerLockControls` from jsDelivr, so you’ll need an internet connection when opening it.

**World edits last until you reload or close the page.** Pausing keeps your changes intact.

## Controls

| Action | Input |
| --- | --- |
| Move | W, A, S, D |
| Look around | Mouse or arrow keys |
| Jump / swim up | Space |
| Sprint | Hold Shift while moving |
| Break a block | Left-click |
| Place a block | Right-click |
| Select a block | 1–7 or mouse wheel |
| Pause | Esc |

If your browser blocks mouse capture, click and drag to look around. The menu also has sound and full-screen toggles.

## Building

Aim at a block within **five blocks** of you. A wireframe marks the target. Right-click to place the selected block against the face you’re looking at. Bedrock is unbreakable, and you can’t place blocks inside your character.

The hotbar holds grass, dirt, stone, wood logs, cobblestone, wood planks, and sand, in that order.

## How it works

All game logic, styles, and procedural artwork live in [index.html](./index.html).

- **Terrain:** Layered sine waves shape a 112 × 112 valley with a 24-block height limit. A fixed seed gives you the same starting landscape on each load.
- **Rendering:** Three.js draws exposed block faces in 16 × 16 chunks. Editing a block rebuilds only the affected chunks.
- **Textures:** The Canvas API draws 16 × 16 pixel tiles at startup. Nearest-neighbor filtering keeps the edges crisp.
- **Physics:** A fixed 120 Hz simulation handles movement, gravity, and collisions between the player’s bounding box and the voxel grid.
- **Targeting:** A ray travels from the crosshair through the voxel grid to find the first solid block and the face it hit.
