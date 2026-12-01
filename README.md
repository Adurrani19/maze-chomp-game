# Maze Chomp

A small, self-contained arcade maze game built with HTML, CSS, and vanilla JavaScript. It runs in a modern browser and has no package installs or build step.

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
- Collect the small dots for 10 points each.
- Collect a glowing corner token to freeze the chasers for 10 seconds. During that time, collisions do not cost a life, and the chasers return to their home positions.
- Clear the dots to advance. The maze refills and the chasers get faster each level.
- You have three lives. Reset at any time with **Reset game**.

## Settings

- **Number of chasers:** 1–6. Each chaser stays in its own patrol zone; three chasers get three separate lanes.
- **Your speed** and **Chaser speed:** adjustable sliders.
- **Maze design:** Classic, Mirror, Upside-down, or Mirror + upside-down.
- **Maze color:** choose the wall color.
- **All-time high score:** saved locally in the current browser on this device.

## Project files

- `index.html` — complete game source (markup, styles, game logic, and drawing code).

There are no external libraries, images, network calls, or build tools required.
