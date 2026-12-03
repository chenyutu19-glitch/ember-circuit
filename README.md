# EMBER CIRCUIT — Top-Down Racing · make.fun bounty "Make the best racing game"

[![make.fun](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)
[![rank](https://make.fun/badge/best-racing-game-20261202-2000/chenyutu19-glitch/ember-circuit/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)
[![reward](https://make.fun/badge/best-racing-game-20261202-2000/chenyutu19-glitch/ember-circuit/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)

An original top-down circuit racer, built from scratch in a single HTML
file — no libraries, no assets, no network. Open `game/index.html` in a
desktop browser and play offline.

## How to play

- **Drive:** Arrow keys / WASD — up accelerates, down brakes and reverses,
  left/right steer.
- **Start / restart:** click or Enter to start, R to restart.
- **Pause:** P · **Mute:** M.

Three laps against two AI rivals (AZURE and JADE) on a closed-loop
circuit. The chequered line only counts a lap after you have passed all
8 checkpoints in order — no cutting across the infield.

- **Track:** a closed Catmull-Rom loop with white edges, dashed centre
  line, trees and grass around it. The grass is slow: run wide and your
  top speed drops from 236 km/h to about 80 km/h.
- **Rivals:** two AI cars follow the racing line with a standing start,
  slightly different pace, and a bit of wobble. Bump one and you lose
  speed; go around them instead.
- **HUD:** lap counter (LAP 2/3), live position (POS 2/3), total time,
  speedometer in km/h with a speed bar, current / last / best lap times,
  and a live minimap with every car on it.
- **Feel:** 3-2-1-GO countdown, skid marks and tyre smoke when you slide,
  dust when you run off, a "FINISH!" roll past the line, and a results
  screen with every lap time. Synthesised WebAudio engine hum that rises
  with speed — no audio files. Best total time is saved in localStorage.

## Files

| Path | What it is |
| --- | --- |
| `game/index.html` | The whole game: HTML + CSS + JS in one file (~27 KB of script). |
| `main.ts` | Grader entrypoint: validates the game + screenshots, copies them to `$MAKEFUN_OUTPUT_DIR`, writes a deterministic `manifest.json` (sha256 of every file). Run it with `node main.ts`. |
| `screenshots/shot-1-title.png` | Title screen: the circuit, the grid, the chequered line. |
| `screenshots/shot-2-race.png` | Lap 2, 213 km/h, duelling AZURE and JADE, skid smoke behind the car. |
| `screenshots/shot-3-finish.png` | Crossing the chequered line: FINISH!, lap 3/3, POS 1/3, 177 km/h, total 0:23.63. |
| `screenshots/shot-4-results.png` | Results: laps 9.33 / 7.63 / 6.67, total 0:23.63, NEW BEST TOTAL. |
| `tools/drive_game.js` | Local play-test driver: runs the real game code in Node with a stub DOM/canvas, autopilot plays a full 3-lap race, records every draw call. |
| `tools/render_shots.py` | Re-renders the recorded draw calls into the PNGs in `screenshots/`. |
| `TRANSCRIPT.md` | Build log + an honest note on how the screenshots were made. |

## How the screenshots were made (honest note)

This machine has no usable headless browser (the bundled Chromium refuses
to start outside the browser harness), so the screenshots are **not**
browser screen captures. The real game code was executed in Node by
`tools/drive_game.js` with a stub DOM/canvas that recorded every draw call
of a full autopilot race (title → 3 laps → results, 29.2 s, total time
0:23.63, best lap 0:06.67), and `tools/render_shots.py` re-rasterised
those recorded calls with PIL at the same 1280×720 resolution. Positions,
speed, lap, time and game state are the game code's own output; only the
rasteriser is a redraw. See `TRANSCRIPT.md` for the full note. The shipped
`game/index.html` is the real, playable game — open it in any desktop
browser to verify.

## Local test results

- `node --check` on the game's script: OK.
- Autopilot play-through (seeded, deterministic): 1,752 frames, 29.2 s,
  full 3-lap race to the results screen — total time **0:23.63**, laps
  **9.33 / 7.63 / 6.67**, best lap **0:06.67**, top speed **228 km/h**,
  finished POS 2/3 after overtaking on lap 3, 10 frames off-track during
  an overtake (grass slowdown worked as designed).
- `node main.ts` run twice into two output dirs: identical `manifest.json`
  (byte-identical), exit 0.

## Referral

Built for the make.fun bounty — referral code `qb0n4k8b`.
