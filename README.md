# Maze Chomp

A self-contained arcade maze game built with HTML, CSS, and vanilla JavaScript. Choose a first-person corridor view or a classic overhead third-person view. The first-person view has taller barriers, a wider field of view, and a local map showing your direction and nearby chasers. First-person steering moves you one tile as soon as you choose a direction, then continues at your selected speed. Turns do not pause movement. It runs in a modern browser without package installs or a build step.

## Run it on your device

### Open directly

Open `index.html` in a browser. The game works offline. Your all-time high score is saved in that browser's local storage.

### Optional local web server

From this folder, run:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000> in your browser. Press `Ctrl+C` in the terminal to stop the server.

## How to play

- Move with the arrow keys or **W A S D**. On a touch screen, use the on-screen direction pad.
- The middle-row tunnel wraps you from one side of the maze to the other.
- Choose a maze size from 17 × 17 to 33 × 33 tiles with the Maze size slider.
- In first-person view, use the mini-map to check your position, facing direction, and nearby chasers. Each direction press turns and moves one tile immediately; continued movement follows at your selected speed.
- Collect the small dots for 10 points each.
- Collect a glowing corner token to make chasers flee and become edible for 10 seconds. Eating a chaser returns it to its home corner and keeps it out for 10 seconds.
- Use **Shoot** (or the space bar) once per level. A hit sends a chaser to its home corner and stuns it for 3 seconds. The shot is consumed even if it misses.
- Clear the dots to advance. The maze refills, your shot renews, and the chasers get faster each level.
- You have three lives. Reset at any time with **Reset game**.

## Settings

- **Number of chasers:** 1–6.
- **Chaser behavior:** keep chasers in evenly divided patrol zones, or let them all pursue you across the maze. With three chasers, zone mode uses three separate lanes.
- **Chase difficulty:** adjusts pursuit accuracy from Easy to Expert. During power mode, every chaser always tries to flee.
- **Camera view:** first-person Pac-Man view or classic overhead third-person view. Your choice is saved in this browser.
- **Player avatar:** Pac-Man, a rocket ship, or an animated running stick figure. Pac-Man continuously opens and closes its mouth. The avatar choice is saved in this browser.
- **Your speed** and **Chaser speed:** adjustable sliders.
- **Maze size:** adjust each side from 17 to 33 tiles.
- **Maze design:** Classic, Mirror, Upside-down, or Mirror + upside-down.
- **Maze color:** choose the wall color.
- **All-time high score:** saved locally in the current browser on this device.

## Project files

- `index.html` — complete game source (markup, styles, game logic, and drawing code).

There are no external libraries, images, network calls, or build tools required. The game logic uses a tile grid; the canvas renders either an overhead board or a first-person corridor view.
