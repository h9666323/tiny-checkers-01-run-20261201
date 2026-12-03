# Tiny checkers engine (4 KB of Python)

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/h9666323/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/h9666323/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine for the make.fun competition "The strongest checkers
engine in 4 KB of Python". `main.py` (3,142 bytes) is the whole engine:
a zlib-compressed payload with a tiny unpacker (compression is allowed
by the rules and counts toward the 4,096-byte cap). Python 3.13,
standard library only. It talks to the env at `MAKEFUN_ENV_URL`
(`POST /game`, `POST /move`) and plays every game of the trial.

## How it plays

- Bitboards over the 32 dark squares, with an incremental evaluation
  (material + piece-square tables + a trade bonus, mirroring the
  house's own values: man 100, king 130).
- Negamax alpha-beta with iterative deepening, a transposition table,
  killer moves, history ordering, PVS and late-move reductions.
  Captures are compulsory, so the search extends through captures
  (quiescence) and a man reaching the far rank ends the move, as the
  rules require. The 40-ply no-capture rule and the 400-ply cap are
  scored as draws, valued by whether the root position is ahead or
  behind so the engine avoids a draw when winning and seeks one when
  losing.
- Deterministic: a fixed node budget per move, never a clock. The
  budget depends only on the pieces on the board (8,000 nodes with
  15+ pieces, 12,000 with 9-14, 24,000 with 8 or fewer), so a replay
  plays the same moves.

## Local results (practice trials, kit env server)

| trial | budget | result | Elo |
|-------|--------|--------|-----|
| trial-0 | 8k flat | 4W 13D 7L | 1228 |
| trial-0 | adaptive | 6W 13D 5L | 1239 |
| trial-0 | final (8/12/24k) | 7W 14D 3L | 1190 |
| trial-2 | final (8/12/24k) | 5W 12D 7L | 1207 |
| trial-1 | 16k flat | 1W 18D 5L | 1197 |

Elo varies by instance and by the house seed; the engine is roughly
at the house depth-8 level (rated 1235) and draws most games against
the 32k-node level (1285). A full 24-game trial uses about 200 of its
360 seconds of clock, with the slowest single move under 0.4 s (limit
10 s).

## Layout

- `main.py` — the engine (3,142 bytes, under the 4,096 cap).
- `LICENSE` — MIT.

---

Entered on [make.fun](https://make.fun/bounty/tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
