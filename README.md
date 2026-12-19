# G0652: Ceramic Anemometer

G0652 is a browser-only 2D survival platformer set in an ancient pottery kiln. Traverse two ceramic chambers, tune cup rotors, equalize wind towers, pair polarity blocks into bridges, and survive thermal hazards.

## Launch

Double-click `index.html` and open it directly in a modern browser. The game uses no server, backend, build step, package manager, `fetch()`, or external assets. All rendering and audio are generated locally with Canvas and Web Audio API.

## Project structure

- `index.html` — direct-launch document and responsive Canvas shell.
- `style.css` — kiln-themed responsive layout, 16:9 viewport, and presentation styling.
- `game.js` — state manager, fixed-step loop, input, player physics, levels, collision, rotors, gauges, polarity bridges, thermal hazards, checkpoints, HUD, audio, menus, tutorial, persistence, pause, victory, and failure states.

## Controls

- **A / Left Arrow** — move left
- **D / Right Arrow** — move right
- **Space / W / Up Arrow** — jump
- **Q / E** — rotate a nearby ceramic rotor counterclockwise / clockwise
- **R** — restart current level; **N** — advance after victory
- **Escape** — return to menu / pause context
- **M / V** — music / sound effects on or off
- **[ / ]** — master volume down / up
- **, / .** — music volume down / up
- **Mouse, touchpad, or pointer** — interact with interface buttons

## Tutorial

The first launch opens the 14-step interactive tutorial before gameplay. Use Next, Previous, Skip Tutorial, or Start Game. It demonstrates movement, rotors, gauges, polarity blocks, bridges, thermal cracks, and survival. Press **T** to replay it.

## Levels

### Level 1 — Introductory Pottery Kiln Chamber

A guided two-node chamber with safe, inactive crack demonstrations. Equalize its towers, pair the introductory opposite-polarity blocks, cross the first stable bridge, and reach the exit.

### Level 2 — High-Pressure Kiln Finale

A larger vertical chamber with three wind towers, multiple rotor targets, four polarity blocks requiring two pairings, moving platforms, and faster thermal crack cycles. Balance every tower, activate every bridge, survive the heat, and reach the final exit.

## Core mechanics

- Rotor angle determines deterministic wind-speed readings.
- Gauges are balanced within a small alignment tolerance.
- Positive and negative blocks can be pushed together.
- Opposite polarities lock and create solid bridge platforms; same polarities reject with feedback.
- Thermal cracks warn before entering their active damage phase.
- Checkpoints update during traversal and respawn the player safely after a fall or thermal hit.
- Exits remain locked until that level's required objectives are complete.

## Persistence and compatibility

Completed levels, unlocked levels, and audio settings use safe `localStorage` access and continue to work if storage is unavailable. The Canvas uses a fixed 960×540 logical coordinate system, device-pixel-ratio rendering, responsive 16:9 scaling, pointer coordinate normalization, focus-loss key clearing, and page-scroll prevention.
