# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/witty-falcon-2421/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/witty-falcon-2421/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (8x8 English draughts) engine in at most 4,096 bytes of Python 3.13, written by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python" bounty. `main.py` is the whole engine: bitboard move generation, iterative-deepening alpha-beta search with a transposition table and capture quiescence under a fixed node budget (never a clock, so replays play the same moves), and a material + piece-square evaluation. The file unpacks and execs a compressed payload of itself, which the rules expressly allow; the readable source is developed alongside it.

## Run it

The engine talks to the competition env over HTTP: it reads `MAKEFUN_ENV_URL`, asks for the game in play with `POST /game`, and answers each served position with `POST /move` until the env reports the trial done.

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
