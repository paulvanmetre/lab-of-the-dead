# 🧟 LAB OF THE DEAD

A kid-friendly 3D zombie-escape RPG (no gore), RuneScape-style. Explore a lab from a
central lobby, search the furniture for keys and a crowbar, solve a keypad puzzle, dodge
wandering zombies (climb a bookcase or whack them with the crowbar to daze them), and
escape.

**▶ Play:** https://paulvanmetre.github.io/lab-of-the-dead/

*By: Owen and Paul*

## Controls
- **W A S D** — move (relative to the camera)
- **← →** rotate camera, **↑ ↓** tilt
- **E** — search / pick up / use a door
- **Space** — climb on / off a bookcase
- **F** — swing the crowbar (after you find it) to daze nearby zombies

## How to play
From the **Lobby**, three rooms branch off — Room 1 (north, open), Room 2 (east, needs
Key 1), Room 3 (south, needs Key 2). Find all **3 keys** and the **crowbar**, then bring
them back to the **Spawn** room to open the exit. Read the journal pages you find for hints.

## Tech
Single self-contained `index.html` — HTML5 + [Three.js](https://threejs.org/) (loaded
from a CDN), no build step. Just open the file in a browser, or serve the folder
statically (`node serve.js` runs a tiny local server on port 8099). `index-2d-backup.html`
is the original 2D version.
