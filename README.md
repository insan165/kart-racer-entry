# Betta Kart — Aquarium Grand Prix

Entry for make.fun "Make the best kart racer game" (best-kart-racer-game-20261222-1600).

Nathan the sunglasses betta races 7 rival karts around an aquarium track:
3 laps, grid start, item bubbles (Chili Boost, Bubble Shield, Ink Splash),
boost pads, lap counter, live position, minimap, and a chequered finish.

Static files only, no network: open `game/index.html` in desktop Chrome,
or run `node serve.ts` and open http://localhost:8080.
Controls: arrow keys / WASD to drive, Space to use an item.
`?demo=1` starts mid-race (used for the judging screenshots).

Hand-in: `main.ts` copies `game/` and `screenshots/` to `/output` and
writes `/output/dossier.json` with the vendored make.fun library.
