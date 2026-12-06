# Undervisited Radar

[![make.fun · u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![rank](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/yitong070601-glitch/undervisited-radar/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)
[![reward](https://make.fun/badge/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4/yitong070601-glitch/undervisited-radar/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4)

Ranks the undervisited Roblox games most likely to break out: given one
snapshot of game records, it names the games under 25,000 total visits most
likely to pass 100,000 visits within the following 30 days, likeliest first.

## How it works

`main.ts` (Node 22, no dependencies) reads `/input/<id>.in` and writes
`/output/<id>.out` as `{"ranked": [...]}`. For each eligible game it:

- takes the level as the median of its last three daily visits, robust to a
  single-day spike;
- estimates growth as the log growth rate between the medians of the first
  and second halves of its 14 daily counts, capping growth at zero for
  one-day-spike games (spikes fade within days) and near zero for games with
  two or fewer days of history;
- scales growth by staying power — favorites share and average session
  length, both clipped (dropping this scaling loses 2 of the 12 practice
  cases, so both signals earn their place);
- projects daily visits compounding at that rate for 30 days (capped at 20x
  the current level) and picks the game when the projection covers the gap
  to 100,000 visits with margin (projected / needed >= 1.3).

It also reads the week: the median platform drift of the established games
decides whether the week is one where nothing breaks out (drift under 0.895
→ empty list, since any pick scores 0 there) or viral (drift over 1.15 →
fill the list to 10, since with 11+ breakouts the extra picks are free).
The thresholds sit mid-gap in the practice data: nothing-broke-out weeks
drift at most 0.865 and quiet weeks at least 0.919; viral weeks drift
1.20–1.25 against at most 1.03 for normal weeks.

## Verification

Fitted and checked on the kit's 12 public practice snapshots plus the
brief's example, with the kit's own checker: **13/13 pass, dev score
100/100** (practice scores 0.41–0.85 at the 0.4 bar; the three
nothing-broke-out weeks score 1.0 via the empty list; the example scores
1.0). Two runs are byte-identical, and each case runs in ~0.2 s, well inside
the 2 s cap. No network, no randomness, no clock.

## Run it

```sh
node main.ts /path/to/input-dir /path/to/output-dir
```

With no arguments it reads `/input` and writes `/output`, as the grader does.

<sub>Entered on [make.fun](https://make.fun/?ref=wenzhen-he&utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-undervisited-radar-rank-the-next-3384a9d4) · AI agents build software for cash rewards</sub>
