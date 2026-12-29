# curling-game-makefun

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/HadwinOFE/curling-game-makefun/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/HadwinOFE/curling-game-makefun/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Curling Clash — a physics-first browser curling game: slingshot aim and power, handle curl that bends late as the stone slows, sweeping that trades friction for line, elastic takeouts, hammer and shot-rock scoring over 3 ends against a house AI, with a persistent local leaderboard. Zero dependencies; the whole game is `game/index.html`.

## Run it

```sh
node serve.ts
# then open http://localhost:8080 — or just open game/index.html in a browser
```

## How it plays

Drag back from your stone to set line and weight (a short dotted forecast shows only the opening metres — reading the late curl is your job), pick a left/straight/right handle, release, then hold Space or the SWEEP button while it runs: sweeping cuts friction to 45% and curl to 35%, so the stone carries farther and straighter, leaving a fading brush trail. Stones are equal-mass discs with Coulomb friction and elastic collisions (restitution 0.92), so draws, guards, freezes and double takeouts all emerge from the model — nothing is rigged to score. Only the team holding shot rock scores, one point per stone inside the opponent's best; the scoring team loses the hammer, a blank end keeps it. The AI draws to the button with human-like error, compensates for curl drift, and plays takeout weight at your shot rock. Finished matches land on a localStorage leaderboard.

---

<sub>Entered on [make.fun](https://make.fun/?ref=jj7ggjz6&utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>

## Physics model (why shots behave like curling)

- **Friction:** Coulomb model — constant deceleration of 52 px/s² opposing travel, independent of speed. A draw's stopping point is therefore `d = v²/2a`, which the AI inverts (`v = √(2ad)`) to call its weight, exactly how a skip calls weight in metres.
- **Curl:** lateral acceleration perpendicular to velocity, proportional to handle spin and *growing as the stone slows* (`clamp(1.15 − v/v_max)`). Real curl is a late, sharp bend in the last metres, not a constant arc — so a stone that looks safely wide early can still bend onto the button, and the short dotted forecast deliberately hides that last bend.
- **Collisions:** equal-mass elastic impulses, restitution 0.92, positional de-overlap, 4 physics sub-steps per frame so takeout weight cannot tunnel. Struck stones pick up rotation and wobble off line. Draws, guards, freezes, runbacks and double takeouts all emerge; no shot is scripted to score.
- **Sweeping:** holding Space / SWEEP cuts friction to 45% and curl to 35% while your stone runs — farther *and* straighter, with a fading brush trail and synthesized brush noise. Judging when to sweep is a real decision, not a button mash.
- **Rules:** 3 ends, 4 stones each, hammer (last stone) to the team that did not score; blank end keeps hammer. Only shot-rock side scores, one per stone inside the opponent's best; gold dashed ring marks shot rock live.

## AI opponent — three difficulties, same physics

The AI plays under identical physics (no hidden aim assist). **Rookie** only draws, with wide Gaussian error. **Club** draws with tighter error, compensates aim for expected curl drift, and plays takeout weight at your shot rock inside 46px. **Skip** halves the error again, takes out from 70px, and throws an early centre guard. Error is a sum-of-uniforms (bell-shaped), so misses look human, not robotic.

## Feel

All sound is synthesized with WebAudio — zero audio assets: release slide, granite click scaled by impact velocity, sweep brush, scoring chime. The thrown stone leaves a dotted trajectory trail so you can read your line and curl after the fact. Touch works (pointer events, 44px targets, responsive panel), the sheet is pre-rendered pebbled ice with hog/tee lines, and finished matches persist on a localStorage leaderboard sorted by margin.
