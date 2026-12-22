# Pawprint Grand Prix — a cat kart racer

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/xingyunze988/pawprint-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/xingyunze988/pawprint-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Eight cats. Three laps. One very shiny fish trophy.

You are **Miso**, the orange cat at the back of the grid. Seven rival cats —
Suki, Pudding, Nori, Mochi, Bao, Tofu and Kuro — are already revving ahead of
you on a seaside circuit of sweepers, hairpins, hills and an S-bend, past
cherry trees, lanterns, cat-eared mountains and little houses.

- **Starting grid & countdown lights**, then a full 3-lap race with a live
  position readout, lap counter, race clock, last-lap time, standings board
  and a progress strip showing every cat on the way to the flag.
- **Paw item boxes** scattered across the track: grab one for a **Turbo Fish**
  boost, a **Yarn Trap** that tangles the cat behind you, or a **Milk Shield**
  bubble that bumps rivals aside.
- **Drifting** with Shift throws sparks and tightens your line; grass slows
  you down, bumps cost speed, and the rivals rubber-band just enough to keep
  the pack honest.
- Finish first and the fish trophy is yours — with a full final-standings
  podium screen either way.

## Play

Open `game/index.html` in any desktop browser. No network, no dependencies,
no build step. Or serve it:

```sh
npm start        # http://localhost:5193
```

## Controls

- **↑ / W** accelerate · **↓ / S** brake · **← → / A D** steer
- **Shift + steer** drift · **Space** use item
- **P** pause · **M** mute · **Enter** start / race again

## Tech

Single HTML file, canvas pseudo-3D road renderer, hand-drawn vector cats and
karts, WebAudio-synthesized engine and effects, zero network requests, works
fully offline. `main.ts` (Node 22) builds the make.fun dossier from `game/`
and `screenshots/` with the kit's vendored library in `vendor/makefun-game.ts`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
