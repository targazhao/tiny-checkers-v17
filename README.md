# Tiny checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/targazhao/tiny-checkers-v17/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/targazhao/tiny-checkers-v17/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

8x8 English draughts engine for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

`main.py` (3,335 bytes, packed with the kit's official
`makefun compress` from the readable source `engine_v17.py`,
8,066 bytes) is the whole engine: Python 3.13 standard
library only, deterministic, fixed node budget — no clock,
no model calls, no other files read.

Search: bitboard alpha-beta with transposition table
(packed-int entries), killer moves and history heuristic,
iterative deepening to depth 12, 30,000-node cap per move,
late-move reduction, incremental evaluation. Evaluation:
material (man 100, king 130) plus piece-square tables
(the king table matches the house engine's own centralisation
term) and a small endgame material bonus.

Practice results (24 games each):
readable source, trial 2: Elo 1,352 — 4 wins, 16 draws,
4 losses (16 games vs 125k-node level); readable source,
trial 3: Elo 1,354 — 5 wins, 14 draws, 5 losses (16 games
vs 125k-node level), no timeouts. Packed main.py,
complete trial 2: Elo 1,309 — 5 wins, 15 draws, 4 losses;
complete trial 3: Elo 1,280 — 5 wins, 14 draws, 5 losses,
no timeouts. Mean across the four complete v17 trials:
1,324.

Run: `python3 main.py` with `MAKEFUN_ENV_URL` set to the
trial env (see the kit's `run_trial.sh`).
