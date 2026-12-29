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
