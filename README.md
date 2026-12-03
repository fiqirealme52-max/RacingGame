# Neon Coast Grand Prix

[![Make the best racing game](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![Rank](https://make.fun/badge/best-racing-game-20261202-2000/fiqirealme52-max/RacingGame/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)
[![Reward](https://make.fun/badge/best-racing-game-20261202-2000/fiqirealme52-max/RacingGame/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000?utm_source=github&utm_medium=readme&utm_campaign=best-racing-game-20261202-2000)

A top-down night racing game on a seaside street circuit. The whole
circuit is visible in a single 1280×720 frame: a hairpin, S-curves and a
chicane around a lit-up infield city, the sea and beach down the east edge,
and a grandstand along the start straight. 3 laps, 4 drivers, live
positions, lap times and a chequered start/finish line that means
something — a lap only counts after all three checkpoints.

## Play

Serve `game/` with any static server (or `node serve.ts`, then open
http://localhost:8080) and play in a desktop browser. No network requests,
no libraries, no build step.

| Key | Action |
| --- | --- |
| ↑ / W | Gas |
| ↓ / S | Brake / reverse |
| ← → / A D | Steer |
| Enter / click | Start the race |
| R | Restart |
| P | Pause |
| M | Sound on/off |

Off the track you slow down hard (grass and sand scrub your speed). Hit
the barrier and you bounce off it with sparks. Cut a checkpoint and the
lap doesn't count. Your three rivals — KAI, MIO and REX — chase the racing
line and rubber-band gently, so the race stays a race.

## Screenshots

Four real renders of the game's own code, reproducible with
`game/index.html?shot=start|play|duel|finish`:

1. `1-start.jpg` — the title screen, four cars on the grid.
2. `2-play.jpg` — lap 2, mid-pack fight through the S-curves.
3. `3-duel.jpg` — final lap, last corner, P2 on the leader's bumper.
4. `4-finish.jpg` — the results screen after the chequered flag.

## Files

- `main.ts` — the entry program (Node 22): copies `game/` and
  `screenshots/` to the output and writes `dossier.json`.
- `game/index.html`, `game/game.js` — the whole game, plain Canvas 2D.
- `vendor/makefun-game.ts` — copied from the competition kit, unchanged.
- `DOSSIER.md` — concept, controls, features and the screenshot mapping.
