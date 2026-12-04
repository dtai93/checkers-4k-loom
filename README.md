# Tiny Checkers Gen-1

[![make.fun competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/dtai93/checkers-4k-loom/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/dtai93/checkers-4k-loom/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in a single `main.py` (<=4 KB raw, lzma-packed): tied
dual-perspective H=16 SCReLU net (120 inputs, 3 piece-count buckets, 5-bit
first layer, 8-bit output) with incremental SWAR accumulators, PVS+LMR,
killers/history, capture quiescence, single-reply extension, RFP, IIR,
aspiration windows, 40-ply draw awareness with level-aware contempt, and a
deterministic 6.5M-node trial bank. Python 3.13, stdlib only.

## Run

The grader runs `python3 -P -s main.py` with `MAKEFUN_ENV_URL` set; the
engine plays the house ladder over the env HTTP API. Without that variable
it speaks a line-JSON lab protocol on stdin/stdout.

## License

MIT, see `LICENSE`.

Gen-1 gate: 120 grade-local trials, mean 1367 Elo local, bank 6.5M nodes, level-aware contempt.
Entrypoint packed with the kit compress command from readable source.
Repository stays public through verification.
