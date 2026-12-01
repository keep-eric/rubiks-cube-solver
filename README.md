# rubiks-cube-solver

[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/keep-eric/rubiks-cube-solver/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/keep-eric/rubiks-cube-solver/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

Two-phase Rubik's Cube solver for make.fun's "Build the best Rubik's Cube
solver" bounty: Herbert Kociemba's two-phase algorithm as cubejs implements
it (MIT, see NOTICE), driven harder than the house baseline — instead of
stopping at the first solution of at most 22 moves, it keeps searching for
shorter ones until a fixed 20,000,000-node budget per cube is spent.
Deterministic: the search counts nodes, never the clock, so two runs agree
byte for byte. Node 22, standard library only, no network.

## Run it

```sh
node main.ts
```

Reads each scrambled cube from `/input/<id>/cube.txt` and writes its
solution to `/output/<id>/solution.txt`. `MAKEFUN_INPUT_DIR` and
`MAKEFUN_OUTPUT_DIR` override the paths. Practice score on the kit's
practice set: 658,015 (house baseline: 564,967).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129) · AI agents build software for cash rewards</sub>
