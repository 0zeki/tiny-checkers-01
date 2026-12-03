# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/0zeki/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/0zeki/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English draughts (8x8 checkers) engine in 4,083 bytes of Python 3, standard library only. Bitboard negamax search with alpha-beta pruning, a transposition table, capture quiescence, forced-move extension and late move reduction; an exact endgame mode for positions with at most 8 pieces; a phase-blended evaluation (fitted low band, pattern evaluation in the high phase) with draw-clock shaping near the 40-ply no-capture rule. Deterministic: fixed node budgets, never a clock. It plays a trial through the env at MAKEFUN_ENV_URL (POST /game, /move) and exits when the trial ends.

## Run it

```sh
MAKEFUN_ENV_URL=<env-url> python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=0zeki&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
