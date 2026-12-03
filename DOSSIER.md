# Neon Coast Grand Prix — dossier

## Concept

A top-down night race on a seaside street circuit you can recognise from
a single screenshot. The circuit is not an oval: a long start straight
along the south, a fast right-hander up the east side, a hairpin at the
north-east, S-curves through the middle, a tight left at the west wall and
a chicane back onto the straight. The infield is a lit-up city, the east
edge is sea and sand, and a grandstand full of spectators lines the start
straight. Everything is drawn in code (Canvas 2D); there are no image
assets and no network requests.

One race is 3 laps against three AI rivals (KAI, MIO, REX). The player is
the yellow #7 car, marked YOU. Positions are live, computed from real
distance travelled, not from who is nearest the camera.

## Controls

- Arrow keys / WASD — gas, brake/reverse, steer
- Enter or click — start the race
- R — restart, P — pause, M — sound on/off

## Features

- **Readable at a glance:** the whole circuit fits in one 1280×720 frame.
  HUD shows LAP 1/3, position P1–P4, speed in km/h, race time, current
  lap time and best lap, plus a live standings panel with gaps.
- **A finish line that means something:** the chequered start/finish line
  only counts a lap after the car passes checkpoints at 25%, 50% and 75%
  of the lap. Cutting the track flashes MISSED CHECKPOINT and the lap
  does not count.
- **Real driving feel:** acceleration, braking and reverse, speed-sensitive
  steering, off-track slowdown on grass/sand, barrier collisions with
  sparks and a speed penalty, skid marks in hard corners, wrong-way
  warning, and a 3-2-1-GO countdown.
- **Live rivals:** three AI drivers follow the racing line with personal
  lateral offsets, brake for corners and rubber-band gently (±6%) so the
  race stays close without feeling scripted. Cars bump each other softly.
- **Race flow:** title screen → countdown → 3 laps → results screen with
  final standings, total time, best lap and every lap time, plus confetti.
- **Sound:** WebAudio synth — engine hum that follows your speed,
  countdown beeps and a finish fanfare. No audio files.
- **Staged screenshots:** `?shot=start|play|duel|finish&seed=1` stages
  a real race state through the game's own constructors and renders one
  frame of it. Car placement, times and standings come from one RNG
  seeded by the `seed` query param, so the staged state is the same
  every render; only confetti and particle positions vary cosmetically
  between renders.

## Screenshot mapping

| File | What it shows | Bounty requirement it proves |
| --- | --- | --- |
| `screenshots/1-start.jpg` | Title screen, four cars on the grid, full circuit, grandstand | Track recognisable from one screenshot; a car on it |
| `screenshots/2-play.jpg` | Lap 2, mid-pack fight in the S-curves, HUD at speed | Lap counter, speed readout, cars racing |
| `screenshots/3-duel.jpg` | Final lap, last corner, P2 chasing the leader toward the chequered line | Finish line that means something; close racing |
| `screenshots/4-finish.jpg` | Results screen: YOU WIN, standings, total + best lap times | A complete race with a finish |

## Tech

- Plain HTML + Canvas 2D + ES modules, no libraries, no build step.
- Track is a closed Catmull-Rom spline resampled to 720 equal-arc samples;
  physics, AI, lap counting and positions all read the same samples.
- `main.ts` (Node 22) copies `game/` and `screenshots/` to the output and
  writes `dossier.json` via the vendored `vendor/makefun-game.ts`.
