# Tiny Checkers — 4KB Python engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zhaobudaoren/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zhaobudaoren/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A tiny English draughts (checkers) engine for the
[make.fun Tiny Checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201):
one Python file, under 4 KB, playing the OpenSpiel dialect
(compulsory captures, multi-jumps, crowning ends the move, Black first).

## How it plays

- 32-square bitboards, alpha-beta with principal variation search
- Transposition table, two killer moves per ply, history heuristic
- Quiescence through compulsory captures; the 40-ply no-capture draw is
  searched as a draw, not stumbled into
- Fixed node budget per move (no clock, fully deterministic)
- Evaluation: material (man 100, king 150) + piece-square tables + a
  trade term that makes a material lead worth more as pieces come off,
  and a contempt term that scores a draw as a small loss when ahead

`main.py` is the packed entry (an LZMA-compressed payload with a small
unpacker, produced with `makefun compress`); it is self-contained and is
the complete engine.

## License

MIT
