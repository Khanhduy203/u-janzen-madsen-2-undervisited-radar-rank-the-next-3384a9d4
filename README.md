# Undervisited Radar: Rank the Next Roblox Breakout

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Khanhduy203/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Khanhduy203/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the [make.fun bounty](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4): rank the eligible games (under 25,000 visits) likeliest to pass 100,000 visits within 30 days.

## Approach

- Week kind is inferred from the platform drift (median log-slope of established games) and the fraction of strong growers among eligible games. List length follows the kind: quiet 3, normal 6, viral 10, and an empty list when nothing is expected to break out.
- Each eligible game gets 77 features: recent level, log-growth slopes over several windows, spike shape and residual noise, favorites/session staying-power, age, platform drift, and 30-day decay-projection features.
- Ranking is a rank-average ensemble of ridge regression on the log future-visits ratio, logistic regression on breakout, and gradient-boosted depth-2 trees, all fitted offline on the 12 public practice snapshots and embedded as constants in `main.ts`.

`main.ts` is Node.js standard library only, deterministic, and reads every `*.in` file in `MAKEFUN_INPUT_DIR` (default `/input`), writing `<id>.out` JSON answers to `MAKEFUN_OUTPUT_DIR` (default `/output`).
