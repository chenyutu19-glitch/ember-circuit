# EMBER CIRCUIT — Top-Down Racing · build transcript

Bounty: "Make the best racing game", https://make.fun/bounty/best-racing-game-20261202-2000
($100, 50 paid, deadline 2026-12-04 04:00 Beijing / 2026-12-03 20:00 UTC)
Repo to be created by the owner: `chenyutu19-glitch/ember-circuit`
Owner wallet (`.makefun/owner.json`): AUsSiLtdPG8oLwZcyyB99jyoimLy9Z7Xrv4psdAJVPyq

## What was built

An original top-down 3-lap circuit racer, written from scratch in one
HTML file (`game/index.html`, ~27 KB of script, zero dependencies, zero
external assets, offline). Closed-loop Catmull-Rom track with white
edges, dashed centre line and a chequered start/finish line; 8
checkpoints in order per lap (cutting the infield does not count);
2 AI rivals on the racing line with a standing start; off-track
slowdown on grass (top speed ~236 km/h on asphalt, ~80 km/h on grass);
skid marks, tyre smoke and dust particles; 3-2-1-GO countdown; live
position vs rivals; speedometer, lap / last / best lap times, total
time and a live minimap in the HUD; FINISH! roll past the line and a
results screen with every lap time; synthesised WebAudio engine hum;
best total time in localStorage; pause / mute / restart. Keyboard
(arrows / WASD) + mouse (click to start). `window.EMBER` exposes the
live state for testing.

## How it was built and tested (this session)

1. Read the bounty page requirements (public repo, root main.ts,
   vendor/makefun-game.ts, game/ static files, 3-4 real screenshots, AI
   transcripts, README badges, .makefun/owner.json, About + makefun
   topic). Read the earlier arcade entry
   (`../arcade-game/`) and reused its proven shape: main.ts, driver,
   renderer, README, TRANSCRIPT.
2. Wrote `game/index.html`. JS syntax verified: `node --check` OK.
   No `http://` / `https://` anywhere in the file (offline check in
   main.ts passes).
3. Wrote `tools/drive_game.js`: runs the real game code in Node with a
   stub DOM/canvas that records every draw call; a seeded autopilot
   (seed 20261203, pure pursuit on the track centreline, brakes into
   sharp corners, steers around a rival ahead) plays title -> 3 laps
   -> results. No browser was involved — this VM has no usable
   headless browser (bundled Chromium fails to start: "Hatch WebGL
   domain policy is required for browser startup").
4. Autopilot play-throughs (seeded, deterministic):
   - Run 1: 1,754 frames, total 0:23.67, laps 7.58 / 7.80 / 8.29,
     finished POS 3/3 — the car kept ramming the rival ahead on the
     racing line and losing speed on every bump.
   - Fixes: rivals slowed slightly (AZURE 296 -> 286, JADE 312 ->
     298 px/s) and given a standing-start launch ramp like the
     player; driver got an overtake rule (aim 45 px to the far side
     of a rival within 150 px ahead).
   - Run 2: 1,806 frames, total 0:24.53, laps 7.85 / 8.58 / 8.10,
     still POS 3/3 — the overtake rule alone was not enough while
     the rivals still had a rolling start.
   - Run 3 (launch ramp added): 1,752 frames, **total 0:23.63,
     laps 9.33 / 7.63 / 6.67, best lap 0:06.67, top speed 228 km/h,
     POS 2/3**, 10 frames off-track during an overtake (grass
     slowdown working as designed). Lap 1 is slow (standing start
     + traffic); lap 3 is the clean lap. Kept as the final run.
5. Wrote `tools/render_shots.py` (same replay method as the arcade
   entry). First render showed the track edges as spiky green
   fringes: PIL leaves wedge gaps between thick segments of a dense
   polyline. Fixed in the renderer only (round joins: a disc at
   every polyline vertex, same radius as the stroke); the game code
   was not changed. Re-rendered and visually inspected all four:
   title (circuit, grid, chequered line), lap-2 race (213 km/h,
   rival 99 px away, skid smoke), finish (car on the chequered
   line, FINISH!, POS 1/3, 177 km/h, total 0:23.63), results (laps
   9.33 / 7.63 / 6.67, NEW BEST TOTAL).
6. Wrote `main.ts` (grader entrypoint), `README.md`, `LICENSE` (MIT),
   `.makefun/owner.json`, `manifest.json` (transcripts manifest at
   the repo root, TRANSCRIPT.md sha256).
7. `node main.ts` run twice into two output dirs (Node 24.22.1 on this VM;
   the grader uses Node 22): both runs exit 0, `manifest.json`
   byte-identical — deterministic. See "main.ts test" below.

## Honest note on the screenshots (must stay visible at submission)

The 4 PNGs in `screenshots/` are **not browser screen captures**. This
machine has no usable headless browser, so the real game code was executed
in Node by `tools/drive_game.js` with a stub DOM/canvas recording every
draw call of a full autopilot race (title -> 3 laps -> results), and
`tools/render_shots.py` re-rasterised those recorded calls with PIL at
the same 1280x720 resolution, same layout, colours and HUD values.
Positions, speed, lap, time and game state are the game code's own
output; only the rasteriser is a redraw. The shipped `game/index.html`
is the real, playable game — open it in any desktop browser to verify.
The same method was used for the earlier arcade entry on this account.

## main.ts test

```
MAKEFUN_OUTPUT_DIR=/tmp/ember-out1 node main.ts   # exit 0, "EMBER CIRCUIT main.ts: OK"
MAKEFUN_OUTPUT_DIR=/tmp/ember-out2 node main.ts   # exit 0
diff -r /tmp/ember-out1 /tmp/ember-out2            # identical (manifest.json byte-identical)
```

## Still missing before submission (owner / parent must do)

- `vendor/makefun-game.ts`: **not included**. The kit was not
  downloaded in this session. The parent must fetch it from the
  bounty kit by its own route and add it unchanged at
  `vendor/makefun-game.ts` before submitting.
- GitHub repo `chenyutu19-glitch/ember-circuit` (public, created after
  2026-12-02 20:00 UTC), upload all files, set About Website to the
  bounty page, topic `makefun`.
- Submit on the bounty page with the repo link + commit SHA +
  transcripts bundle, and approve the Phantom signature (wallet
  AUsS...VPyq) before 2026-12-04 04:00 Beijing.

## Session log (condensed, this agent's own work)

- Read the bounty page requirements and the arcade entry's files as
  the template.
- Built the game, driver, renderer, screenshots, main.ts, README,
  LICENSE, owner.json, root manifest.json, this transcript. No
  accounts registered, no wallets created, nothing submitted.
