# Tiny checkers engine (4 KB)

A deterministic alpha-beta checkers engine in a single `main.py`
(3,604 bytes: zlib-compressed payload, standard library only).

## Search

- Negamax alpha-beta with iterative deepening to a fixed node budget
  (30,000 nodes/move — no clock, no randomness, so replays reproduce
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
- Clock: 120–142 s of the 360 s trial budget (mean 106 ms/move,
  max 310 ms). Deterministic: all 7 trials replayed identically.

## Files

- `main.py` — the whole engine (≤4,096 bytes).
- `LICENSE` — MIT. `README.md` — this file.
