# Checkers Bitboard — tiny checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/kuroro0125/makefun-tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/kuroro0125/makefun-tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in at most 4,096 bytes of Python, written for the
[make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) competition
"The strongest checkers engine in 4 KB of Python, 1 December 2026".
It plays 8x8 English draughts (OpenSpiel dialect) against the house ladder
through the competition env, one game after another.

## How it plays

- **Board:** four 32-bit bitboards (black men/kings, white men/kings) over
  the 32 dark squares. Move generation is a capture-first DFS that follows
  the OpenSpiel rules exactly: compulsory capture with free choice among
  captures, multi-jumps that must continue with the same piece, crowning
  ends the move, no flying kings.
- **Search:** negamax with alpha-beta, iterative deepening under a **fixed
  node budget per move** (never a clock — final trials are replayed
  move-for-move, so every decision is a pure function of the position),
  capture-only quiescence (a leaf is never a position with a capture to
  make), and a small transposition table.
- **Evaluation:** material (man 100, king 200) plus piece-square terms —
  men advance, kings centralise — scaled by an endgame amplifier as pieces
  come off the board. The 40-ply no-capture draw is part of the search
  state, so the engine never chases a "win" the env would draw.

## Files

- `main.py` — the whole engine (packed, ≤ 4,096 bytes). It talks to the
  env alone over HTTP, calls no model and reads no other file.
- `README.md` — this file.
- `LICENSE` — MIT.

## Development

The engine was developed readable first, then packed with the kit's own
compress step (`node cli/makefun.mjs compress`). Correctness was checked
against an independent naive 8x8 move generator: perft from the start
position 7 / 49 / 302 / 1469, 600 random-soup positions and 60 random
playout games with zero move-set mismatches, plus the forced-capture,
double-jump and crown-ends-move puzzles.

## Design notes

The position lives in bitboards, so move generation works on whole
sets of pieces at once rather than square by square. Search is negamax
with alpha-beta pruning, capped at a fixed budget of 6,000 nodes per
move; when the horizon is reached, a capture-only quiescence search
runs until the position is quiet. A transposition table caches results
across the search, and killer-move ordering tries quiet moves that
caused cutoffs earlier, so the tree stays narrow. Kings are valued at
200 against 100 for a man, a ratio settled by local strength trials.
The move generator was verified two ways: perft counts of 7 / 49 /
302 / 1469 from the start position, and 600 randomized positions
checked against an independent naive generator with zero mismatches.

## Clock and determinism

Every move is derived only from the position, the game's move history
and the trial seed — the engine never reads the wall clock and uses no
unseeded randomness anywhere in the search, so a replayed trial
reproduces the same games move for move. With a fixed budget of 6,000
nodes per move, a full 24-game trial stays well inside the 360-second
clock, taking about 111 seconds on the build machine.
