# 2026 NFL Week 1 Simulation: Plan

Goal: produce a moneyline winner and a confidence level for all 16 Week 1 games of
the 2026 NFL season (Sept 9 to Sept 14, 2026), using injuries, individual player
status, weather, last season's data, and other relevant context.

This document is written before any model code. It lays out the stages, what
each stage consumes and produces, the constraints found during reconnaissance,
and the decisions taken to work within them.

## Stage 0: Reconnaissance and constraints (done)

Findings from the environment probe:

| Source | Status | Use |
|---|---|---|
| nflverse `games.csv` (GitHub releases) | Reachable | Full 2026 schedule incl. Week 1 with opening moneylines, spreads, totals, roof, surface, coaches, rest days; all 2025 results |
| nflverse 2025 play-by-play | Reachable | EPA, success rate, pass/rush splits for team strength |
| nflverse 2026 rosters and depth charts | Reachable | Starting QB identity, roster continuity |
| nflverse 2025 injuries, team and player stats, ESPN QBR, PFR advanced stats | Reachable | QB quality, last-season injury exposure |
| nflverse 2026 injuries file | 404 (not published yet) | Cannot use |
| ESPN, NFL.com, weather.gov, Open-Meteo, PFR, RotoWire, Footballguys, etc. | Blocked by egress proxy | Cannot fetch directly |
| WebSearch tool | Works | Only channel for 2026 injury news and weather forecasts, returns summarized text rather than structured data |
| PyPI | Reachable | pandas, numpy, scipy, pyarrow installed |

Decisions driven by these constraints:

1. Injury and player-status data for 2026 Week 1 will be collected via web search,
   one query set per game, and hand-curated into a versioned JSON file with a source
   URL per entry. The code consumes that JSON so it can be refreshed later without
   touching the model.
2. Weather will be collected the same way. As of Sept 4 most forecasts only reach
   Sept 10, so Sunday and Monday games will use climatological expectations flagged
   as low confidence, with dome and closed-roof games marked as weather-neutral.
3. The market line from nflverse (opening lines) is used as one input among
   several, not as the answer. The model reports where it disagrees with the market.

## Stage 1: Repository scaffold and data ingestion

- Create the package layout (`src/nflsim/`), `requirements.txt`, `.gitignore`
  (large raw files excluded, derived tables committed).
- `fetch_data.py`: download the nflverse files listed above into `data/raw/`
  with checksums and a manifest. Idempotent, skips existing files.
- Load the 2026 Week 1 slate: 16 games, kickoff, venue, roof, surface, neutral
  site (SF vs LA in Melbourne), rest days, opening lines, head coaches.

Output: `data/raw/*`, `data/processed/schedule_2026_wk1.csv`.

## Stage 2: Last-season team strength (2025)

From 2025 play-by-play compute per team, regular season plus playoffs weighted:

- Offensive and defensive EPA per play, split into pass and rush.
- Success rate, explosive play rate, early-down EPA, red-zone efficiency.
- Points for and against, Pythagorean expectation, point differential per game.
- Opponent adjustment: iterative adjustment of each unit's EPA by the quality of
  the opponents faced (ridge-style, a few passes).
- Second-half-of-season weighting so late-season form counts more than September.

Convert to a net rating in points per game and regress toward the league mean
(offseason regression, roughly 35 to 45 percent, larger for defense than offense
because defensive EPA is less stable year to year).

Output: `data/processed/team_strength_2025.csv` with a rating per team and its
components.

## Stage 3: Personnel and offseason change

- Identify each team's 2026 Week 1 starting QB from the depth chart and roster,
  cross-checked with news.
- Score QB quality using 2025 EPA per dropback, CPOE, ESPN QBR, and sacks, with
  rookies and career backups given prior-based values.
- Compare the 2026 starter with the QB who generated most of the team's 2025
  offensive EPA. Apply a QB-change adjustment in points.
- Head coach and coordinator changes: schedule data shows new head coaches (for
  example BAL, CLE, PIT, TEN, MIA, LV, NYG). New-coach and scheme-change
  uncertainty widens the outcome distribution and mildly regresses the rating.
- Roster continuity: share of 2025 snap-weighted contributors still on the 2026
  roster, by unit.

Output: `data/manual/qb_2026.json`, `data/processed/personnel_adjustments.csv`.

## Stage 4: Injuries and individual player status

- For each of the 16 games, run web searches on the official injury report,
  IR and PUP lists, suspensions, and beat-writer expectations.
- Record each relevant player: team, name, position, status (Out, IR, PUP,
  Suspended, Doubtful, Questionable, Probable), and source URL.
- Positional value table converts absences into points: starting QB largest,
  then LT, EDGE, WR1, CB1, and so on, with depth-chart-aware replacement
  quality. Questionable players are weighted by an assumed play probability.
- Produce a per-team injury adjustment in points and an uncertainty widening.

Output: `data/manual/injuries_2026_wk1.json`, `data/processed/injury_adjustments.csv`.

## Stage 5: Venue, weather, travel, and situational factors

- Home-field advantage: base value about 1.5 points, reduced for neutral sites,
  increased slightly for known loud venues, zero for the Melbourne game aside from
  travel and time-zone effects on both clubs.
- Weather: for outdoor games, search forecasts for wind, precipitation and
  temperature. Wind above about 15 mph and heavy rain reduce passing efficiency
  and lower totals; effects on win probability are small but the model includes
  them and widens variance. Dome and closed-roof games are neutral.
- Rest and travel: Week 1 gives equal rest, but cross-country and international
  travel are noted.
- Divisional matchups get slightly narrower distributions.

Output: `data/manual/weather_2026_wk1.json`, `data/processed/situational_adjustments.csv`.

## Stage 6: Rating model and expected margin

For each game compute the model's expected margin:

```
model_margin = (rating_home - rating_away)
             + home_field
             + qb_adj + injury_adj + coaching_adj + weather_adj
```

Then blend with the market spread using a fixed weight (market weight about
0.5 to 0.6, reflecting that opening lines are efficient but the model carries
fresh injury information the opening line did not have):

```
final_margin = w_market * market_spread + (1 - w_market) * model_margin
```

The blend weight is a documented parameter so it can be changed.

## Stage 7: Monte Carlo simulation

- Simulate each game 20,000 times. Margin is drawn from a normal distribution
  centered on `final_margin` with a standard deviation of about 13.5 points,
  widened by game-specific uncertainty (new coaches, new QBs, weather, injury
  uncertainty). Ties are resolved with an overtime sub-model.
- Team totals are simulated from the blended total and margin so the output also
  includes expected scores.
- Aggregate: home win probability, mean and median margin, distribution
  quantiles, probability of a blowout.

## Stage 8: Predictions, confidence, and report

- Winner = side with higher simulated win probability.
- Confidence tiers: Very High (over 80 percent), High (70 to 80), Moderate (60 to 70),
  Lean (55 to 60), Coin flip (50 to 55).
- Fair moneyline implied by the simulation, compared to the market moneyline, with
  an edge column.
- Outputs: `output/week1_2026_predictions.csv`, `.json`, and a Markdown report
  with per-game rationale (key injuries, weather, QB situation, model versus
  market).

## Stage 9: Validation

- Backtest the same pipeline on 2025 Week 1 using only 2024 data plus 2025
  opening lines, and score log loss and Brier score against actual results
  versus a market-only baseline. This checks that the blend is not worse than
  the market alone.
- Unit tests for rating math, moneyline conversions, and simulation invariants
  (probabilities sum to one, symmetric under home and away swap).

## Stage 10: Reproducibility and delivery

- `make run` or `python -m nflsim.run_week1` regenerates everything from the raw
  files and the curated JSON.
- README explains data sources, limitations, and how to refresh injuries or
  weather closer to kickoff.
- Commit and push to the `claude/nfl-week-one-simulation-00iyhz` branch.

## Known limitations to state up front

- Injury and weather inputs come from search summaries, not a structured feed,
  so they are as good as the news coverage on Sept 4 and should be refreshed on
  game day.
- Forecasts for Sept 13 and 14 do not exist yet as of writing; those games use
  climatology.
- Preseason ratings carry wide uncertainty. Even a strong Week 1 favorite loses
  roughly one time in four.

## Status (Sept 4, 2026)

All ten stages are implemented and run end to end (`make inputs && make run`). Outputs are in
`output/`, the method summary is in `README.md`. Two deviations from the plan above:

- Injury research was done in two passes. The Sept 4 pass ran out of search budget with Tampa
  Bay and Cincinnati thin; a Sept 5 follow-up pass completed those teams, filled the gaps for
  Dallas, the Giants, Denver and Kansas City, and refreshed game-week status for the rest.
- The nflverse 2026 roster file's reserve and exempt status codes were used as a structured
  cross-check on the search-derived injury list, which caught four players attributed to the
  wrong team.

## Status (Sept 15, 2026): Week 1 scored, Week 2 predicted

Week 1 went 12-4 with log loss 0.628, level with the market spread and better than the market
moneyline; the pure model was 11-4 at 0.640. Changes made before Week 2, with the reasoning in
`output/week1_2026_postmortem.md`: in-season rating updates (`nflsim.ratings`), margin variance
re-estimated from 2023 to 2025 results with an early-season allowance, official injury report
ingestion, and per-week input files (`make run WEEK=N`). Week 2 research was collected Sept 15 in
`data/research/wk2/`; Week 2 outputs are in `output/week2_2026_*`.

## Status (Sept 22, 2026): Week 2 scored, Week 3 in progress

Week 2 went 10-6 (log loss 0.649 versus 0.659 for the market spread). Pooled over 32 games the
blend leads every comparison on log loss; the market-weight and variance settings were
re-checked and kept. One change: extra margin variance for neutral-site games abroad. Details in
`output/week2_2026_postmortem.md`.

## Status (Sept 29, 2026): Week 3 scored, Week 4 in progress

Week 3 went 8-8 in a week the market went 8-8 with a worse log loss (0.676 versus 0.697). Pooled
over 48 games the blend leads the market spread 0.651 to 0.661. The market's share of the blend
now declines with the week (0.46 in Week 4). Details in `output/week3_2026_postmortem.md`.

## Status (Oct 6, 2026): Week 4 scored, Week 5 in progress

Week 4 went 10-6 with the best log loss yet (0.609 versus 0.617 for the market moneyline); all
three Very High picks won. Pooled over 64 games the blend leads the market 0.641 to 0.654. No
parameter changes: the market-weight, prior-weight and variance grids all support the current
settings (Week 5 market share 0.43). The IR carry-over (`nflsim.carryover`) and the pooled
scorecard (`nflsim.pooled`) are now repo modules; the weather file can force a neutral site for
the Jaguars' London game. Details in `output/week4_2026_postmortem.md`.

## Status (Oct 13, 2026): Week 5 scored, Week 6 in progress

Week 5 went 8-6 with a tie; log loss 0.641 against 0.643 for the market moneyline. Pooled over 78
games the blend leads the market 0.640 to 0.648. Changes: injury points scaled by 0.75 (the
ablation showed full weight over-counting relative to the market), market-weight floor lowered to
0.35, ties excluded from scoring. The Friday refresh now uses the official practice report and a
hand-collected designations file. Details in `output/week5_2026_postmortem.md`.

## Status (Oct 20, 2026): Week 6 scored, Week 7 in progress

Week 6 went 8-6 with log loss 0.741 against 0.722 for the market, the first loss to the market
since Week 1 in an upset-heavy week. Pooled over 92 games the blend leads 0.656 to 0.662.
Changes: margin sd 12.7 to 13.5 and injury scale 0.75 to 0.6, both from the pooled grids. The
page now carries the week-by-week value-table betting record. Details in
`output/week6_2026_postmortem.md`.

## Status (Oct 27, 2026): Week 7 scored, Week 8 in progress

Week 7 went 9-5 but lost to the market on log loss (0.710 vs 0.693) in a week home teams went
4-10. Pooled over 106 games the blend leads 0.663 to 0.666. Changes: home field 1.5 to 0.5 and
margin sd 13.5 to 14.0. Details in `output/week7_2026_postmortem.md`.

## Status (Nov 3, 2026): Week 8 scored, Week 9 in progress

Week 8 went 10-4 (log loss 0.570, market moneyline 0.553). Pooled over 120 games the blend
leads 0.652 to 0.653. Change: injury scale 0.6 to 0.5. Details in `output/week8_2026_postmortem.md`.

## Status (Nov 10, 2026): Week 9 scored, Week 10 in progress

Week 9 went 14-1. Pooled over 135 games the blend (0.628) and the market moneyline (0.627) are
level; the model led through Week 5 and the market since. Corrections: margin sd back to 12.7,
market weight a flat 0.50, quarterback weight 0.75 with an in-season baseline, value cut 5%.
Tuesday value tables are snapshotted in `output/`; research prompts come from
`nflsim.research_prompts`. Details in `output/week9_2026_postmortem.md`.

## Status (Nov 17, 2026): Week 10 scored, Week 11 in progress

Week 10 went 9-5 (log loss 0.563, market moneyline 0.572, pure model 0.535). Pooled over 149
games the blend, pure model and market moneyline are all at 0.622 and every grid is flat, so
there are no parameter changes. Details in `output/week10_2026_postmortem.md`.
Thursday refresh (Nov 19): final IND/HOU designations and Wednesday practice news added through
`data/research/wk11/designations.json`. Preseason priors and 2025 quarterback tables are now read
from the frozen files in `data/processed/` (`preseason_strength`, `preseason_qb_values`,
`preseason_team_qb`) because nflverse rebuilt the 2025 play-by-play. Weekly quarterback overrides
must be set on the frozen 2025 scale, not from `qb_values(2026)`.

## Status (Nov 25, 2026): Week 11 scored, Week 12 in progress

Week 11 went 9-4 (log loss 0.548, market moneyline 0.533). Pooled over 162 games the blend is
0.616 and the market moneyline 0.615; all grids are flat, so no parameter changes. Underdog value
sides are 17 of 67 against a modelled 36 percent. Details in `output/week11_2026_postmortem.md`.

## Status (Dec 2, 2026): Week 12 scored, Week 13 in progress

Week 12 went 12-4 (log loss 0.580, market moneyline 0.583). Pooled over 178 games the blend is
0.613 and the market moneyline 0.612; all grids are flat, so no parameter changes. Details in
`output/week12_2026_postmortem.md`.

## Status (Dec 9, 2026): Week 13 scored, Week 14 in progress

Week 13 went 9-5 (log loss 0.655, market moneyline 0.651). Pooled over 192 games the blend is
0.616 and the market moneyline 0.615; all grids are flat, so no parameter changes. Details in
`output/week13_2026_postmortem.md`.

## Status (Dec 16, 2026): Week 14 scored, Week 15 in progress

Week 14 went 10-5 (log loss 0.543, market moneyline 0.526). Pooled over 207 games the blend is
0.611 and the market moneyline 0.608. Change: margin sd 12.7 to 12.0, supported in both halves
of the season. Underdog value sides are 21 of 84 against a modelled 35 percent. Details in
`output/week14_2026_postmortem.md`.

## Status (Dec 23, 2026): Week 15 scored, Week 16 in progress

Week 15 went 9-6 with a tie (log loss 0.676, market moneyline 0.714). Pooled over 222 games the
blend is 0.615 and the market moneyline 0.616; all grids are flat, so no parameter changes.
`qb_baseline` now takes actual starters from the play-by-play (`actual_starters`), because the
schedule file's quarterback columns are projections and were stale for Week 15. The page is
published with `publish_files` from `output/weekN_2026_slate.html` (a complete document).
Details in `output/week15_2026_postmortem.md`.

## Status (Dec 29, 2026): Week 16 scored, Week 17 in progress

Week 16 went 13-3 (log loss 0.547, market moneyline 0.546). Pooled over 238 games the blend and
the market moneyline are both at 0.611; all grids are flat, so no parameter changes.
`build_manual` now ignores statuses in the base overrides file once a weekly file exists (they
were Week 1 snapshots). Details in `output/week16_2026_postmortem.md`.
Thursday refresh (Dec 31): official BAL/CIN designations and Wednesday practice reports applied
(nflverse injuries file plus `data/research/wk17/designations.json`); BUF trim removed, NYJ split
65/35 for Geno Smith. No pick changed.
