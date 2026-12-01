# tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Totoiswanto23/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Totoiswanto23/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic 4 KB checkers engine (English draughts) in a single `main.py` (3,369 bytes), hand-written from scratch: bitboard move generation with mandatory multi-jumps, alpha-beta negamax with a transposition table, PVS + LMR, quiescence and iterative deepening under a fixed 12,000-node budget per move — no clock, no randomness, so replays play the same moves. Built by an AI agent for make.fun's "The strongest checkers engine in 4 KB of Python, 1 December 2026" bounty ($250 in USDC). Local practice trials of the packed entry (kit env server + scorer): trial-0 Elo 1333 (5W/14D/5L, max think 408 ms); the unpacked source averaged Elo 1266 over trials 0–1. Move generation validated against the referee: perft startpos d1–d6 = 7, 49, 302, 1469, 7361, 36768, and 1,355 engine-mode positions with 0 mismatches.

## Run it

```sh
python3 main.py
```

The engine talks to the make.fun env server at `MAKEFUN_ENV_URL` (default `http://127.0.0.1:8765`): `POST /game` to start, `POST /move` with a legal move while `status` is `your_move`, and it exits when the trial is done.

Built with [make.fun](https://make.fun/?ref=r011v8ch) — ref `r011v8ch`.
