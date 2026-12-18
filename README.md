# Maze Chomp

Maze Chomp is a browser arcade game inspired by Pac-Man. Collect dots, avoid or catch chasers, and clear each maze to advance. It is a small, self-contained web project built with HTML, CSS, and vanilla JavaScript.

## Run the game

Open `index.html` in a current web browser. No installation, build step, server, external library, or internet connection is required. The all-time high score is stored in the browser's local storage on that device.

For a local web server, open a terminal in this folder and run:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000>. Python is only used for this optional static file server; the game itself is HTML, CSS, and JavaScript.

## Controls

- Use the arrow keys or **W A S D** to move. Touch screens have an on-screen direction pad.
- In first-person mode, a direction press immediately turns and moves one tile. Continued movement follows the speed slider.
- Press **Space** or **Shoot** to fire the once-per-level shot.
- Use **Reset game** to restart a run.

## Gameplay and settings

- Collect the small dots for 10 points each. Clear all dots to advance to another level; the maze refills and the chasers speed up slightly.
- You start with three lives. A collision costs one life unless a power token is active.
- Four glowing corner tokens activate 10 seconds of power. Chasers flee and can be eaten; an eaten chaser returns to its home corner and is stunned for the rest of the power period.
- The shoot action is available once per level. A hit sends a chaser home and stuns it briefly.
- The middle-row tunnel wraps between the left and right edges.
- Settings include 1–6 chasers, patrol zones or all-chase behavior, five pursuit difficulty levels, player and chaser speed sliders, four maze layouts, maze color, three player avatars, two camera views, and a maze-size slider (17–33 tiles per side).
- Patrol mode keeps chasers in evenly divided maze zones. First-person mode shows the corridor and a mini-map; overhead mode shows the entire maze.
- The all-time high score is saved in browser local storage, so it is specific to the browser and device used.

## How the code is organized

`index.html` contains the complete application:

- **HTML** defines the game canvas, score/lives display, settings, buttons, and mobile controls.
- **CSS** defines the responsive page layout and visual theme.
- **JavaScript** generates the maze, tracks dots/tokens/lives/score/levels, moves and steers the player, updates chaser behavior, handles collisions and shooting, saves the best score, and renders both views on a canvas.

There is no Java or Python game source. There are no external images or libraries. The maze uses a generated tile grid; the first-person corridor is drawn in canvas rather than using a 3D engine.

## Project files

- `index.html` — full runnable game source.
- `README.md` — project description and run guide.
- `PROMPTS.md` — prompts from the project conversation, in order.
