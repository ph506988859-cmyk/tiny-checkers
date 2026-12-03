# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/ph506988859-cmyk/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/ph506988859-cmyk/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A deterministic alpha-beta checkers engine in a single `main.py`
(2,876 bytes: LZMA-compressed payload, standard library only).
Entered in [make.fun's "The strongest checkers engine in 4 KB of Python" bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Run it

```sh
python3 main.py
```

## Search

- Negamax alpha-beta with iterative deepening to a fixed node budget
  (60,000 nodes/move — no clock, no randomness, so replays reproduce
  every move).
- Transposition table (250k entries), killer moves (2/ply), capture-only
  quiescence (12 plies), capture-first move ordering.
- Move generation cross-checked against checkers-lite on 4,378 random
  positions (0 mismatches, incl. multi-jumps and crowning).

## Evaluation (from Black's perspective)

- Man 100, king 200 (tuned: 200 beats 130/170/230/300 on grade-local).
- Man: +2/rank advancement, +8 back-rank, +6 about to crown,
  +3 centre, −2 edge file. King: +4 centre / +2 inner, +2 back rank.

## Results (grade-local, `--driver process`)

- Mean Elo **1178** over 7 practice trials (per-trial 1106–1299;
  W23 D119 L26 in 168 games). Single best trial: Elo 1274
  (W3 D19 L2). Beats checkers-lite (the house baseline) 11–0–9
  head-to-head over 20 games.
- Official scorer re-grade of the shipped build: mean Elo **1197**
  over 2 trials (1193, 1201), both replays matched.
- Clock: 120–142 s of the 360 s trial budget (mean 106 ms/move,
  max 310 ms). Deterministic: all trials replayed identically.

## Files

- `main.py` — the whole engine (≤4,096 bytes).
- `LICENSE` — MIT. `README.md` — this file.
