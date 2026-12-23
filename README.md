# Turbo Grid Kart

A complete, original top-down kart racing game in a single self-contained
HTML file. No network requests, no CDN, no libraries, no external assets —
open it offline in any desktop browser and race.

## How to play

Open `game/index.html` in a desktop browser (double-click the file, or serve
the folder with any static file server). You start 3rd on a 6-kart grid at
Sunset Circuit. Race **3 laps** against 5 AI rivals and cross the finish
line first.

| Control | Action |
| --- | --- |
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake, then reverse |
| `A` `D` / `←` `→` | Steer |
| `Shift` (hold while steering) | Drift — release to fire the charged drift boost |
| `Space` / `E` / click item slot | Use held item |
| Mouse hold on track | Steer toward pointer + accelerate |
| `Enter` / click **START RACE** / click track | Start the countdown |
| `R` / **Restart** button | Reset to the starting grid |
| `M` | Mute / unmute sound effects |

## Gameplay

- **Starting grid** — six numbered grid slots behind a checkered start/finish
  line; you (red kart, gold ring, "▼ YOU" tag) line up 3rd with a Turbo
  already in hand.
- **AI rivals** — Viper, Bolt, Mango, Plum and Mint follow the racing line,
  brake for corners, drift, dodge bananas, pick up and use items, and get a
  gentle rubber-band so the pack stays close but beatable.
- **Drifting** — hold Shift through a corner to slide and charge; blue sparks
  mean a small boost is ready, orange sparks a big one. Release Shift to fire.
- **Item boxes** — glowing `?` boxes sit in rows around the circuit (the
  first row is on the start straight, right ahead of the grid) and respawn
  after 6 seconds. Items are weighted by position, kart-racer style:
  - 🔥 **Turbo** — instant speed boost.
  - 🍌 **Banana** — drops a peel behind you; anyone who hits it spins out.
  - ⭐ **Star** — temporary speed, invincibility, and ramming rivals spins
    *them* out.
- **Off-road** — grass is slow. Kerbs are fine; cutting across the infield
  costs more time than it saves, and lap progress only counts along the track.
- **HUD** — lap counter (`LAP 1 / 3`), live position, race timer, best lap,
  held-item slot, a live standings tower, and a speedometer with drift state.
- **Finish** — after lap 3 you get a results board with final positions,
  finish times, your best lap, and estimated gaps for rivals still racing.
  Press `Enter` or `R` to race again.

## Tech notes

- One file: `game/index.html` (HTML + CSS + vanilla JS canvas, ~45 KB).
- The circuit is a closed Catmull-Rom spline; the whole track fits on screen,
  so the grid, item boxes, lap counter and standings are all visible at once.
- Kart physics: velocity with lateral grip, drift state with charge tiers,
  kart-to-kart collision, spin-outs, particles, synthesized WebAudio effects.
- Works fully offline from `file://`; nothing is fetched at runtime.

## Screenshots

Four real renders of the game in `screenshots/` (1280×892 JPEG, first by
name is the cover):

- `1-grid.jpg` — the starting grid: 6 karts, checkered line, item boxes, lap HUD
- `2-items.jpg` — mid-race item pickup (`?` boxes, TURBO floater, standings)
- `3-final-lap.jpg` — FINAL LAP banner, leading 1/6 on lap 3/3, banana in hand
- `4-finish.jpg` — YOU WIN results board with times and estimated gaps

## Handing it in (make.fun kart bounty)

Entry for make.fun's
[Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600).
Layout: `main.ts` (Node 22) copies `game/` and `screenshots/` to `/output`
and writes `dossier.json` with `buildDossier` from
`vendor/makefun-game.ts` (copied from the bounty kit unchanged). Locally:

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

<!-- TODO before submitting: replace yan1050/turbo-grid-kart below with the real
     GitHub owner/repo (the repo_readme check refuses placeholders), and set
     the repo About website to a make.fun page with topic `makefun`. -->

[![make.fun bounty](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/yan1050/turbo-grid-kart/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/yan1050/turbo-grid-kart/reward.svg)
