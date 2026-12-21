# Map Generation Algorithms
An interactive, visual guide explaining how procedural map generation algorithms work in video games. Built as a lightweight static page with no frameworks or build tools required.

## Algorithms Covered
* **Binary Space Partitioning (BSP)** — Recursively splits a rectangular map into smaller "leaves," builds rooms inside them, and connects the rooms with corridors.
* **Drunkard's Walk** — Simulates a walker stepping randomly in four directions from the center to carve organic, cave-like layouts.
* **Prim's Algorithm** — Starts from a solid grid of walls and carves a loop-free ("perfect") maze by tracking and testing frontier walls.

## Interactive Features
* **Step-by-step animations** with **Replay Steps** and a **Speed slider (`0.25x` – `4x`)** for every algorithm.
* **Drunkard's Walk parameters:** Set custom **Target Carved Tiles** (`1–2304`) and **Max Steps** (`1–100000`).
* **Prim's start position control:** Choose **Random**, **Center**, or **Click on Canvas** (with a hover preview showing which cell you'll pick).
* **Color-coded maze carving:** Watch candidate frontier walls (amber), active carvings (green), and skipped walls rejected to prevent loops (red).

## Run Locally
No dependencies or setup needed:

```bash
git clone https://github.com/Robin-Yazilim/HackClubExplorables.git
cd HackClubExplorables
```

Open `index.html` directly in your browser.

## Tech Stack
* HTML5 `<canvas>` & CSS3
* Vanilla JavaScript
* Google Fonts (*Press Start 2P* & *JetBrains Mono*)

## Inspiration
Inspired by [Parable of the Polygons](https://ncase.me/polygons/) by Vi Hart + Nicky Case.
