# tiny-checkers-4k

[![make.fun tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/daiyang11/tiny-checkers-4k/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/daiyang11/tiny-checkers-4k/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4-kilobyte checkers engine written in pure Python for 8-by-8 English draughts. It searches with alpha-beta pruning backed by a transposition table, orders moves using killer-move and history heuristics, and extends capture lines with quiescence search, deepening iteratively until a fixed node budget is spent. Every game it plays is fully reproducible: there is no clock and no unseeded randomness anywhere in the search.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:8080 python3 main.py
```

<sub>[make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards.</sub>
