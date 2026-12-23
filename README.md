# Betta Kart — Aquarium Grand Prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/insan165/kart-racer-entry/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/insan165/kart-racer-entry/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Nathan the sunglasses betta races seven rival karts around a glass
aquarium circuit: a grid start, three laps, item bubbles (Chili Boost,
Bubble Shield, Ink Splash), boost-pad chevrons, a live position and lap
counter, a minimap, and a chequered finish you can cross first.

## Play

Open `game/index.html` in desktop Chrome — static files only, no network —
or run `node serve.ts` and open http://localhost:8080.

- Arrow keys / WASD: drive and steer between lanes
- Space: use the item you are holding
- Enter: start / race again
- `?demo=1`: mid-race autopilot, used for the judging screenshots

## Hand-in

`main.ts` (Node 22, standard library only) copies `game/` and
`screenshots/` to `/output` — or `$MAKEFUN_OUTPUT_DIR` outside the
grader — and writes `/output/dossier.json` with the vendored
`vendor/makefun-game.ts` library, unchanged from the kit.
