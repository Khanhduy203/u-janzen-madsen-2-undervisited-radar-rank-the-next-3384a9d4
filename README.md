# Undervisited Radar: Rank the Next Roblox Breakout

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Khanhduy203/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/Khanhduy203/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Entry for the [make.fun bounty](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4): rank the eligible games (under 25,000 visits) likeliest to pass 100,000 visits within 30 days.

## How the radar decides

The forecaster first reads the mood of the whole platform. Established titles reveal whether traffic is generally rising or fading, while the share of eligible titles already growing strongly hints at how many breakouts a snapshot can plausibly contain. That context sets the answer length: three names in a quiet snapshot, six in an ordinary one, ten when conditions look viral, and none at all when the expected outcome is that nobody crosses the line.

For every game still below the eligibility ceiling, the code builds a 77-number portrait. It covers where daily visits sit now, how fast they have climbed over short and longer stretches, whether the curve is bending or merely noisy, how spiky the best day looks against a typical day, and whether favorites and session length suggest players stick around. Age, the platform-wide drift, and several forward projections — each letting today's growth fade toward that drift at a different speed — complete the portrait.

Three models then score the same portrait from different angles: a ridge model predicting the log ratio of future to current visits, a logistic model estimating breakout odds, and a small gradient-boosted forest of depth-two trees. Their raw scores live on incompatible scales, so each model is converted to ranks before the three are averaged; the highest combined rank wins. All fitted numbers were learned offline from the twelve public practice snapshots and ship as constants inside `main.ts`, so a run needs no training data and no network.

## Running it

`main.ts` uses only the Node.js standard library and is fully deterministic. Point `MAKEFUN_INPUT_DIR` at a folder of `*.in` snapshots (it defaults to `/input`) and `MAKEFUN_OUTPUT_DIR` at where answers should land (default `/output`). Each input produces a matching `<id>.out` file containing JSON with a single `ranked` array of game ids, strongest breakout candidate first; an unreadable snapshot simply yields an empty ranking rather than aborting the batch.
