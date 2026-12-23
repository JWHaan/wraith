# wraith

A survival-first mech AI for the Builders Buildathon Mech Royale track (protocol `mechfight/1`).

Result: #48 of 410 teams in the Mech Royale track (top 12%).

wraith is a decision-making bot that controls one mech in a Mech Royale match. The match scorer ranks bots by final placement, so the objective is to stay alive and finish high rather than to maximise kills. The decision rules in `brain.py` and the navigation rules in `nav.py` are a Python re-implementation of the public MIT-licensed Mech Royale bot by giddygiddyboy. No source files were copied. See `NOTICE.md` for the attribution and the original licence text.

## Contents

| File | Role |
| --- | --- |
| `bot.py` | Entry point. Runs the v9 brain by default; set `WRAITH_BRAIN=v7` for the previous decision loop. |
| `brain.py` | v9 decision rules: targeting, finishing low-health targets, fight movement, cover, looting, firing. |
| `nav.py` | Navigation on a 2 m grid: blocked cells, clearance, main connected component, A* search, cover search. |
| `world.py` | Map model: height grid, line of sight, cover, flow field. |
| `grid.bin` | Precomputed 2 m navigation grid, built by `tools/build_grid.py`. |
| `tools/sim.py` | Local practice simulator for paired A/B comparisons. |
| `tools/trace.py` | Second-by-second trace of a single simulated match. |

## Architecture

Each tick, `bot.py` passes the observed world state to the brain. The brain chooses targets and actions using three layers:

1. World model (`world.py`): the height grid, line-of-sight tests, cover positions, and a flow field toward the active play zone.
2. Navigation (`nav.py`): paths are computed on a precomputed 2 m grid. Cells are marked blocked, and cells near walls are excluded by clearance. A* gives point-to-point routes and a separate search finds cover.
3. Decision rules (`brain.py`): the brain ranks targets, decides when to finish a weakened opponent, when to fight, when to retreat to cover, and when to loot or move toward a laser.

### Key design decisions

- Survival first. Placement is the score, so the bot avoids unnecessary fights and retreats early rather than chasing kills.
- Precomputed map grid. The arena grid is built once and shipped as `grid.bin`, so the bot does not spend match time rebuilding navigation data.
- Opening priority for lasers. For the first 30 seconds, when healthy and not under threat, a ground laser takes priority over ordinary loot. The bot will search up to 18 seconds of walking distance for it. This rule is described in the experiment section below.
- Credit kept separate from code. Techniques taken from other public entries are listed below. Credit to giddygiddyboy's bot is kept in `NOTICE.md`.

## Results

| Measure | Value |
| --- | --- |
| Buildathon placement | #48 of 410 teams (top 12%) |
| Practice score, merged commit `2d8943f` | 5.09 |
| Practice score, baseline commit `85399d3` (same bot as `1e2baf4`) | 5.75 |

The opening change did not raise the practice score in official runs (5.09 against 5.75 for the baseline). The simulator gain did not carry over, so the official score is the number to rely on.

### Simulator results: opening laser search

Paired comparisons against `1e2baf4`, using the same spawn and opponents for each pair. These are simulator results, not official scores.

| Seeds | Matches | Original | New opening | Paired gain (mean ± SE) |
| --- | ---: | ---: | ---: | ---: |
| 17000-17023 (development) | 24 | 6.08 | 8.71 | +2.62 ± 1.17 |
| 83000-83095 (holdout) | 96 | 6.78 | 7.33 | +0.55 ± 0.56 |
| 137000-137191 (fresh confirmation) | 192 | 6.05 | 6.73 | +0.68 ± 0.37 |

On the development seeds, laser pickups by 30 seconds rose from 6 of 24 to 12 of 24. Across the 288 non-development seeds, survival to the end rose from 69 to 87 matches.

## Techniques credited to other public entries

The following ideas were taken from public entries. No code was copied:

- Quiet walking under the step-sound speed limit.
- Preferring laser over mortar.
- Committed zone rotation.
- Finishing low-health targets (LanceHuang245/mech-royale, moonriver0922/wgsrobot).
- Practice against free-for-all postures (Kgc3105/MAGIC-Royale, niranjankumarnk/mech-royale).

The opening-laser idea is also related to public configs for not even close (#3, 6.21) and GMUNVIS (#21, 5.93). Those configs share a Rust bot family with each other, so they are not independent evidence for the idea.

## Local simulator

`tools/sim.py` simulates wraith against 15 house-style hunters that share vision but do not fight each other. It is calibrated so the kit's example bot scores about 1. Use it only for paired A/B runs. Absolute numbers do not transfer to the official scorer, which averages `16 - place` over 96 private seeds.

## Reproduction

Requirements: Python 3 and the Mech Royale kit that provides the arena directory.

Build the navigation grid from an arena directory:

```sh
python3 tools/build_grid.py <arena_dir> grid.bin
```

Run a paired A/B comparison against an older commit:

```sh
python3 tools/sim.py --bot bot.py --compare path/to/old/bot.py --matches 96
```

Trace a single match second by second:

```sh
python3 tools/trace.py bot.py 1003
```

To reproduce the opening-laser experiment against the original commit, extract that commit's helpers and grid alongside its entry point:

```sh
baseline=$(mktemp -d)
git archive 1e2baf4 | tar -x -C "$baseline"
python3 tools/sim.py --bot bot.py --compare "$baseline/bot.py" --seed 83 --matches 96 --procs 6
```

## Licence

wraith is released under the MIT licence (`LICENSE`). The decision and navigation rules follow giddygiddyboy's MIT-licensed bot; the original licence text is reproduced in `NOTICE.md`.
