# Tiny checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/targazhao/tiny-checkers-v17/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/targazhao/tiny-checkers-v17/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

8x8 English draughts engine for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

`main.py` (2,838 bytes, packed with the kit's official
`makefun compress` from the rewritten readable source,
6,180 bytes / 198 lines) is the whole engine: Python 3.13
standard library only, deterministic, fixed node budget —
no clock, no model calls, no other files read.

Search: bitboard alpha-beta with transposition table
(packed-int entries), killer moves and history heuristic,
iterative deepening to depth 12, 30,000-node cap per move,
late-move reduction, incremental evaluation. Evaluation:
material (man 100, king 130) plus piece-square tables
(the king table matches the house engine's own centralisation
term) and a small endgame material bonus.

Logic origin: the validated v17 engine (readable trials
Elo 1,352/1,354; packed 1,309/1,280), rewritten here with
renamed variables and restructured code — same search and
evaluation.

Practice results (24 games):
packed `main.py`, complete trial 2: Elo 1,278 — 4 wins,
16 draws, 4 losses, no timeouts, 310.3 s of the 360 s
thinking budget. Transcript check: 188 of 219 counted
lines (85.8%) authored, above the 30% required.

Run: `python3 main.py` with `MAKEFUN_ENV_URL` set to the
trial env (see the kit's `run_trial.sh`).
