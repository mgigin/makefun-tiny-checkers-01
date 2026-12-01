# Tiny Checkers Engine

A checkers engine (8x8 English draughts) in 4,096 bytes of Python for the
make.fun bounty "The strongest checkers engine in 4 KB of Python"
(https://make.fun/bounty/tiny-checkers-01-run-20261201).

Bitboard negamax with PVS, transposition table, killer moves and
capture-only quiescence, under a fixed node budget per move. Fully
deterministic: no clock, no unseeded randomness.

License: MIT (see LICENSE).
