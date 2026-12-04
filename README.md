# Undervisited Radar: Rank the Next Roblox Breakout — Momentum Variant

[![Undervisited Radar](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![Rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/gshop0164-commits/sweep4decmorn-radar-a/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![Reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/gshop0164-commits/sweep4decmorn-radar-a/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

A program that reads one snapshot of Roblox game records and writes a ranked
shortlist (at most 10 ids) of the games under 25,000 total visits most likely
to pass 100,000 visits within the 30 days after the snapshot.

## How it works (variant A: momentum)

1. **Growth fit** — for each eligible game, fit the log-linear daily growth
   rate `r` over its active window (from its first non-zero day). Steady
   climbers score high; one-day spikes do not.
2. **Geometric projection** — project the next 30 days from the recent level
   (`base = max(mean of last 3 days, 0.7 * mean of last 7 days)`):
   `proj30 = base * ((1 + r)^30 - 1) / r`. A game counts only if `proj30`
   covers the gap to 100,000 visits by at least 1.5x.
3. **Spike filter** — a game whose biggest day is more than 5x its active
   median, or whose peak decayed more than 60% by the last 3 days, is a faded
   spike, not a breakout.
4. **Staying-power tilt** — the score adds a quality term from the favorites
   share and the average session length, the two signals the rules say reveal
   staying power.
5. **Quiet-week gate** — when the snapshot is slow and weak overall (almost no
   game growing fast, and the established games drifting down), the answer is
   the empty list, the only way to pass a week where nothing broke out.

## Run

```sh
python3.13 main.py /input /output
```

The program reads every `/input/<id>.in` snapshot and writes
`/output/<id>.out` as `{"ranked": [...]}`. Deterministic, no network,
no randomness; all 13 dev examples run in under a second total.

## Local evaluation (kit checker, bar 0.4; ex1 bar 1)

| case | score | case | score |
|------|-------|------|-------|
| ex1  | 1.0000 | p07 | 0.4288 |
| p01  | 0.4693 | p08 | 0.7273 |
| p02  | 0.6131 | p09 | 0.4249 |
| p03  | 0.6367 | p10 | 1.0000 |
| p04  | 0.5087 | p11 | 1.0000 |
| p05  | 0.4935 | p12 | 1.0000 |
| p06  | 0.6921 | | |

**13/13 cases passed — 100/100 dev points** (also confirmed by
`makefun grade-local --driver process`: `score 100, tests_passed 13/13`).

## License

MIT — see [LICENSE](LICENSE).
