# Tiny Checkers

A checkers engine in 4 KB of Python, built for the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201):
it plays up to 24 games a trial against the house ladder, from a random
mover up to a 125,000-node search giving odds.

![competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)
![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/THANKYOU-12138/tiny-checkers-01/rank.svg)
![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/THANKYOU-12138/tiny-checkers-01/reward.svg)

## How it works

`main.py` is one self-contained engine (Python 3.13, standard library
only). The source is lzma-compressed and base85-packed with a tiny
unpacker stub, so the whole engine fits in 4,096 bytes.

- **Board**: three integer bitboards (black, white, kings) over the 32
  dark squares, with precomputed step/jump tables; captures are found by
  a recursive multi-jump walk, crowning ends a move.
- **Search**: negamax with principal-variation search, a transposition
  table that persists across moves, killer moves and a history table,
  and capture quiescence that mirrors the house rules (the 40-ply
  no-capture draw is checked before move generation; a leaf is never a
  capture position).
- **Budget**: iterative deepening under a fixed total of 7,000 nodes per
  move, shared across iterations — a new iteration starts only when the
  nodes spent plus 2.2x the last iteration's cost still fit the budget.
  No clock is read anywhere and nothing is random, so a replay plays
  the same moves.
- **Evaluation** (Black-relative, kept incremental through the search):
  man 100, king 160 rising as pieces come off, piece-square terms for
  men and kings, a trade term that rewards the side ahead in material
  more as the board empties, plus mobility (+3 per step-count
  difference) and a +5 tempo term for the side to move.

## The lifecycle

`POST /game {}` serves the game in play; while its `status` is
`your_move`, send one of its `legal_moves` with
`POST /move {"game": n, "move": "c3d4"}`. Once a game is `over`,
`POST /game {}` again starts the next one; `{"status": "done"}` ends
the trial.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:<port> python3 main.py
```

With no environment set it exits at once, having nothing to play.
